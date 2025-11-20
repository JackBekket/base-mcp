# morpho

## Overview  
The **morpho** package supplies a lightweight GraphQL client and a single action provider for querying Morpho vaults on the Base network. It bundles:

* A reusable GraphQL client (`morphoApiClient`) that talks to `https://blue-api.morpho.org/graphql`.
* A schema (`GetMorphoVaultsSchema`) describing the arguments needed to fetch vault data.
* Types (`MorphoVault`, `MorphoVaultsResponse`) that model the API response.
* A GraphQL query constant (`GET_VAULTS_QUERY`) that selects vaults by chain ID and asset symbol.
* Utility (`getMorphoVaults`) that executes the query and returns a typed array of vaults.
* An action provider (`BaseMcpMorphoActionProvider`) exposing a single `get_morpho_vaults` action for use with Coinbase’s AgentKit.

The package can be used directly as a CLI/agentkit command or imported into other modules that need Morpho data.

---

## Environment variables, flags & cmd‑line arguments  

| Variable / Flag | Purpose |
|-----------------|---------|
| `MORPHO_GRAPHQL_ENDPOINT` | Base URL for the GraphQL client (`src/tools/morpho/graphql.ts`). |
| `walletProvider` (implicit) | Passed to the action provider; must be an instance of `EvmWalletProvider`. |
| `args.assetSymbol` | Optional string used as a filter in the query. |

The only explicit environment variable is `MORPHO_GRAPHQL_ENDPOINT`; all other configuration values are hard‑coded or derived from imports.

---

## Package file structure  

```
src/
 └─ tools/
     └─ morpho/
         ├─ graphql.ts
         ├─ handlers.ts
         ├─ index.ts
         ├─ queries.ts
         ├─ schemas.ts
         ├─ types.ts
         └─ utils.ts
```

---

## Code entity relationships  

| File | Key exports | How it is used |
|------|--------------|-----------------|
| `graphql.ts` | `morphoApiClient` | Provides a shared GraphQL client for all other modules. |
| `queries.ts` | `GET_VAULTS_QUERY` | Holds the raw query string; consumed by `utils.ts`. |
| `types.ts` | `MorphoVault`, `MorphoVaultsResponse` | Types used in `utils.ts` and the action provider. |
| `schemas.ts` | `GetMorphoVaultsSchema` | Validation schema for handler arguments; imported into `handlers.ts` and `index.ts`. |
| `utils.ts` | `getMorphoVaults()` | Thin wrapper that sends a request via `morphoApiClient` and returns the array of vaults. |
| `handlers.ts` | `getMorphoVaultsHandler()` | Async handler that receives a wallet client, validates arguments with the schema, calls `utils.getMorphoVaults`, and serializes the result to JSON. |
| `index.ts` | `BaseMcpMorphoActionProvider` + factory | Declares an action provider exposing the `get_morpho_vaults` action; uses the handler logic and supports only networks where `network.chainId === base.id`. |

The flow is: **CLI/agentkit → BaseMcpMorphoActionProvider** → *handler* → *utils.getMorphoVaults* → *graphql client* → Morpho GraphQL endpoint.

---

## Edge cases for launching  

1. **As a CLI command** – Run `node src/tools/morpho/index.ts` after bundling with a tool like ts-node or esbuild; the provider will register itself under “baseMcpMorpho” and expose the action `get_morpho_vaults`.  
2. **Via AgentKit** – Import `baseMcpMorphoActionProvider` into an agentkit configuration file, then invoke the action with a wallet provider that supports Base (`network.chainId === base.id`).  
3. **Environment override** – Set `MORPHO_GRAPHQL_ENDPOINT` before running to point at a different GraphQL endpoint (e.g., for staging).  

No dead code was detected; all imports are used and each module contributes directly to the action provider.