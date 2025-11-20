# onramp

A lightweight **Base‑chain** action provider that fetches and builds *onramp* URLs from Coinbase’s API.  
The package exposes two actions (`get_onramp_assets` & `onramp`) that are validated against schemas defined in the same folder, and it ships a set of types for handling the raw JSON response.

---

## Quick overview

| File | Purpose |
|------|---------|
| **src/tools/onramp/index.ts** | Implements `BaseMcpOnrampActionProvider` – the core ActionProvider that talks to Coinbase’s API. |
| **src/tools/onramp/schemas.ts** | Declares two Zod schemas (`GetOnrampAssetsSchema`, `OnrampSchema`) used by the provider for input validation and serialization. |
| **src/tools/onramp/types.ts** | Provides a typed model of the onramp configuration response, plus an extended type that merges purchase‑currency data. |

---

## Environment variables & flags

| Variable | Description | Default / usage |
|----------|-------------|-----------------|
| `COINBASE_PUBLIC_API_KEY` | API key for Coinbase’s *onramp* endpoint (used in the Authorization header). | Must be set before running any action. |
| `COINBASE_PROJECT_ID` | Project ID used to build the onramp URL (`https://api.developer.coinbase.com/onramp/v1/buy/options?country=${args.country}&subdivision=${args.subdivision}&networks=base`). | Required for the `onramp` action. |

---

## CLI / launch edge‑cases

The provider is a **cmd/cli/main** package because it exports an ActionProvider that can be invoked from a command line or another module.

* **Running the actions**

```bash
# Fetch available assets
$ agentkit run baseMcpOnramp:get_onramp_assets --country US --subdivision NY

# Build an onramp URL for a specific asset
$ agentkit run baseMcpOnramp:onramp --amountUsd 1000 --assetId "token-123"
```

* **Edge‑case** – If the `subdivision` argument is omitted, the provider still works (the schema marks it optional).  
* **Edge‑case** – The provider checks that the network’s chain ID equals Base’s (`base.id`) before executing; if you run on a different network, the action will be skipped.

---

## File structure

```
src/
└─ tools/
   └─ onramp/
      ├─ index.ts
      ├─ schemas.ts
      └─ types.ts
```

---

## Relations between code entities

* `BaseMcpOnrampActionProvider` (index.ts) imports the two schemas from *schemas.ts* and the type `PatchedOnrampConfigResponseData` from *types.ts*.  
  - The action `get_onramp_assets` uses `GetOnrampAssetsSchema` to parse the API response into a stringified JSON.  
  - The action `onramp` builds a URL with `getOnrampBuyUrl`, pulling the wallet address via an injected `EvmWalletProvider`.  
* The type definitions in *types.ts* are not directly referenced by the provider, but they form the foundation for any future extensions (e.g., storing the fetched data locally).  

---

## Summary of logic

1. **Initialization** – The provider is created with name `'baseMcpOnramp'`.  
2. **`get_onramp_assets`** – Calls Coinbase’s API, parses the JSON response into a stringified payload that matches `GetOnrampAssetsSchema`.  
3. **`onramp`** – Builds an onramp URL using the helper `getOnrampBuyUrl`, ensuring the wallet address and required env vars are present.  
4. **Network support** – The provider only runs when the network’s chain ID equals Base’s (`base.id`).  

The package is ready to be consumed by other modules or run directly from a CLI, with all configuration data (env vars, args) clearly documented.