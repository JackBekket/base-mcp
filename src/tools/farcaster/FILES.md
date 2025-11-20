# src/tools/farcaster/index.ts  
# FarcasterActionProvider  
  
## Imports  
- **@coinbase/agentkit**    
  - `ActionProvider`, `CreateAction`, `EvmWalletProvider`, and type `Network`.  
- **viem/chains** – provides the base chain configuration (`base`).  
- **zod** – used for runtime schema validation (`z`).  
- Local modules:    
  - `FarcasterUsernameSchema` from `./schemas.js`.    
  - Type `NeynarUserResponse` from `./types.js`.  
  
## External Data & Input Sources  
| Source | Description |  
|--------|-------------|  
| Environment variable `NEYNAR_API_KEY` | API key for Neynar service. |  
| Endpoint `https://api.neynar.com/v2/farcaster/user/search` | Returns user data in JSON format. |  
| Function argument | `args: z.infer<typeof FarcasterUsernameSchema>` – expects a `username` string. |  
  
## Class Overview  
```ts  
export class FarcasterActionProvider extends ActionProvider<EvmWalletProvider>  
```  
Provides an action that resolves a Farcaster username to an Ethereum address, using the Neynar API.  
  
### Constructor  
- Calls `super('farcaster', [])`, initializing the provider with name `'farcaster'` and no default actions.  
  
### `@CreateAction` Decorated Method: `farcasterUsername`  
- **Purpose**: Resolve a Farcaster username to an Ethereum address.  
- **Parameters**    
  - `walletProvider`: instance of `EvmWalletProvider`.    
  - `args`: inferred from `FarcasterUsernameSchema`.  
- **Workflow**    
  1. Extracts `username` from args.    
  2. Reads API key from environment (`NEYNAR_API_KEY`).    
  3. Calls Neynar API with query parameter `q=<encoded username>`.    
 4. Validates response status; throws error if not OK.    
 5. Parses JSON into `NeynarUserResponse`.    
 6. Checks for users, finds matching user (case‑insensitive).    
 7. Ensures the user has verified Ethereum addresses.    
 8. Picks primary address or first fallback.    
 9. Returns a JSON stringified object containing success flag, username, fid, and `ethAddress`.  
  
### Network Support  
```ts  
supportsNetwork(network: Network): boolean {  
  return network.chainId === String(base.id);  
}  
```  
Confirms that the provider supports the chain whose ID matches `base.id` from viem/chains.  
  
---  
  
# src/tools/farcaster/schemas.ts  
# Package / Component    
**Farcaster Username Schema**  
  
## Imports  
- `z` from the **Zod** library – used for schema validation and type inference.  
  
## External Data / Input Sources  
- No external data sources are referenced directly in this file; it simply defines a Zod schema that can be imported elsewhere in the project to validate or parse Farcaster usernames.  
  
## Summary of Major Code Parts  
  
### 1. Schema Definition    
```ts  
export const FarcasterUsernameSchema = z.object({  
  username: z  
    .string()  
    .describe('The Farcaster username to resolve to an Ethereum address'),  
});  
```  
- **`z.object({...})`** creates a Zod schema for an object.  
- The schema contains one property:  
  - `username`: a string field that is described as “The Farcaster username to resolve to an Ethereum address”.  
- The exported constant can be imported by other modules (e.g., API handlers, database models) to validate or parse user data.  
  
### 2. Export Statement    
- The schema is exported as a named export (`FarcasterUsernameSchema`) so it can be reused across the codebase without needing default imports.  
  
---  
  
# src/tools/farcaster/types.ts  
# Package / Component    
**NeynarUserResponse Type Definition**  
  
## Imports    
None – this file only declares a TypeScript type.  
  
## External Data Sources    
The `NeynarUserResponse` type represents the JSON payload returned by the Neynar API when querying user information. It is expected to be consumed by client code that calls the Neynar endpoint and needs to parse the response into strongly‑typed objects.  
  
## Summary of Major Code Parts    
  
### 1️⃣ Type Declaration    
```ts  
export type NeynarUserResponse = {  
  result: {  
    users: {  
      fid: number;  
      username: string;  
      verified_addresses: {  
        eth_addresses: string[];  
        primary: {  
          eth_address: string;  
        };  
      };  
    }[];  
  };  
};  
```  
* **Purpose** – Provides a clear, typed shape for the Neynar API response.    
* **Structure** – The top‑level object contains a `result` field that holds an array of users. Each user has:  
  * `fid`: numeric identifier  
  * `username`: string handle  
  * `verified_addresses`: an object with:  
    * `eth_addresses`: list of Ethereum addresses (string[])  
    * `primary`: the primary address (`eth_address`) used for further operations  
  
### 2️⃣ Nested Property Details    
* The `users` array allows multiple user entries to be returned in a single API call.    
* Each entry’s `verified_addresses` is split into an array and a dedicated `primary` field, enabling easy access to the main address while still keeping all addresses available.  
  
### 3️⃣ Usage Context    
This type would typically be imported by service modules that:  
1. Make HTTP requests to Neynar.  
2. Deserialize JSON responses into this structure.  
3. Pass the resulting objects downstream (e.g., to UI components or state stores).  
  
---  
  
