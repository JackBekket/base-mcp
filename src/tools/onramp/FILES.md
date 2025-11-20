# src/tools/onramp/index.ts  
# BaseMcpOnrampActionProvider (file: `src/base-mcp-onramp-action-provider.ts`)  
  
## Imports  
| Module | Items Imported |  
|--------|----------------|  
| `@coinbase/agentkit` | `ActionProvider`, `CreateAction`, `EvmWalletProvider`, type `Network` |  
| `@coinbase/onchainkit/fund` | `getOnrampBuyUrl` |  
| `viem/chains` | `base` |  
| `zod` | type `z` |  
| Local `./schemas.js` | `GetOnrampAssetsSchema`, `OnrampSchema` |  
| Local `./types.js` | type `PatchedOnrampConfigResponseData` |  
  
## External Data & Input Sources  
- **API Endpoint**: `https://api.developer.coinbase.com/onramp/v1/buy/options?country=${args.country}&subdivision=${args.subdivision}&networks=base`  
  - Requires environment variable `COINBASE_PUBLIC_API_KEY` for the Authorization header.  
- **Environment Variables**:  
  - `COINBASE_PROJECT_ID`: used in the `onramp` action to build the onramp URL.  
- **Wallet Provider**: an instance of `EvmWalletProvider` supplies the wallet address via `walletProvider.getAddress()`.  
  
## Class Overview  
```ts  
export class BaseMcpOnrampActionProvider extends ActionProvider<EvmWalletProvider> { … }  
```  
The provider exposes two actions (`get_onramp_assets`, `onramp`) and a network support check. It is instantiated by the exported factory function at the bottom of the file.  
  
### Constructor  
```ts  
constructor() {  
  super('baseMcpOnramp', []);  
}  
```  
Initialises the action provider with the name `'baseMcpOnramp'` and an empty array of dependencies.  
  
### `getOnrampAssets` Action  
- Decorated with `@CreateAction`, exposing:  
  - **Name**: `get_onramp_assets`  
  - **Description**: *Get the assets available for onramp*  
  - **Schema**: `GetOnrampAssetsSchema`  
- Fetches configuration data from the Coinbase API, parses it as JSON, and returns a stringified version of that data.  
  
### `onramp` Action  
- Decorated with `@CreateAction`, exposing:  
  - **Name**: `onramp`  
  - **Description**: *Onramp a specific asset*  
  - **Schema**: `OnrampSchema`  
- Builds an onramp URL using the helper `getOnrampBuyUrl`. It pulls the wallet address, ensures required env vars are set, and returns the constructed URL.  
  
### `supportsNetwork` Method  
```ts  
supportsNetwork(network: Network): boolean {  
  return network.chainId === String(base.id);  
}  
```  
Indicates that this provider supports networks whose chain ID matches the Base chain ID from `viem/chains`.  
  
## Factory Export  
```ts  
export const baseMcpOnrampActionProvider = () =>  
  new BaseMcpOnrampActionProvider();  
```  
Convenience function to create a new instance of the action provider.  
  
---  
  
# src/tools/onramp/schemas.ts  
# Package / Component    
**onramp-schemas**  
  
## Imports  
- `z` from **zod** – used to build typed schemas for validation and serialization.  
  
## External Data, Input Sources  
| Field | Type | Description |  
|-------|------|-------------|  
| `country` | string | ISO 3166‑1 two‑digit country code (e.g., “US”). |  
| `subdivision` | string (optional) | ISO 3166‑2 subdivision code (e.g., “NY”), required when the country is US. |  
| `amountUsd` | number | Amount of funds to onramp. |  
| `assetId` | string | Identifier for the asset being onramped. |  
  
## Schema Definitions  
### GetOnrampAssetsSchema    
Defines the structure for user‑specific location data:  
- **country** – required country code.  
- **subdivision** – optional subdivision code, with a note that it is mandatory when `country` equals “US”.  
  
### OnrampSchema    
Specifies the payload for an onramp transaction:  
- **amountUsd** – numeric amount to be sent to the onramp service.  
- **assetId** – string identifier of the asset; a TODO comment indicates future expansion with an enum.  
  
These schemas can be imported elsewhere in the package to validate and type‑check user input before sending it to the backend or storing it locally.  
  
# src/tools/onramp/types.ts  
# Package / Component    
**onramp-config-types.ts**  
  
This file defines a set of TypeScript types that model the configuration data returned by an *Onramp* service, as well as a patched version that includes additional purchase‑currency information. It is intended to be imported wherever the Onramp API response needs to be typed or extended.  
  
## Imports    
No external imports are required; all types are defined locally in this file.  
  
## External Data / Input Sources    
The primary data source for these types is an HTTP endpoint that returns a JSON payload containing:  
- A list of countries (`OnrampConfigCountry[]`), each with its own subdivisions and payment methods.  
- An array of purchase currencies (`TokenInfo[]`) that will be merged into the base response.  
  
## Summary of Major Code Parts    
  
### 1. `OnrampPaymentMethod`  
```ts  
type OnrampPaymentMethod = {  
  id: string;  
};  
```  
*Represents a single payment method identifier used within a country.*  
  
### 2. `OnrampConfigResponseData`  
```ts  
type OnrampConfigResponseData = {  
  countries: OnrampConfigCountry[];  
};  
```  
*Base response structure containing an array of countries.*  
  
### 3. `OnrampConfigCountry`  
```ts  
type OnrampConfigCountry = {  
  id: string;  
  subdivisions: string[];  
  paymentMethods: OnrampPaymentMethod[];  
};  
```  
*Describes a country with its own subdivisions and the payment methods available there.*  
  
### 4. `TokenNetwork`  
```ts  
type TokenNetwork = {  
  name: string;  
  display_name: string;  
  contract_address: string;  
  chain_id: string;  
  icon_url: string;  
};  
```  
*A network‑specific representation of a token, including metadata and an icon URL.*  
  
### 5. `TokenInfo`  
```ts  
type TokenInfo = {  
  id: string;  
  name: string;  
  symbol: string;  
  networks: TokenNetwork[];  
  icon_url: string;  
};  
```  
*Describes a token that can be purchased; it aggregates multiple network representations.*  
  
### 6. `PatchedOnrampConfigResponseData`  
```ts  
export type PatchedOnrampConfigResponseData = OnrampConfigResponseData & {  
  purchase_currencies: TokenInfo[];  
};  
```  
*An exported composite type that extends the base response with an additional array of purchase currencies.*  
  
This file therefore provides a clean, strongly‑typed foundation for handling Onramp configuration data throughout the application.  
  
