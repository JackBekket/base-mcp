# OpenRouterActionProvider Package

## Short Summary
`src/tools/open-router` implements an **ActionProvider** for the Coinbase Commerce ecosystem on the Base network.  
The provider exposes a single action, `buy_openrouter_credits`, which:

1. Reads the caller’s USDC balance and verifies it covers the requested USD amount.
2. Calls OpenRouter’s API to obtain transfer intent data.
3. Builds two calldata payloads – an approval for USDC and a pre‑approved token transfer to the Coinbase Commerce contract.
4. Sends both transactions via the supplied `EvmWalletProvider`.
5. Returns a JSON string containing the transaction hash and a BaseScan URL.

The accompanying schema (`BuyOpenRouterCreditsSchema`) defines the shape of the action’s input, making it reusable across the application (e.g., API handlers or form validators).

---

## Environment Variables & Configuration
| Variable | Source | Purpose |
|----------|--------|---------|
| `USDC_ADDRESS` | `../../lib/constants.js` | USDC contract address on Base. |
| `USDC_DECIMALS` | `../../lib/constants.js` | Number of decimals for USDC (used in `formatUnits`). |

## Flags & Command‑Line Arguments
- **Action name**: `"openRouter"` – passed to the base constructor.
- **Network support flag**: The provider only supports Base (`base.id`) via `supportsNetwork`.
- **CLI argument**: `amountUsd` – validated by `BuyOpenRouterCreditsSchema`.  
  Example usage (via AgentKit CLI):  
  ```bash
  agentkit run openRouter --args '{"amountUsd": 100}'
  ```

## File Structure
```
src/
└─ tools/
   └─ open-router/
      ├─ index.ts          # Main provider implementation
      └─ schemas.ts         # Zod schema for action input
```

- `index.ts` imports the schema, constants, ABI, and utility functions.
- `schemas.ts` exports a single Zod object used by `index.ts`.

## Relations Between Code Entities
| Entity | Role |
|--------|------|
| `OpenRouterActionProvider` (class) | Extends `ActionProvider<EvmWalletProvider>`; registers the action. |
| `BuyOpenRouterCreditsSchema` | Validates the `args` object for `buy_openrouter_credits`. |
| `USDC_ADDRESS`, `USDC_DECIMALS` | Provide contract address and decimal precision for USDC. |
| `COINBASE_COMMERCE_ABI` | ABI used to encode the `transferTokenPreApproved` call. |
| `constructBaseScanUrl` | Builds a URL for transaction tracking on BaseScan. |

The method `buyOpenRouterCredits` orchestrates all steps: reading balance, calling OpenRouter API, building calldata, sending transactions, and returning a JSON payload.

## Edge Cases & Launch Scenarios
- **Single‑transaction fallback**: If the OpenRouter API returns an empty intent, the provider will still send the approval transaction but skip the transfer step (currently not handled – could be added as a future edge case).
- **CLI launch**: The package can be invoked directly via AgentKit’s CLI (`agentkit run openRouter`) or imported into another ActionProvider for composite workflows.
- **Network mismatch**: If `supportsNetwork` returns false, the provider will log an error; ensure that the runtime network ID equals `base.id`.

---