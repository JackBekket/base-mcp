# src/tools/nft/index.ts  
**Package / Component Name**    
`BaseMcpNftActionProvider`  
  
---  
  
## Imports  
  
| Source | Items Imported |  
|--------|----------------|  
| `@coinbase/agentkit` | `ActionProvider`, `CreateAction`, `EvmWalletProvider`, type `Network` |  
| `viem` | `isAddress` |  
| `viem/chains` | `base` |  
| `zod` | type `z` |  
| `../../chains.js` | `chainIdToChain` |  
| `../utils/index.js` | `constructBaseScanUrl` |  
| `./schemas.js` | `ListNftsSchema`, `TransferNftSchema` |  
| `./utils.js` | `detectStandardAndTransferNft`, `fetchNftsFromAlchemy`, `formatNftData` |  
  
---  
  
## External Data & Input Sources  
  
- **NFT Listing**    
  - *Input*: `ownerAddress` (string), `limit` (number) – defined by `ListNftsSchema`.    
  - *Output*: Human‑readable string listing NFTs.  
  
- **NFT Transfer**    
  - *Input*: `contractAddress`, `tokenId`, `toAddress`, `amount` – defined by `TransferNftSchema`.    
  - *Output*: Transaction URL and confirmation message.  
  
---  
  
## Code Summary  
  
### Class Definition  
```ts  
export class BaseMcpNftActionProvider extends ActionProvider<EvmWalletProvider> {  
```  
- Extends the generic `ActionProvider` for an EVM wallet.  
- Provides two actions: **list_nfts** and **transfer_nft**.  
  
### Constructor  
```ts  
constructor() { super('baseMcpNft', []); }  
```  
- Calls the parent constructor with a provider name (`'baseMcpNft'`) and no default options.  
  
---  
  
#### `listNfts` Action  
  
| Step | Purpose |  
|------|---------|  
| **Validate address** – uses `isAddress` to ensure `args.ownerAddress` is valid. |  
| **Fetch data** – calls `fetchNftsFromAlchemy({ ownerAddress, limit })`. |  
| **Format data** – transforms raw API response via `formatNftData`. |  
| **Build output string** – maps each NFT into a formatted line and joins with double newlines. |  
| **Return** – returns a message containing the number of NFTs found and the formatted list. |  
| **Error handling** – logs and returns an error message if any step fails. |  
  
---  
  
#### `transferNft` Action  
  
| Step | Purpose |  
|------|---------|  
| **Validate addresses** – checks both `contractAddress` and `toAddress`. |  
| **Execute transfer** – calls `detectStandardAndTransferNft({ wallet, contractAddress, tokenId, toAddress, amount })`. |  
| **Determine chain** – resolves the network chain via `chainIdToChain` or defaults to `base`. |  
| **Construct transaction URL** – uses `constructBaseScanUrl(chain, txHash)` for a readable link. |  
| **Return** – returns a confirmation string with the transaction URL. |  
| **Error handling** – logs and returns an error message if any step fails. |  
  
---  
  
#### Network Support Check  
  
```ts  
supportsNetwork(network: Network): boolean {  
  return network.chainId === String(base.id);  
}  
```  
- Confirms that this provider works on networks whose chain ID matches the `base` chain.  
  
---  
  
## Exported Factory  
  
```ts  
export const baseMcpNftActionProvider = () => new BaseMcpNftActionProvider();  
```  
- Provides a convenient factory function for creating an instance of the provider.  
  
---  
  
# src/tools/nft/schemas.ts  
**Package / Component:**    
`nftSchemas.ts`  
  
---  
  
## Imports  
- `z` from the **Zod** validation library (`import { z } from 'zod';`).    
  *Used to create typed schema objects for validating and serializing data.*  
  
---  
  
## External Data & Input Sources  
| Source | Purpose |  
|--------|---------|  
| `z.object()` | Creates a Zod schema object. |  
| `.string()`, `.number()`, `.optional()` | Define field types and optionality. |  
| `.describe()` | Adds human‑readable descriptions for each field, useful for documentation and debugging. |  
  
---  
  
## Summary of Major Code Parts  
  
### 1️⃣ `ListNftsSchema`  
- **Purpose**: Defines the shape of a request to list NFTs belonging to an owner.  
- **Fields**  
  - `ownerAddress` – *string*: The wallet address whose NFTs should be listed.  
  - `limit` – *optional number*: Maximum count of NFTs to return (defaults to 50 if omitted).  
- **Usage**: Can be passed to API endpoints or used in form validation when a user wants to view their NFT collection.  
  
### 2️⃣ `TransferNftSchema`  
- **Purpose**: Describes the payload needed to transfer an individual NFT.  
- **Fields**  
  - `contractAddress` – *string*: Address of the NFT smart contract.  
  - `tokenId` – *string*: Identifier of the specific token being transferred.  
  - `toAddress` – *string*: Recipient wallet address.  
  - `amount` – *optional string*: Quantity to transfer (used for ERC1155 tokens; defaults to 1 if omitted).  
- **Usage**: Serves as a request body for NFT transfer operations, ensuring all required data is present and correctly typed.  
  
---  
  
