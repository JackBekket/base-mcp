# Base‑MCP ERC‑20 Action Provider

The `src/tools/erc20` package implements a lightweight action provider for interacting with ERC‑20 contracts on the **Base** and **Base Sepolia** networks.  
It exposes two actions – one to read an account’s balance, another to transfer tokens – and bundles them into a reusable provider that can be consumed by Coinbase AgentKit or any other EVM‑wallet‑based workflow.

---

## Project structure

```
src/
└─ tools/
   └─ erc20/
      ├─ index.ts
      └─ schemas.ts
```

* `index.ts` – the main provider implementation.  
* `schemas.ts` – Zod validation schemas used by the actions.

---

## Environment / configuration

| Variable / flag | Description |
|------------------|-------------|
| **Network chain ID** (`network: Network`) | Determines whether the provider is active on Base or Base Sepolia; passed automatically by AgentKit. |
| **Action names** | `erc20_balance` and `erc20_transfer`. These are exposed via the `@CreateAction` decorator and can be referenced in CLI commands or workflow definitions. |
| **Contract address** | Provided through the schemas (`Erc20BalanceSchema`, `Erc20TransferSchema`). |

No explicit command‑line flags or external config files are required; all data is supplied by the provider’s constructor and the action arguments.

---

## How the code works

### 1. Provider class  
```ts
export class BaseMcpErc20ActionProvider extends ActionProvider<EvmWalletProvider> {
```
* Extends AgentKit’s `ActionProvider` for an EVM wallet, allowing us to register custom actions with `@CreateAction`.

### 2. Constructor  
```ts
constructor() { super('baseMcpErc20', []); }
```
Initialises the provider with a unique name (`'baseMcpErc20'`) and no default actions.

### 3. `erc20Balance` action  
* Decorated as `"erc20_balance"`.  
* Calls the ERC‑20 contract’s `balanceOf` function via `encodeFunctionData(erc20Abi, 'balanceOf', …)`.  
* Reads the token decimals with a second read call to `decimals`.  
* Formats the raw balance into human‑readable units using `formatUnits`.  
* Returns a JSON string containing the balance and a link to BaseScan.

### 4. `erc20Transfer` action  
* Decorated as `"erc20_transfer"`.  
* Validates source/destination addresses, reads decimals, converts the transfer amount with `parseUnits`, then sends a transaction calling the contract’s `transfer` function.  
* Returns a JSON string containing the transaction hash and a BaseScan link.

### 5. Network support check  
```ts
supportsNetwork(network: Network): boolean { … }
```
Returns true if the provider is used on either Base or Base Sepolia, based on the network chain ID.

### 6. Factory export  
```ts
export const baseMcpErc20ActionProvider = () => new BaseMcpErc20ActionProvider();
```
Convenience helper that creates a new instance of the provider for use elsewhere in the package or by AgentKit’s workflow engine.

---

## Relations between code entities

| Entity | Depends on | Notes |
|--------|------------|-------|
| `BaseMcpErc20ActionProvider` | `Erc20BalanceSchema`, `Erc20TransferSchema`, `constructBaseScanUrl`, `chainIdToChain` | The provider uses the schemas for argument validation and the helper to build a BaseScan URL. |
| `erc20_balance` action | `encodeFunctionData`, `formatUnits`, `parseUnits` | Reads contract state, formats it, and returns JSON. |
| `erc20_transfer` action | Same helpers as above plus `isAddress` for address validation. |

The two actions are independent but share the same underlying logic: they both read the token’s decimals to correctly scale amounts.

---

## Edge cases & launch scenarios

* **Network support** – The provider automatically detects whether it is running on Base or Base Sepolia via `supportsNetwork`.  
* **CLI usage** – In an AgentKit workflow you can invoke the actions like:  

  ```bash
  agentkit run baseMcpErc20 --action erc20_balance --args '{"contractAddress":"0x…"}'
  agentkit run baseMcpErc20 --action erc20_transfer --args '{"contractAddress":"0x…","toAddress":"0x…","amount":"10.5"}'
  ```

* **Debugging** – The JSON output of each action can be inspected in the AgentKit logs; the BaseScan link is handy for quick verification.

---

## Summary

The `src/tools/erc20` package bundles a reusable ERC‑20 action provider that:

1. Reads an account’s balance on Base/Base Sepolia.  
2. Transfers tokens to another address.  
3. Exposes both actions via AgentKit’s `@CreateAction`.  
4. Uses Zod schemas for input validation and type safety.  

It can be dropped into any AgentKit‑based workflow that needs ERC‑20 interactions on the Base network.