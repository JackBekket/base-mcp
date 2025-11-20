# Base MCP

Base MCP is a lightweight CLI‑driven toolchain that orchestrates AgentKit actions, Coinbase SDK calls and exposes an RPC server over stdio.  
The package bundles several “tool” modules (coinbase commerce, ERC1155, farcaster, morpho, NFT, onramp, open‑router) and provides a small analytics helper for telemetry.

---

## Project structure

```
src/
├─ analytics.ts
├─ chains.ts
├─ cli/
│  ├─ claude.ts
│  ├─ cursor.ts
│  ├─ init.ts
│  └─ utils.ts
├─ index.ts
├─ lib/
│  ├─ constants.ts
│  └─ contracts/
│     ├─ coinbase-commerce.ts
│     └─ erc1155.ts
├─ main.ts
├─ tools/
│  ├─ contracts/
│  │  ├─ index.ts
│  │  └─ schemas.ts
│  ├─ erc20/
│  │  ├─ index.ts
│  │  └─ schemas.ts
│  ├─ farcaster/
│  │  ├─ index.ts
│  │  ├─ schemas.ts
│  │  └─ types.ts
│  ├─ morpho/
│  │  ├─ graphql.ts
│  │  ├─ handlers.ts
│  │  ├─ index.ts
│  │  ├─ queries.ts
│  │  ├─ schemas.ts
│  │  ├─ types.ts
│  │  └─ utils.ts
│  ├─ nft/
│  │  ├─ index.ts
│  │  ├─ schemas.ts
│  │  ├─ types.ts
│  │  └─ utils.ts
│  ├─ onramp/
│  │  ├─ index.ts
│  │  ├─ schemas.ts
│  │  └─ types.ts
│  └─ open-router/
│     ├─ index.ts
│     └─ schemas.ts
├─ tools/
│  ├─ types.ts
│  └─ utils/index.ts
├─ utils.ts
└─ version.ts
```

---

## Environment variables that can be used for configuration

| Variable | Purpose |
|----------|---------|
| `COINBASE_API_KEY_ID` | Coinbase API key ID (used in main.ts) |
| `COINBASE_API_KEY_NAME` | Coinbase API key name (used in main.ts) |
| `COINBASE_API_SECRET` | Coinbase API secret (used in main.ts) |
| `COINBASE_API_PRIVATE_KEY` | Private key for Coinbase SDK (used in main.ts) |
| `SEED_PHRASE` | Optional mnemonic seed for wallet operations (used in main.ts) |
| `CHAIN_ID` | Numeric chain ID to resolve via `chainIdToChain` (default: Base Mainnet) |

---

## Command‑line flags and arguments

The CLI entry point (`src/index.ts`) parses three boolean options:

* `-i, --init` – run the initialization routine from `cli/init.ts`.  
  *Edge case*: If this flag is supplied, the program will **only** execute `init()` and exit.  
* `-h, --help` – print usage information and exit.  
* `-v, --version` – output the current package version (from `src/version.ts`) and exit.

No positional arguments are defined; all configuration is driven by flags or environment variables.

---

## How the application can be launched

| Launch scenario | What happens |
|-----------------|--------------|
| `node src/index.js -i` | Executes `cli/init.ts`, prints a short help message, then exits. |
| `node src/index.js -h` | Prints usage information and exits. |
| `node src/index.js -v` | Prints the current version string (`1.0.13`) and exits. |
| `node src/index.js` (no flags) | Executes the main workflow from `src/main.ts`, which: <br>• Loads environment variables, resolves chain configuration via `chains.ts`. <br>• Instantiates a Coinbase SDK client and an AgentKit instance with all tool providers. <br>• Starts a stdio‑based RPC server that exposes “ListTools” and “CallTool” endpoints. <br>• Emits telemetry events through the helper in `analytics.ts`. |

---

## Summary of what the package code does

* **`src/analytics.ts`** – Provides a typed helper (`postMetric`) for sending usage metrics to an external analytics endpoint.  
* **`src/chains.ts`** – Maps numeric chain IDs to full chain objects and human‑readable network names; used by `main.ts`.  
* **CLI sub‑modules** (`cli/…`) – Implement individual tools (Claude, cursor, etc.) that can be invoked via the RPC server.  
* **`src/index.ts`** – The CLI entry point that parses flags, handles help/version/init logic and dispatches to either `init()` or `main()`.  
* **`src/main.ts`** – Orchestrates the entire runtime: loads env vars, resolves chain config, builds an AgentKit instance with all tool providers, starts a stdio server, registers RPC handlers for listing and calling tools, and logs telemetry.  
* **`src/lib/…` & `src/tools/…`** – Contain contract definitions, GraphQL queries, type declarations, and schema helpers that are consumed by the main workflow.  

The package is therefore a self‑contained CLI toolchain that can be run locally or integrated into larger automation pipelines.