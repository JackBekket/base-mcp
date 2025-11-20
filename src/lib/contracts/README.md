# Contracts Library

The `src/lib/contracts` directory contains two TypeScript modules that export the ABI definitions for two smart‑contract components: **Coinbase Commerce** and **ERC‑1155**.  
These ABIs are intended to be imported by other parts of the project (e.g., dApp logic, backend services, or test suites) so that contract interactions can be typed and compile‑time safe.

---

## File structure

```
src/
└─ lib/
   └─ contracts/
      ├─ coinbase-commerce.ts
      └─ erc1155.ts
```

* `coinbase-commerce.ts` – exports the constant `COINBASE_COMMERCE_ABI`.
* `erc1155.ts` – exports the constant `erc1155Abi`.

---

## Environment variables, flags & command‑line arguments

| Variable / Flag | Purpose |
|------------------|---------|
| None – the module only exports constants. |

If this library is compiled as part of a larger build (e.g., via `tsc` or `webpack`), no special environment variables are required; simply import the exported constants.

---

## How the package can be launched / used

* **As a library**: Import the ABIs into any TypeScript file that needs to interact with the corresponding contracts, e.g.:

  ```ts
  import { COINBASE_COMMERCE_ABI } from './lib/contracts/coinbase-commerce';
  import { erc1155Abi } from './lib/contracts/erc1155';
  ```

* **As a CLI / main package**: If this directory is part of a larger command‑line tool, the exported constants can be referenced by any script that creates an `ethers.Contract` instance or similar.

---

## Summary of logic

### Coinbase Commerce ABI (`COINBASE_COMMERCE_ABI`)
* Describes a contract that manages operators, ownership, and swap/transfer operations.
* Functions include:
  * **Constructor** – sets core state variables such as `_uniswap`, `_permit2`, etc.
  * **Events** – `OperatorRegistered`, `OwnershipTransferred`, `Paused`, `Unpaused`, `Transferred`.
  * **State‑view functions** – `owner()`, `permit2()`, `sweeper()`.
  * **Operator & ownership management** – `pause()`, `unpause()`, `registerOperator*`, `setSweeper(newSweeper)`, `transferOwnership(newOwner)`.
  * **Core swap & transfer** – a set of functions that perform swaps via Uniswap V3 or Permit2, all accepting a complex `TransferIntent` struct.
  * **Sweep helpers** – `sweepETH()`, `sweepToken()` and related amount‑specific variants.

### ERC‑1155 ABI (`erc1155Abi`)
* Provides the standard ERC‑1155 interface:
  * `balanceOf(account, id)`
  * `balanceOfBatch(accounts, ids)`
  * `safeTransferFrom(from, to, id, amount, data)`
  * `safeBatchTransferFrom(from, to, ids, amounts, data)`
  * `supportsInterface(interfaceId)`

These ABIs are exported as read‑only constants (`as const`) so that downstream code can use them with full type safety.

---

## Relations between entities

* The two ABI modules are independent but share a common purpose: they expose the function signatures of smart contracts for consumption by other parts of the project.
* No direct interdependencies exist within this directory; however, any module that imports both constants will be able to interact with both contracts in a single transaction or batch.

---

## Edge cases

* **Missing ABI** – If either file is omitted, downstream modules that rely on it will fail at compile time. Ensure both files are present.
* **Build order** – The TypeScript compiler must process `src/lib/contracts` before any module that imports from it; a simple `tsconfig.json` with `"include": ["src/**/*.ts"]` suffices.

---