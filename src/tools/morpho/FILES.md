# src/tools/morpho/graphql.ts  
# Package / Component    
**morphoApiClient**  
  
## Imports    
```ts  
import { GraphQLClient } from 'graphql-request';  
```  
* `GraphQLClient` – a lightweight client for executing GraphQL queries, imported from the **graphql-request** package.  
  
---  
  
## External Data & Input Sources    
| Source | Description |  
|--------|-------------|  
| `MORPHO_GRAPHQL_ENDPOINT` | URL of the MorphO GraphQL API (`https://blue-api.morpho.org/graphql`). |  
  
---  
  
## Code Summary    
  
### 1. Import Section    
The file pulls in the `GraphQLClient` constructor from the **graphql-request** library, which will be used to create a reusable client instance.  
  
### 2. Endpoint Configuration    
A constant named `MORPHO_GRAPHQL_ENDPOINT` holds the base URL for all GraphQL requests that this module will perform. This keeps the endpoint definition in one place and makes it easy to change if needed.  
  
### 3. Client Initialization & Export    
```ts  
export const morphoApiClient = new GraphQLClient(MORPHO_GRAPHQL_ENDPOINT);  
```  
* Instantiates a `GraphQLClient` with the configured endpoint.  
* Exports the instance as `morphoApiClient`, allowing other modules in the package to import and use this client for making API calls.  
  
---  
  
This file serves as a simple, centralized GraphQL client configuration that can be imported elsewhere in the project.  
  
# src/tools/morpho/handlers.ts  
# getMorphoVaultsHandler (module)  
  
## External data & input sources    
| Source | Description |  
|--------|-------------|  
| `wallet` | A `WalletClient` instance from the *viem* library, providing chain information and other wallet‑related data. |  
| `args` | An object that conforms to the schema defined in `GetMorphoVaultsSchema`. The function infers its shape via `z.infer<typeof GetMorphoVaultsSchema>`, ensuring type safety for the incoming arguments. |  
| `getMorphoVaults` | A helper exported from `./utils.js` that performs the actual data fetching logic (e.g., API call, DB query). |  
  
---  
  
## Imports    
```ts  
import type { WalletClient } from 'viem';  
import type { z } from 'zod';  
import { GetMorphoVaultsSchema } from './schemas.js';  
import { getMorphoVaults } from './utils.js';  
```  
* `WalletClient` – type definition for the wallet client.    
* `z` – Zod schema utilities used to infer argument types.    
* `GetMorphoVaultsSchema` – runtime validation schema for the handler’s arguments.    
* `getMorphoVaults` – async function that retrieves vault data.  
  
---  
  
## Function signature    
```ts  
export async function getMorphoVaultsHandler(  
  wallet: WalletClient,  
  args: z.infer<typeof GetMorphoVaultsSchema>,  
): Promise<string>  
```  
* Exports an asynchronous handler that accepts a wallet client and validated arguments, returning a JSON string of the fetched vault data.  
  
---  
  
## Implementation details    
1. **Chain ID extraction** – `wallet.chain?.id` safely pulls the chain identifier from the wallet client (optional chaining ensures robustness).    
2. **Asset symbol handling** – `args.assetSymbol ?? ''` provides a default empty string if no asset symbol is supplied, preventing undefined values.    
3. **Data fetching** – Calls `getMorphoVaults` with an object containing the chain ID and asset symbol; this function returns a promise that resolves to the vault data structure.    
4. **Result serialization** – The resolved vault data is stringified via `JSON.stringify(vaults)` before being returned, making it ready for downstream consumption (e.g., API response or storage).  
  
---  
  
## Return value    
The handler ultimately returns a JSON‑encoded string representation of the fetched Morpho vaults, allowing callers to consume the data as plain text.  
  
# src/tools/morpho/index.ts  
# Package / Component    
**BaseMcpMorphoActionProvider** – an action provider that exposes a single “get_morpho_vaults” action for the Morpho protocol on the Base network.  
  
## Imports  
```ts  
import {  
  ActionProvider,  
  CreateAction,  
  EvmWalletProvider,  
  type Network,  
} from '@coinbase/agentkit';  
import { base } from 'viem/chains';  
import type { z } from 'zod';  
import { GetMorphoVaultsSchema } from './schemas.js';  
import { getMorphoVaults } from './utils.js';  
```  
* **@coinbase/agentkit** – core SDK types and decorators.    
* **viem/chains** – provides the Base chain definition (`base`).    
* **zod** – schema inference for action arguments.    
* Local modules: `GetMorphoVaultsSchema` (input validation) and `getMorphoVaults` (utility that fetches vault data).  
  
