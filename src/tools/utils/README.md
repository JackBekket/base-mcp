# Base Scan URL Utility

## Short Summary
`src/tools/utils/index.ts` implements two helper functions for building URLs to view transactions on the Base blockchain (mainnet or Sepolia testnet).  
- **`constructBaseScanUrl(chain, transactionHash)`** creates a full scan‑URL string based on the supplied `Chain` object and a transaction hash.  
- **`checkToolSupportsChain({ chainId, supportedChains })`** validates that the provided chain ID is present in an array of supported chains before URL construction.

The module imports the type `Chain`, two predefined Base chain objects (`base`, `baseSepolia`) from *viem/chains*, and a helper `chainIdToChain` from a sibling file. No external configuration files or command‑line flags are required; the functions can be called directly by other parts of the project.

---

## Environment Variables, Flags & Cmd‑Line Arguments
| Category | Details |
|----------|---------|
| **Environment variables** | None defined in this module. |
| **Flags / CLI options** | None – the file is intended to be imported as a utility. |
| **Command‑line arguments** | None – the functions are pure and expect only their parameters. |

---

## Project Package Structure
```
src/
└─ tools/
   └─ utils/
      └─ index.ts
```

*Only one source file is present; it can be imported as `import { constructBaseScanUrl, checkToolSupportsChain } from './tools/utils';`.*

---

## Edge Cases & Launch Scenarios
- **Supported chain detection**  
  - If the supplied `chain.id` equals `base.id`, the URL will use Base mainnet.  
  - If it matches `baseSepolia.id`, the URL will target Sepolia testnet.  
  - If neither match, the function throws an error (handled by `checkToolSupportsChain`).  

- **CLI/command‑line launch**  
  The module itself is not a CLI entry point; however, if this package were to be used as a command‑line tool, it could be invoked via a wrapper script that imports and calls `constructBaseScanUrl` with arguments supplied from process.argv or environment variables.

---

## Relations Between Code Entities
- **Imports**  
  - `Chain` type is used for the first argument of both functions.  
  - `base` & `baseSepolia` provide the chain IDs to compare against.  
  - `chainIdToChain` (from `../../chains.js`) supplies a mapping from numeric chain ID to a full `Chain` object; this helper is expected to be used elsewhere in the project.

- **Functions**  
  - `constructBaseScanUrl` relies on the result of `checkToolSupportsChain` implicitly: it expects that the supplied `chain` has already been validated.  
  - `checkToolSupportsChain` receives an array of supported chains; this array is likely populated elsewhere (e.g., in a config file or another utility).

---

## Edge Cases & Dead Code
No dead code was detected; all imports are used, and both functions are exported implicitly by being defined at the top level of the module.