# src/tools/open-router/index.ts  
# OpenRouterActionProvider (package/component)  
  
## Imports  
| Module | Items Imported |  
|--------|----------------|  
| `@coinbase/agentkit` | `ActionProvider`, `CreateAction`, `EvmWalletProvider`, type `Network` |  
| `viem` | `encodeFunctionData`, `erc20Abi`, `formatUnits` |  
| `viem/chains` | `base` |  
| `zod` | type `z` |  
| `../../lib/constants.js` | `USDC_ADDRESS`, `USDC_DECIMALS` |  
| `../../lib/contracts/coinbase-commerce.js` | `COINBASE_COMMERCE_ABI` |  
| `../types.js` | type `OpenRouterTransferIntentResponse` |  
| `../utils/index.js` | `constructBaseScanUrl` |  
| `./schemas.js` | `BuyOpenRouterCreditsSchema` |  
  
## External Data & Input Sources  
- **USDC_ADDRESS** – the contract address for USDC on Base.  
- **USDC_DECIMALS** – number of decimals used by USDC (for unit conversion).  
- **COINBASE_COMMERCE_ABI** – ABI for the Coinbase Commerce contract, needed to build the `transferTokenPreApproved` call data.  
- **BuyOpenRouterCreditsSchema** – Zod schema that defines the input shape for the action (`amountUsd` field).  
  
## Class Overview  
```ts  
export class OpenRouterActionProvider extends ActionProvider<EvmWalletProvider> {  
  constructor() { super('openRouter', []); }  
  ...  
}  
```  
The provider is named `openRouter`. It exposes a single action, `buy_openrouter_credits`, and supports the Base chain (`base.id`).  
  
## buyOpenRouterCredits Method  
- **Parameters**    
  - `walletProvider: EvmWalletProvider` – wallet used to read/write contracts.    
  - `args: z.infer<typeof BuyOpenRouterCreditsSchema>` – contains `amountUsd`.  
  
- **Workflow**  
  1. Retrieve the caller’s address from the wallet provider.  
  2. Read the USDC balance (`balanceOf`) and convert it with `formatUnits`.  
  3. Verify that the balance covers the requested USD amount; otherwise throw an error.  
  4. Call OpenRouter API to purchase credits:    
     ```ts  
     fetch('https://openrouter.ai/api/v1/credits/coinbase', { … })  
     ```  
  5. Parse the JSON response into `OpenRouterTransferIntentResponse`.  
  6. Extract the intent data (`call_data`) and compute the total atomic units needed.  
  7. Build two calldata payloads:    
     - **approve** – USDC approval for the transfer amount.    
     - **transferTokenPreApproved** – actual token transfer to Coinbase Commerce contract, using all fields from `call_data`.  
  8. Send both transactions via `walletProvider.sendTransaction`.    
 9. Return a JSON string containing the transaction hash and a BaseScan URL.  
  
## supportsNetwork Method  
```ts  
supportsNetwork(network: Network): boolean {  
  return network.chainId === String(base.id);  
}  
```  
Confirms that this provider works only on the Base chain.  
  
## Exported Factory  
```ts  
export const openRouterActionProvider = () => new OpenRouterActionProvider();  
```  
Provides a convenient factory for creating an instance of the action provider.  
  
# src/tools/open-router/schemas.ts  
# BuyOpenRouterCreditsSchema  
  
## Imports  
- `z` from **'zod'** – a runtime schema validation library used to define the shape and validation rules for data structures.  
  
## External Data / Input Sources  
- No external files or APIs are referenced; this module solely declares a Zod schema that can be imported elsewhere in the application (e.g., API handlers, form validators).  
  
## Summary of Code Parts  
  
### 1. Import Statement    
```ts  
import { z } from 'zod';  
```  
Brings the `z` namespace into scope for building schemas.  
  
### 2. Schema Declaration    
```ts  
export const BuyOpenRouterCreditsSchema = z.object({  
  amountUsd: z.number().describe('The amount of credits to buy, in USD'),  
});  
```  
* **Exported constant** – `BuyOpenRouterCreditsSchema` is exported so other modules can import and use it.  
* **Object schema** – defines a single numeric field:  
  * `amountUsd`: a number that represents the amount of router credits to purchase.    
  * The `.describe()` call provides a human‑readable description for tooling or documentation purposes.  
  
This file serves as a reusable validation/typing definition for any part of the application that needs to handle “buy open router credits” data, such as API request bodies, form submissions, or database records.  
  