These two schemas form the core data contracts for listing and transferring NFTs within the package. They can be imported elsewhere in the project to validate API requests or responses, providing type safety and clear documentation through the `.describe()` annotations.  
  
# src/tools/nft/types.ts  
**Package / Component:** `nft` (NFT data handling)  
  
### Imports  
- `EvmWalletProvider` type from **@coinbase/agentkit**  
  
---  
  
## External Data & Input Sources  
| Source | Description |  
|--------|-------------|  
| `NftData` | Raw NFT information received from a blockchain or API. |  
| `FormattedNft` | Normalized representation of an NFT ready for UI/display. |  
| `FetchNftsParams` | Parameters required to query a list of NFTs (owner address, optional limit). |  
| `TransferNftParams` | Parameters needed to transfer an NFT to another wallet (wallet provider, contract address, token ID, recipient, optional amount). |  
  
---  
  
## Summary of Major Code Parts  
  
### 1. `NftData` Type  
Defines the raw structure for an NFT:  
- Optional contract info (`address`) and token identifiers.  
- Core fields: `tokenId`, `title`, `description`, `tokenType`.  
- Media array with gateway/raw URLs, image URL, and arbitrary metadata.  
  
### 2. `FormattedNft` Type  
A cleaned‑up version of the raw data:  
- Explicit contract address, token ID, title, description, type.  
- Image URL (`imageUrl`) and a generic metadata record for further processing.  
  
### 3. `FetchNftsParams` Type  
Parameters used when querying NFTs from a wallet or contract:  
- Required `ownerAddress`.  
- Optional pagination limit.  
  
### 4. `TransferNftParams` Type  
Parameters required to send an NFT to another address:  
- Wallet provider (`EvmWalletProvider`) for signing.  
- Contract address (typed as a hex string).  
- Token ID, recipient address, and optional transfer amount.  
  
These types collectively enable fetching, formatting, and transferring NFTs within the `nft` package.  
  
# src/tools/nft/utils.ts  
# Package / Component    
**Name:** `nft-service` (utility functions for handling ERC‑721/1155 NFTs)  
  
## Imports  
| Import | Source |  
|--------|--------|  
| `EvmWalletProvider` | `@coinbase/agentkit` – type for wallet client |  
| `encodeFunctionData`, `erc721Abi as viem_erc721Abi` | `viem` – helper to encode contract calls and base ERC‑721 ABI |  
| `erc1155Abi` | `../../lib/contracts/erc1155.js` – ERC‑1155 ABI definition |  
| Types (`FetchNftsParams`, `FormattedNft`, `NftData`, `TransferNftParams`) | `./types.js` – local type definitions |  
  
## External Data / Input Sources  
- **Alchemy API key** – read from `process.env.ALCHEMY_API_KEY`.  
- **Owner address & limit** – passed to `fetchNftsFromAlchemy`.  
- **Contract address, token ID, recipient address** – used in transfer logic.  
- **ERC‑721/1155 interface IDs** (`0x80ac58cd` for ERC‑721, `0xd9b67a26` for ERC‑1155).  
  
---  
  
## Code Overview  
  
### 1. ABI Extension  
```ts  
const erc721Abi = [  
  ...viem_erc721Abi,  
  { inputs: [{ internalType: 'bytes4', name: 'interfaceId', type: 'bytes4' }],  
    name: 'supportsInterface',  
    outputs: [{ internalType: 'bool', name: '', type: 'bool' }],  
    stateMutability: 'view',  
    type: 'function',  
  },  
] as const;  
```  
*Extends the base ERC‑721 ABI with a `supportsInterface` function so we can query contract support for interface IDs.*  
  
### 2. Data Formatting  
```ts  
export function formatNftData({ nftData }: { nftData: Record<string, unknown>; }): Array<FormattedNft> { … }  
```  
*Transforms raw Alchemy API response into an array of `FormattedNft` objects, extracting contract address, token ID, title, description, image URL, etc.*  
  
### 3. Standard Detection  
```ts  
export async function detectNftStandard(wallet: EvmWalletProvider, contractAddress: `0x${string}`): Promise<'ERC721' | 'ERC1155' | 'UNKNOWN'> { … }  
```  
*Calls the contract’s `supportsInterface` twice—once for ERC‑721 and once for ERC‑1155—to determine which standard a given address implements.*  
  
### 4. Fetching from Alchemy  
```ts  
export async function fetchNftsFromAlchemy({ ownerAddress, limit = 50 }: FetchNftsParams): Promise<Record<string, unknown>> { … }  
```  
*Builds the Alchemy API URL, performs an HTTP GET request, and returns the parsed JSON.*  
  
### 5. Transfer Logic  
```ts  
export async function detectStandardAndTransferNft({ wallet, contractAddress, tokenId, toAddress, amount = '1', }: TransferNftParams): Promise<`0x${string}`> { … }  
```  
*Detects the NFT standard, builds a transaction using `encodeFunctionData`, and sends it via the wallet client. Handles both ERC‑721 (`safeTransferFrom`) and ERC‑1155 (`safeTransferFrom` with amount).*  
  
---  
  
All functions are exported for use by other modules in the package. The code is designed to be reusable: you can fetch, format, detect standard, and transfer NFTs with a single call.  
  