## External Data / Input Sources  
| Source | Purpose |  
|--------|---------|  
| `GetMorphoVaultsSchema` | Defines the shape of arguments for the action. |  
| `getMorphoVaults` util | Performs the actual API call to Morpho and returns raw vault data. |  
| `base.id` (from viem/chains) | Chain ID used to filter supported networks. |  
  
## Code Summary  
  
### 1. Class Definition  
```ts  
export class BaseMcpMorphoActionProvider extends ActionProvider<EvmWalletProvider> {  
  constructor() {  
    super('baseMcpMorpho', []);  
  }  
```  
* Extends `ActionProvider` with a wallet provider type of `EvmWalletProvider`.    
* The constructor registers the provider under the name **“baseMcpMorpho”** and initializes it with an empty array of actions.  
  
### 2. Action: `get_morpho_vaults`  
```ts  
@CreateAction({  
    name: 'get_morpho_vaults',  
    description: 'Get the vaults available for a particular asset on Morpho',  
    schema: GetMorphoVaultsSchema,  
})  
async getMorphoVaults(  
  walletProvider: EvmWalletProvider,  
  args: z.infer<typeof GetMorphoVaultsSchema>,  
) {  
  const vaults = await getMorphoVaults({  
    chainId: Number(walletProvider.getNetwork().chainId),  
    assetSymbol: args.assetSymbol ?? '',  
  });  
  
  return JSON.stringify(vaults);  
}  
```  
* Decorated with `@CreateAction` to expose it as an action that can be invoked by the agent kit.    
* Accepts a wallet provider and arguments inferred from `GetMorphoVaultsSchema`.    
* Calls the local utility `getMorphoVaults`, passing the chain ID (converted to number) and an optional asset symbol.    
* Returns the result serialized as JSON.  
  
### 3. Network Support Check  
```ts  
supportsNetwork(network: Network): boolean {  
  return network.chainId === String(base.id);  
}  
```  
* Indicates that this provider only supports networks whose `chainId` matches the Base chain ID (`base.id`).    
  
### 4. Exported Factory  
```ts  
export const baseMcpMorphoActionProvider = () =>  
  new BaseMcpMorphoActionProvider();  
```  
* Provides a convenient factory function for creating an instance of the provider.  
  
---  
  
This file defines a single action provider that can be used by other components in the package to query Morpho vaults on the Base network.  
  
# src/tools/morpho/queries.ts  
# GetVaultsQuery Module  
  
## Imports  
```ts  
import { gql } from 'graphql-request';  
```  
* `gql` – a tagged‑template literal helper from the **graphql-request** library that allows us to write GraphQL queries in a readable format.  
  
---  
  
## External Data & Input Sources    
The module defines a single exported constant, `GET_VAULTS_QUERY`, which contains a GraphQL query string.    
* **External data source:** Morpho’s GraphQL endpoint (the URL is not shown here but would be supplied when the query is executed).    
* **Input parameters:**    
  * `$chainId` – an integer identifying the blockchain network.    
  * `$assetSymbol` – a string specifying the asset symbol to filter on.  
  
---  
  
## Summary of Major Code Parts  
  
### 1. Query Definition (`GET_VAULTS_QUERY`)  
- Declared as a constant using `gql` tagged template literal.  
- The query is named **VaultsQuery** and accepts two variables: `$chainId` (Int) and `$assetSymbol` (String).  
- It requests the `vaults` field with:  
  - **Filter:** `where: { chainId_in: [$chainId], assetSymbol_in: [$assetSymbol] }`  
  - **Ordering:** by `TotalAssetsUsd` in descending order.  
- The returned structure includes:  
  - `items`: an array of vault objects, each containing:  
    * `asset` (address, name, symbol)  
    * `address`, `name`  
    * `liquidity` (`usd`, `underlying`)  
    * `metadata` (`description`, `forumLink`)  
    * `riskAnalysis` (`provider`, `score`)  
  
### 2. Export  
- The constant is exported with the keyword `export const`, making it available to other modules in the same package.  
  
---  
  
This file serves as a reusable GraphQL query definition that can be imported wherever vault data needs to be fetched from Morpho’s API. It encapsulates all necessary fields and ordering logic, allowing callers to supply only the two variables (`chainId` and `assetSymbol`).  
  
# src/tools/morpho/schemas.ts  
# GetMorphoVaultsSchema (Component)  
  
## Imports    
```ts  
import { z } from 'zod';  
```  
* `z` – the Zod schema builder, imported from the **zod** library.  
  
---  
  
## External Data / Input Sources    
- **assetSymbol**: an optional string that represents the asset symbol used to filter vaults when querying Morpho.    
  - This field is described as “Asset symbol by which to filter vaults”.  
  
---  
  
## Schema Definition    
  
