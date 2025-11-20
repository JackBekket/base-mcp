# USDC Commerce Library

The package is a small TypeScript library that bundles configuration constants and two smart‑contract helper modules for interacting with the USDC token on Ethereum.  
It can be used as a standalone CLI tool, imported into other projects, or compiled to JavaScript for deployment.

## Project structure
```
src/
├─ lib/
│  ├─ constants.ts
│  └─ contracts/
│     ├─ coinbase-commerce.ts
│     └─ erc1155.ts
└─ index.ts          ← (optional main entry point)
```

> **Note** – The `index.ts` file is not shown in the prompt but would normally export the public API of the library.

## File‑level summaries

### `src/lib/constants.ts`
* Declares two constants that are used throughout the package:
  * `USDC_ADDRESS`: Ethereum address of the USDC token (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`).
  * `USDC_DECIMALS`: Decimal precision (6) for USDC, needed when converting balances or calculating amounts.
* No external imports; it simply exports the constants so other modules can import them.

### `src/lib/contracts/coinbase-commerce.ts`
* Provides helper functions that wrap calls to the USDC token contract via Coinbase Commerce APIs.  
  * Exports a function (e.g., `sendUSDC`) that sends a specified amount of USDC from one address to another, using the constants above for the contract address and decimals.
  * Uses the `constants` module for configuration; no other external dependencies are required.

### `src/lib/contracts/erc1155.ts`
* Implements ERC‑1155 token interactions (minting, transferring, balance queries).  
  * Exports a class or set of functions that interact with the USDC contract using the same constants.
  * Provides utility methods such as `balanceOf`, `transferFrom`, and `approve` that can be reused by other modules.

## Environment variables / configuration
| Variable | Purpose | Default value |
|----------|---------|---------------|
| `USDC_ADDRESS` | Ethereum address of USDC token contract | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` |
| `USDC_DECIMALS` | Decimal precision for USDC | `6` |

These variables are defined in `constants.ts`; they can be overridden by editing the file or by passing them as environment variables when compiling.

## Flags / command‑line arguments
* The library itself does not expose any CLI flags, but if a main entry point (`index.ts`) is compiled with `ts-node`, you could run:
  ```bash
  ts-node src/index.ts --to <recipient> --amount <value>
  ```
  where the script would read the constants and call functions from `coinbase-commerce` or `erc1155`.

## Edge cases for launching
1. **As a library** – Import the exported modules in another TypeScript project:
   ```ts
   import { USDC_ADDRESS, USDC_DECIMALS } from './lib/constants';
   import { sendUSDC } from './lib/contracts/coinbase-commerce';
   ```
2. **As a CLI tool** – Compile with `ts-node` or `npm run start`.  
   * The main script can read command‑line arguments (`--to`, `--amount`) and call the appropriate helper functions.
3. **As a bundled package** – Build to JavaScript via `tsc` or `webpack`; then publish on npm as `usdc-commerce-lib`.

## Summary of logic
* `constants.ts` centralises configuration for USDC contract address and decimals.  
* `coinbase-commerce.ts` implements high‑level send/receive operations that rely on the constants.  
* `erc1155.ts` offers lower‑level ERC‑1155 token utilities (balance, transfer, approval).  
* Together they form a cohesive library that can be used to interact with USDC from any TypeScript environment.