# src/lib/contracts/coinbase-commerce.ts  
# coinbase-commerce-abi.ts    
Exported constant `COINBASE_COMMERCE_ABI` – a full contract ABI used by the **Coinbase Commerce** smart‑contract module.  
  
## Imports  
* None – the file only exports the ABI array.  
  
## External data sources  
The ABI itself is the sole external source; it describes all constructor arguments, events, errors and public functions of the contract.  
  
---  
  
## Summary of major code parts  
  
### 1. Constructor    
- **Inputs**: addresses for `IUniversalRouter`, `Permit2`, initial operator, fee destination, and wrapped native currency.    
- Sets up the contract’s core state variables (`_uniswap`, `_permit2`, etc.).  
  
### 2. Errors    
A set of custom error types:  
* `AlreadyProcessed`  
* `ExpiredIntent`  
* `IncorrectCurrency`  
* `InexactTransfer`  
* `InsufficientAllowance`  
* `InsufficientBalance`  
* `InvalidNativeAmount`  
* `InvalidSignature`  
* `InvalidTransferDetails`  
* `NativeTransferFailed`  
  
### 3. Events    
- `OperatorRegistered`, `OperatorUnregistered` – operator lifecycle events.    
- `OwnershipTransferred` – ownership transfer event.    
- `Paused` / `Unpaused` – pause state changes.    
- `Transferred` – generic transfer event with detailed fields (operator, id, recipient, sender, spent amount/currency).    
  
### 4. State‑view functions    
* `owner()` – returns contract owner address.    
* `permit2()` – returns the Permit2 contract address.    
* `sweeper()` – returns sweeper address.  
  
### 5. Operator & ownership management    
- `pause()`, `unpause()` – pause/unpause the contract.    
- `registerOperator()`, `registerOperatorWithFeeDestination()` – register an operator with optional fee destination.    
- `setSweeper(newSweeper)` – set a sweeper address.    
- `transferOwnership(newOwner)` – transfer ownership.  
  
### 6. Core swap & transfer functions    
Functions that perform swaps and transfers using Uniswap V3 or Permit2, all accepting a complex `TransferIntent` struct:  
  
| Function | Purpose |  
|----------|---------|  
| `subsidizedTransferToken()` | Transfer token with subsidy (no fee tier). |  
| `swapAndTransferUniswapV3Native()` | Swap & transfer via Uniswap V3 for native tokens. |  
| `swapAndTransferUniswapV3Token()` | Same as above but for ERC‑20 tokens. |  
| `transferNative()` | Direct native token transfer (payable). |  
| `transferToken()` | Transfer an ERC‑20 token with Permit2 signature data. |  
| `unwrapAndTransfer()` | Unwrap and transfer using Permit2. |  
| `wrapAndTransferPreApproved()` | Wrap & transfer pre‑approved tokens. |  
  
### 7. Sweep functions    
- `sweepETH()`, `sweepETHAmount(destination, amount)` – sweep ETH to a destination address.    
- `sweepToken(_token, destination)`, `sweepTokenAmount(_token, destination, amount)` – sweep ERC‑20 tokens.  
  
### 8. Miscellaneous swap helpers    
* `swapAndTransferUniswapV3TokenPreApproved()` – token transfer with pre‑approved Permit2 data.    
* `transferTokenPreApproved()` – token transfer using pre‑approved signature data.    
  
All functions are marked as `nonpayable` or `payable` where appropriate, and the ABI is exported as a constant for use by other modules.  
  
# src/lib/contracts/erc1155.ts  
# Component Overview    
**Component name:** `erc1155Abi` – a TypeScript module that exports the ABI for an ERC‑1155 token contract.    
  
## Imports    
No external imports are required; the file only declares and exports a constant.  
  
## External Data / Input Sources    
- The exported array `erc1155Abi` itself is the primary data source, providing the function signatures needed to interact with an ERC‑1155 compliant smart contract via libraries such as ethers.js or web3.js.    
  
# Summary of Major Code Parts    
  
## 1. Exported ABI Constant    
```ts  
export const erc1155Abi = [ ... ] as const;  
```  
* Declares a read‑only constant that holds the full ABI for an ERC‑1155 contract.    
* The `as const` assertion preserves literal types, enabling type‑safe usage in downstream code.  
  
## 2. Function Descriptions    
  
| Function | Inputs | Outputs | State Mutability |  
|----------|--------|---------|------------------|  
| **balanceOf** | `account: address`, `id: uint256` | `uint256` | view |  
| **balanceOfBatch** | `accounts: address[]`, `ids: uint256[]` | `uint256[]` | view |  
| **safeTransferFrom** | `from: address`, `to: address`, `id: uint256`, `amount: uint256`, `data: bytes` | – | nonpayable |  
| **safeBatchTransferFrom** | `from: address`, `to: address`, `ids: uint256[]`, `amounts: uint256[]`, `data: bytes` | – | nonpayable |  
| **supportsInterface** | `interfaceId: bytes4` | `bool` | view |  
  
* Each entry follows the standard ABI format, specifying input types, output types, and mutability.    
* The array is typed as a constant, ensuring that TypeScript infers exact literal types for each function signature.  
  
## 3. Usage Context    
- This module can be imported wherever an ERC‑1155 contract interaction is required (e.g., in a dApp or a backend service).    
- The ABI can be passed to a provider such as `ethers.Contract` to create typed contract instances, enabling compile‑time safety for function calls.  
  