### `GetMorphoVaultsSchema`  
```ts  
export const GetMorphoVaultsSchema = z  
  .object({  
    assetSymbol: z  
      .string()  
      .optional()  
      .describe('Asset symbol by which to filter vaults'),  
  })  
  .strip()  
  .describe('Get the list of vaults from Morpho');  
```  
  
- **Purpose**: Defines a Zod schema for retrieving a list of vaults from the Morpho system.    
- **Structure**:  
  - `assetSymbol`: optional string field; used as a filter criterion.  
  - `.strip()` removes any unknown keys when parsing/serializing, ensuring only defined properties are kept.  
  - Descriptions provide human‑readable context for both the field and the overall schema.  
  
---  
  
## Summary of Major Code Parts    
  
| Section | Description |  
|---------|-------------|  
| **Imports** | Pulls in Zod’s `z` object to build schemas. |  
| **Schema Object** | Declares an object with a single optional string property, `assetSymbol`. |  
| **Field Description** | Adds a description for the field to aid documentation and debugging. |  
| **Schema Description** | Provides a top‑level description of what the schema represents (retrieving vaults). |  
| **Export** | Makes the schema available for import elsewhere in the package. |  
  
This component serves as a reusable validation/serialization definition that can be imported wherever a request to fetch Morpho vaults is needed, ensuring consistent shape and documentation across the codebase.  
  
# src/tools/morpho/types.ts  
# Package / Component Name  
**morpho-vault-types**  
  
## Imports  
No external imports are required for this file.  
  
## External Data & Input Sources  
This module defines TypeScript types that represent the shape of data returned from a Morpho vault API endpoint.    
- `MorphoVault` – represents an individual vault with its asset details, liquidity metrics, and risk analysis.    
- `MorphoVaultsResponse` – represents the response payload containing an array of `MorphoVault` items.  
  
## Summary of Major Code Parts  
  
### 1️⃣ `export type MorphoVault`  
Defines a single vault object:  
- **asset**: contains address, name, and symbol of the underlying asset.    
- **address** & **name**: top‑level identifiers for the vault itself.    
- **liquidity**: USD value and underlying amount.    
- **metadata**: description and forum link.    
- **riskAnalysis**: optional array of provider/score pairs.  
  
### 2️⃣ `export type MorphoVaultsResponse`  
Defines a wrapper object that holds an array of vault items under the property `vaults.items`. This matches the expected API response structure for fetching multiple vaults.  
  
These types can be used throughout the package to strongly‑type API responses, component props, or Redux state slices related to Morpho vault data.  
  
# src/tools/morpho/utils.ts  
**Package / Component Name**    
`getMorphoVaults`  
  
---  
  
## Imports  
  
| Import | Source | Purpose |  
|--------|--------|---------|  
| `base` | `'viem/chains'` | Provides chain configuration (default `chainId`). |  
| `morphoApiClient` | `'./graphql.js'` | GraphQL client used to send requests. |  
| `GET_VAULTS_QUERY` | `'./queries.js'` | Pre‑defined GraphQL query string for fetching vaults. |  
| `MorphoVaultsResponse` | `'./types.js'` | Type definition for the response shape of the API call. |  
  
---  
  
## External Data / Input Sources  
  
* **GraphQL endpoint** – The function sends a request via `morphoApiClient`, which is expected to be configured elsewhere in the package.  
* **Query string** – `GET_VAULTS_QUERY` contains the GraphQL query that retrieves vault data; it is imported from a local module.  
* **Parameters** – The function accepts an object with optional `chainId` (defaults to `base.id`) and required `assetSymbol`. These are passed as variables to the GraphQL request.  
  
---  
  
## Summary of Major Code Parts  
  
### 1. Function Signature & Parameters    
```ts  
export async function getMorphoVaults({  
  chainId = base.id,  
  assetSymbol,  
}: {  
  chainId?: number;  
  assetSymbol: string;  
})  
```  
* Declares an asynchronous exported function.  
* Accepts a destructured object with `chainId` (defaulting to the id from `base`) and `assetSymbol`.  
* Types are explicitly annotated for clarity.  
  
### 2. API Request    
```ts  
const data = await morphoApiClient.request<MorphoVaultsResponse>(  
    GET_VAULTS_QUERY,  
    {  
      chainId,  
      assetSymbol,  
    },  
);  
```  
* Calls the GraphQL client’s `request` method, passing the query and variables.  
* Uses a generic type argument (`<MorphoVaultsResponse>`) to ensure TypeScript knows the shape of the returned data.  
  
### 3. Return Value    
```ts  
return data.vaults.items;  
```  
* Extracts the `items` array from the nested response structure and returns it directly, making the function a thin wrapper around the API call.  
  
---  
  
This file serves as a simple helper that abstracts away the details of fetching Morpho vault information for a given chain and asset symbol. It can be imported by other modules in the package to retrieve vault data without needing to know the underlying GraphQL query or client configuration.  
  
