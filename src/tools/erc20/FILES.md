# src/tools/erc20/index.ts  
**Package / Component**    
`BaseMcpErc20ActionProvider` – a provider for ERC‑20 token interactions on the Base Sepolia network, built with Coinbase AgentKit and Viem utilities.  
  
---  
  
## Imports  
| Source | Items imported |  
|--------|----------------|  
| `@coinbase/agentkit` | `ActionProvider`, `CreateAction`, `EvmWalletProvider`, type `Network` |  
| `viem` | `encodeFunctionData`, `erc20Abi`, `formatUnits`, `isAddress`, `parseUnits` |  
| `viem/chains` | `base`, `baseSepolia` |  
| `zod` | type `z` |  
| `../../chains.js` | `chainIdToChain` |  
| `../utils/index.js` | `constructBaseScanUrl` |  
| `./schemas.js` | `Erc20BalanceSchema`, `Erc20TransferSchema` |  
  
---  
  
## External data & input sources  
* **Wallet provider** – an instance of `EvmWalletProvider` that supplies the wallet address, network information and transaction execution.  
* **ERC‑20 contract address** – passed in both actions (`erc20_balance` and `erc20_transfer`) via the schemas.  
* **Network chain ID** – used to determine whether the provider supports Base or Base Sepolia.  
  
---  
  
## Code Overview  
  
### 1. Class definition  
```ts  
export class BaseMcpErc20ActionProvider extends ActionProvider<EvmWalletProvider> {  
```  
The provider extends `ActionProvider` specialized for an EVM wallet, enabling it to register custom actions with the `@CreateAction` decorator.  
  
### 2. Constructor  
```ts  
constructor() { super('baseMcpErc20', []); }  
```  
Initializes the action provider with a unique name (`'baseMcpErc20'`) and an empty array of default actions.  
  
### 3. `erc20Balance` action  
* Decorated with `@CreateAction`, exposing it as `"erc20_balance"`.  
* Reads the ERC‑20 balance by calling the contract’s `balanceOf` function.  
* Retrieves token decimals via a second read call to `decimals`.  
* Formats the raw balance into human‑readable units using `formatUnits`.  
  
### 4. `erc20Transfer` action  
* Decorated with `@CreateAction`, exposing it as `"erc20_transfer"`.  
* Validates both source and destination addresses.  
* Reads token decimals, converts the transfer amount to atomic units (`parseUnits`), then sends a transaction calling the contract’s `transfer` function.  
* Returns a JSON string containing the transaction hash and a link to BaseScan.  
  
### 5. Network support check  
```ts  
supportsNetwork(network: Network): boolean { … }  
```  
Returns true if the provider is used on either Base or Base Sepolia, based on the network chain ID.  
  
### 6. Exported factory function  
```ts  
export const baseMcpErc20ActionProvider = () => new BaseMcpErc20ActionProvider();  
```  
Convenience export that creates a new instance of the provider for use elsewhere in the package.  
  
---  
  
**<end_of_output>**  
  
# src/tools/erc20/schemas.ts  
**Package / Component Name**    
`erc20-schemas`  
  
---  
  
## Imports  
| Import | Source |  
|--------|--------|  
| `z` | `'zod'` |  
  
The file imports the Zod library, which is used to create strongly‑typed validation schemas.  
  
---  
  
## External Data & Input Sources  
- **ERC‑20 contract address** – The address of an ERC‑20 token contract.    
- **Recipient address** – The address that will receive a transfer.    
- **Transfer amount** – The number of tokens to move (represented as a string for precision).  
  
These schemas are intended to be consumed by other parts of the package, such as API request builders or database mappers.  
  
---  
  
## Summary of Major Code Parts  
  
### 1️⃣ `Erc20BalanceSchema`  
A Zod object schema that validates an input containing:  
- `contractAddress`: a string describing the contract address for which to get the balance.    
This schema is exported so it can be reused wherever a balance query needs validation.  
  
### 2️⃣ `Erc20TransferSchema`  
Another Zod object schema that validates an input containing:  
- `contractAddress`: the ERC‑20 token contract address from which tokens will be transferred.  
- `toAddress`: the recipient’s address.  
- `amount`: the amount of tokens to transfer (as a string).  
  
Both schemas are exported constants, making them available for import in other modules.  
  
---  
  
These two schemas form the core data contracts for interacting with ERC‑20 token balances and transfers within the package. They provide type safety and documentation via `.describe()` calls, which can be leveraged by downstream code or generated API docs.  
  
