# src/tools/contracts/index.ts  
# Package / Component    
**`BaseMcpContractActionProvider`** – a provider that exposes an action for calling a contract function on the Base (and Base Sepolia) networks, built with Coinbase’s AgentKit and Viem tooling.  
  
## Imports  
| Source | Items |  
|--------|-------|  
| `@coinbase/agentkit` | `ActionProvider`, `CreateAction`, `EvmWalletProvider`, type `Network` |  
| `viem` | `encodeFunctionData`, `isAddress`, type `Abi`, type `AbiFunction` |  
| `viem/chains` | `base`, `baseSepolia` |  
| `zod` | type `z` |  
| `../../chains.js` | `chainIdToChain` |  
| `../utils/index.js` | `constructBaseScanUrl` |  
| `./schemas.js` | `CallContractSchema` |  
  
## External Data & Input Sources  
* **ABI** – passed in the action arguments (`args.abi`) and parsed into a Viem `Abi`.  
* **Contract address** – validated with `isAddress`; comes from `args.contractAddress`.  
* **Function name & args** – defined by the schema `CallContractSchema` (inferred via `z.infer<typeof CallContractSchema>`).  
* **Network chain ID** – used to resolve the correct chain object (`chainIdToChain`) and later construct a scan URL.  
  
## Summary of Major Code Parts  
  
### 1. Class Declaration  
```ts  
export class BaseMcpContractActionProvider extends ActionProvider<EvmWalletProvider> { … }  
```  
* Extends `ActionProvider` specialized for an EVM wallet provider.  
* Provides the action name `'baseMcpContract'`.  
  
### 2. Constructor  
```ts  
constructor() {  
  super('baseMcpContract', []);  
}  
```  
* Calls the parent constructor with a unique identifier and an empty array of dependencies.  
  
### 3. `callContract` Action (decorated with `@CreateAction`)  
#### Purpose  
Executes a contract function call on Base or Base Sepolia, returning either a read result or a transaction hash/URL.  
  
#### Flow  
1. **ABI Parsing** – attempts to parse the supplied ABI string into a Viem `Abi`. Errors are caught and re‑thrown with context.  
2. **Address Validation** – ensures the contract address is valid (`isAddress`).  
3. **Function Lookup** – finds the specific function definition in the ABI by name.  
4. **Chain Resolution** – obtains the chain object for the wallet’s network via `chainIdToChain`.  
5. **Read or Send**    
   * If the function is a view/pure, it performs a read (`walletProvider.readContract`) and returns the result as a string.    
   * Otherwise, it sends a transaction (`walletProvider.sendTransaction`) with encoded calldata and value.  
6. **Result Packaging** – constructs a BaseScan URL for the transaction and returns a JSON string containing the hash and link.  
  
### 4. `supportsNetwork` Method  
```ts  
supportsNetwork(network: Network): boolean { … }  
```  
* Declares support for the Base (`base.id`) and Base Sepolia (`baseSepolia.id`) networks by comparing chain IDs.  
  
### 5. Factory Export  
```ts  
export const baseMcpContractActionProvider = () =>  
  new BaseMcpContractActionProvider();  
```  
* Provides a convenient factory function to instantiate the provider.  
  
---  
  
# src/tools/contracts/schemas.ts  
# Package / Component    
**CallContractSchema** – a Zod schema that describes the shape of a call to an Ethereum smart‑contract. It is intended to be used wherever contract calls are constructed, e.g., in a transaction builder or a contract‑interaction service.  
  
## Imports  
| Import | Source |  
|--------|--------|  
| `z` | `'zod'` – the Zod validation library that provides schema building utilities.|  
  
## External Data / Input Sources    
The schema references several external data points that are expected to be supplied at runtime:  
- **contractAddress** – a string containing the Ethereum address of the target contract.    
- **functionName** – the name of the function to invoke on the contract.    
- **functionArgs** – an array of strings representing the arguments for the function call.    
- **abi** – a JSON‑encoded ABI (Application Binary Interface) that describes the contract’s functions and events.    
- **value** – an optional string indicating how much Ether should be sent with the transaction.  
  
## Summary of Major Code Parts    
  
### 1. Schema Definition  
```ts  
export const CallContractSchema = z.object({  
  ...  
});  
```  
Creates a Zod object schema that can be used to validate and type‑check contract call payloads.  
  
### 2. Field Descriptions    
- **contractAddress** – `z.string()` with description “The address of the contract to call”.    
- **functionName** – `z.string()` with description “The name of the function to call”.    
- **functionArgs** – `z.array(z.string())` with description “The arguments to pass to the function”.    
- **abi** – `z.string()` with description “The ABI of the contract”.    
- **value** – `z.string().optional()` with description “The value of ETH to send with the transaction”.  
  
Each field is annotated with a human‑readable description, making the schema self‑documenting.  
  
### 3. Optional Value Field  
`value` is marked optional, allowing callers to omit it if no Ether needs to be sent. This flexibility supports both simple and complex contract calls.  
  
---  
  
