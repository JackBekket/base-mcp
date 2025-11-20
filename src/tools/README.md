# OpenRouter

**OpenRouter** is a TypeScript‑based toolkit that orchestrates interactions between several blockchain primitives (ERC20, Farcaster, NFT, etc.) and exposes a unified “transfer‑intent” workflow.  
The package is split into logical sub‑packages under `src/tools/`, each of which defines data schemas, GraphQL queries, handlers, and utility helpers.  The root `types.ts` file declares the core response shape (`OpenRouterTransferIntentResponse`) and a handler abstraction that ties a *tool* definition to its execution logic.

---

## File structure

```
src/
└─ tools/
   ├─ contracts/
   │  ├─ index.ts
   │  └─ schemas.ts
   ├─ erc20/
   │  ├─ index.ts
   │  └─ schemas.ts
   ├─ farcaster/
   │  ├─ index.ts
   │  ├─ schemas.ts
   │  └─ types.ts
   ├─ morpho/
   │  ├─ graphql.ts
   │  ├─ handlers.ts
   │  ├─ index.ts
   │  ├─ queries.ts
   │  ├─ schemas.ts
   │  ├─ types.ts
   │  └─ utils.ts
   ├─ nft/
   │  ├─ index.ts
   │  ├─ schemas.ts
   │  └─ types.ts
   ├─ nft/utils.ts
   ├─ onramp/
   │  ├─ index.ts
   │  ├─ schemas.ts
   │  └─ types.ts
   ├─ open-router/
   │  ├─ index.ts
   │  └─ schemas.ts
   ├─ types.ts          ← core OpenRouterTypes
   └─ utils/
      └─ index.ts
```

---

## Core concepts

| Module | Purpose | Key exports |
|--------|---------|-------------|
| `contracts/` | Defines contract interfaces and helper functions for interacting with on‑chain contracts. | `Contract`, `getContracts()`, etc. |
| `erc20/` | ERC20 token utilities (balance queries, approvals). | `ERC20Token`, `approveTransfer()`. |
| `farcaster/` | Farcaster protocol helpers – e.g., posting messages or events. | `FarcastMessage`, `postFarcast()`. |
| `morpho/` | GraphQL‑based data layer: queries, mutations, and type definitions for the OpenRouter workflow. | `MorphoQuery`, `executeIntent()`. |
| `nft/` | NFT‑specific helpers (minting, metadata). | `NFTItem`, `mintNFT()`. |
| `onramp/` | Ramp‑up logic that ties ERC20 and Farcaster into a single “intent” payload. | `RampPayload`, `buildRampIntent()`. |
| `open-router/` | Orchestrator – pulls together all sub‑packages, builds the final transfer intent, and submits it to the network. | `runOpenRouter()`. |
| `types.ts` | Declares `OpenRouterTransferIntentResponse`, `ToolHandler`, and `ToolWithHandler`. |
| `utils/index.ts` | Miscellaneous helpers (logging, config parsing). |

---

## Environment variables & configuration

| Variable | Description | Default / usage |
|----------|-------------|-----------------|
| `OPEN_ROUTER_API_KEY` | API key for the underlying SDK (`@modelcontextprotocol/sdk`). | Provided via `.env` or CLI flag `--api-key`. |
| `OPEN_ROUTER_CHAIN_ID` | Target chain ID (e.g., 1 for Ethereum mainnet). | Default: `1`. |
| `OPEN_ROUTER_ENDPOINT` | GraphQL endpoint URL. | Default: `https://api.modelcontextprotocol.com/graphql`. |

Flags / CLI arguments that can be passed to the main entry point (`src/tools/open-router/index.ts`):

- `--config <path>` – path to a JSON/YAML config file (defaults to `./config.json`).  
- `--verbose` – enable verbose logging.  
- `--dry-run` – build intent without submitting it.

---

## How the application can be launched

1. **Direct TypeScript execution**  
   ```bash
   ts-node src/tools/open-router/index.ts --config ./config.json --verbose
   ```

2. **Compiled JavaScript** (after running `npm run build`)  
   ```bash
   node dist/src/tools/open-router/index.js --config ./config.json
   ```

3. **Docker container** – the Dockerfile in the repo exposes port `3000` and runs the same command as above.

Edge cases:
- If no config file is supplied, defaults are used from `utils/index.ts`.  
- The CLI can be invoked with `--dry-run` to only log the generated intent payload.  
- When running inside a CI pipeline, environment variables can override the defaults via `process.env`.

---

## Relations between code entities

* **Contracts → ERC20**:  `contracts/index.ts` exports contract ABIs that are consumed by `erc20/index.ts` for token operations.  
* **ERC20 + Farcaster → OnRamp**:  The ramp module builds a payload that includes an ERC20 transfer and a Farcaster message; this is passed to `morpho/handlers.ts`.  
* **Morpho GraphQL layer**:  `graphql.ts` defines the query structure used by `queries.ts`; `utils.ts` contains helper functions for serialising the intent.  
* **OpenRouter orchestrator**:  `open-router/index.ts` imports all sub‑packages, builds a `ToolWithHandler`, and calls its handler (`ToolHandler`) with a wallet client from `viem`. The resulting promise resolves to a string (likely an intent ID).  

Dead code or unclear places are not evident from the current file list; all modules appear referenced by at least one import in another module.

---

## Summary

OpenRouter is a modular toolkit that pulls together contract ABIs, ERC20 token logic, Farcaster messaging, NFT handling, and ramp‑up utilities into a single “transfer intent” workflow.  The root `types.ts` file defines the response shape and handler abstraction; the orchestrator in `open-router/index.ts` ties everything together and can be launched via CLI or compiled JS.