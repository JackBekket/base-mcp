# BaseMcpNftActionProvider Package

The **BaseMcpNftActionProvider** is a lightweight EVM‑wallet action provider that lets you list and transfer ERC‑721/1155 NFTs on the *base* chain.  
It exposes two actions (`list_nfts` & `transfer_nft`) that are wired together in `src/tools/nft/index.ts`.  The package relies on helper schemas, types, and utility functions defined in the same directory.

---

## Environment Variables, Flags & CLI Arguments

| Item | Value / Usage |
|------|---------------|
| **Environment Variable** | `ALCHEMY_API_KEY` – API key used by `fetchNftsFromAlchemy`. |
| **Provider Flag** | The provider is registered with the name `'baseMcpNft'` (see constructor). |
| **Command‑line arguments** | *list_nfts* expects: `ownerAddress` (string) & optional `limit` (number).<br>*transfer_nft* expects: `contractAddress`, `tokenId`, `toAddress`, and optional `amount`. |

---

## Project Package Structure

```
src/
└─ tools/
   └─ nft/
      ├─ index.ts
      ├─ schemas.ts
      ├─ types.ts
      └─ utils.ts
```

- **`index.ts`** – Main action provider implementation.  
- **`schemas.ts`** – Zod schemas (`ListNftsSchema`, `TransferNftSchema`) that describe the shape of request payloads for the two actions.  
- **`types.ts`** – Type definitions (`NftData`, `FormattedNft`, `FetchNftsParams`, `TransferNftParams`) used throughout the package.  
- **`utils.ts`** – Low‑level helpers: ABI extension, data formatting, Alchemy API calls, and transfer logic.

---

## How the Code Works

1. **Schemas → Types**  
   * `ListNftsSchema` & `TransferNftSchema` are imported into `index.ts`.  They validate the arguments that the provider receives from the CLI or other modules.

2. **Types → Utils**  
   * `utils.ts` exports functions (`fetchNftsFromAlchemy`, `formatNftData`, `detectStandardAndTransferNft`) that operate on the types defined in `types.ts`.

3. **Provider Actions**  
   - **`listNfts`**  
     1. Validates `ownerAddress`.  
     2. Calls `fetchNftsFromAlchemy` with `{ ownerAddress, limit }`.  
     3. Formats the raw response into an array of `FormattedNft` objects via `formatNftData`.  
     4. Builds a human‑readable string and returns it as the action result.

   - **`transferNft`**  
     1. Validates both contract and recipient addresses.  
     2. Calls `detectStandardAndTransferNft`, which checks whether the target contract implements ERC‑721 or ERC‑1155, builds a transaction with `encodeFunctionData`, and sends it through the wallet provider.  
     3. Constructs a scan URL for the resulting transaction hash using `constructBaseScanUrl`.  
     4. Returns a confirmation string.

4. **Network Support**  
   The method `supportsNetwork` guarantees that this provider only activates on networks whose chain ID equals `base.id`.

5. **Factory Export**  
   `export const baseMcpNftActionProvider = () => new BaseMcpNftActionProvider();` allows other modules to instantiate the provider easily.

---

## Edge Cases & Launch Scenarios

- The provider can be launched as a CLI command via AgentKit’s action system:  
  ```bash
  agentkit run --provider baseMcpNft list_nfts --ownerAddress 0x... --limit 20
  agentkit run --provider baseMcpNft transfer_nft --contractAddress 0x... --tokenId 1234 --toAddress 0x... --amount 1
  ```
- If `limit` is omitted, the default of 50 NFTs is used.  
- The provider automatically falls back to the *base* chain if no network ID is supplied.

---

## Summary

The package bundles a reusable NFT action provider that can list and transfer ERC‑721/1155 tokens on the base chain.  It leverages Zod schemas for input validation, type definitions for data handling, and utility functions for API interaction and transaction construction.  All components are tightly coupled through imports in `index.ts`, making it straightforward to extend or replace individual parts without breaking the overall workflow.