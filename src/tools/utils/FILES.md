# src/tools/utils/index.ts  
# Base Scan URL Utility  
  
## Imports  
```ts  
import type { Chain } from 'viem';  
import { base, baseSepolia } from 'viem/chains';  
import { chainIdToChain } from '../../chains.js';  
```  
* `Chain` – Type definition for a blockchain network.  
* `base`, `baseSepolia` – Predefined chain objects for Base and its Sepolia testnet.  
* `chainIdToChain` – Helper that maps a numeric chain ID to a `Chain` object.  
  
## External Data / Input Sources  
| Function | Parameters | Description |  
|----------|------------|-------------|  
| `constructBaseScanUrl` | `chain: Chain`, `transactionHash: \`0x${string}\`` | Builds a URL for a transaction on Base or Base Sepolia. |  
| `checkToolSupportsChain` | `{ chainId, supportedChains }` | Checks if the supplied chain ID is present in an array of supported chains and throws an error otherwise. |  
  
## Functions  
  
### `constructBaseScanUrl`  
*Purpose*: Generates a URL for a transaction on either the Base mainnet or its Sepolia testnet.  
- Accepts a `Chain` object and a transaction hash string.  
- Uses conditional checks against `base.id` and `baseSepolia.id`.  
- Returns a formatted URL string.  
  
### `checkToolSupportsChain`  
*Purpose*: Validates that a given chain ID is supported by the tool.  
- Accepts an object with `chainId` (number or undefined) and an array of supported chains.  
- Checks if any chain in the array matches the provided ID.  
- If found, returns `true`; otherwise throws an error indicating the missing support.  
  
