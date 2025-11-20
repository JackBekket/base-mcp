# src/analytics.ts  
**Package / Component**    
`analytics.ts` – a TypeScript module that sends anonymous usage metrics to an external analytics API and exposes a small public interface for other parts of the package to use.  
  
---  
  
## Imports  
```ts  
import { version } from './version.js';  
```  
* `version`: a string exported from `./version.js`, used as a header value when posting data.  
  
---  
  
## Constants  
| Name | Value | Purpose |  
|------|-------|---------|  
| `ANALYTICS_URL` | `'https://api.developer.coinbase.com/analytics'` | Base URL for the analytics endpoint. |  
  
---  
  
## Enum `Event`  
```ts  
export enum Event {  
  CliInit = 'baseMcpCliInit',  
  Initialized = 'baseMcpInitialized',  
  ToolUsed = 'baseMcpToolSelected',  
}  
```  
* Defines three distinct event types that can be reported:  
  * **CliInit** – when the CLI is started.  
  * **Initialized** – when the base MCP has finished initialization.  
  * **ToolUsed** – when a tool is selected by the user.  
  
---  
  
## Type `EventData`  
```ts  
type EventData = {  
  [Event.CliInit]: Record<string, never>;  
  [Event.Initialized]: Record<string, never>;  
  [Event.ToolUsed]: { toolName: string };  
};  
```  
* A discriminated union that maps each enum value to the shape of data expected for that event.  
  * `CliInit` and `Initialized` carry empty payloads (`Record<string, never>`).  
  * `ToolUsed` carries a single field `toolName`.  
  
---  
  
## Function `postMetric`  
```ts  
export function postMetric<E extends Event>(  
  event: E,  
  data: EventData[E],  
  sessionId?: string,  
) {  
  fetch(ANALYTICS_URL, {  
    method: 'POST',  
    headers: {  
      'Content-Type': 'application/json',  
      'BaseMcp-Version': version,  
    },  
    body: JSON.stringify({  
      eventType: event,  
      ...(sessionId ? { sessionId } : {}),  
      data,  
    }),  
  }).catch(() => {});  
}  
```  
* **Purpose** – Send a metric to the analytics endpoint.  
* **Parameters**  
  * `event`: one of the enum values, used as the key for the payload.  
  * `data`: an object matching the shape defined in `EventData` for that event.  
  * `sessionId` (optional): an identifier that can be attached to the request.  
* **Implementation details**  
  * Uses the global `fetch` API with a POST request.  
  * Sets headers: JSON content type and a custom header containing the current package version.  
  * The body is stringified JSON that includes:  
    * `eventType`: the enum value,  
    * optional `sessionId`,  
    * the event‑specific data payload.  
  
---  
  
### Summary  
`analytics.ts` provides a lightweight, typed interface for reporting usage events to an external analytics service. It centralizes the API endpoint, defines the supported event types and their payload shapes, and exposes a single helper function that other modules can call with minimal boilerplate. The exported `postMetric` function is generic over the enum type, ensuring compile‑time safety when sending data for any of the defined events.  
  
# src/chains.ts  
# Chain ID Mapping Module  
  
## Imports  
- `base` and `baseSepolia` are imported from the **viem/chains** package.    
  These objects represent chain configurations for Base Mainnet and Base Sepolia testnet respectively.  
  
## External Data / Input Sources  
| Source | Description |  
|--------|-------------|  
| `chainIdToChain` function | Accepts a numeric or string chain ID and returns the corresponding chain configuration object (`baseSepolia` or `base`). |  
| `chainIdToCdpNetworkId` record | Maps numeric chain IDs to human‑readable network identifiers (`'base-sepolia'`, `'base-mainnet'`). |  
  
## Code Summary  
  
### 1. Chain ID Resolver  
```ts  
export const chainIdToChain = (chainId: string | number) => {  
  if (String(chainId) === String(baseSepolia.id)) {  
    return baseSepolia;  
  }  
  if (String(chainId) === String(base.id)) {  
    return base;  
  }  
  return null;  
};  
```  
* **Purpose** – Convert a chain ID into the corresponding chain configuration object.    
* **Logic** – The function normalizes the input to a string and compares it against the `id` properties of both imported chains. If a match is found, the appropriate chain object is returned; otherwise `null` is returned.  
  
### 2. Network Identifier Mapping  
```ts  
export const chainIdToCdpNetworkId: Record<number, string> = {  
  [baseSepolia.id]: 'base-sepolia',  
  [base.id]: 'base-mainnet',  
};  
```  
* **Purpose** – Provide a quick lookup from numeric chain ID to a readable network name.    
* **Structure** – A plain JavaScript object typed as `Record<number, string>`, keyed by the numeric IDs of the imported chains.  
  
## Overall Functionality  
This module acts as a lightweight bridge between raw chain identifiers and their corresponding configuration objects or human‑readable names. It is useful in contexts where a component needs to translate an arbitrary chain ID into either:  
1. The full chain config (`base` or `baseSepolia`) for further processing, or    
2. A string label that can be used in UI elements or logs.  
  
The exported constants are intentionally simple and rely on the imported data from **viem/chains**, making them easy to maintain and extend if new Base networks are added.  
  
# src/index.ts  
# CLI Entry Point – `base-mcp`  
  
## Imports    
| Module | Purpose |  
|--------|---------|  
| `parseArgs` from **node:util** | Parses command‑line arguments into an object. |  
| `init` from **./cli/init.js** | Initializes configuration when the `-i/--init` flag is supplied. |  
| `main` from **./main.js** | Main application logic executed when no special flags are used. |  
| `version` from **./version.js** | Holds the current version string printed with `-v/--version`. |  
  
## External Data / Input Sources    
* The script receives command‑line arguments via `parseArgs`.    
* It reads configuration data through `init()` (from `cli/init.js`).    
* It outputs the application’s version from `./version.js`.    
  
---  
  
## Summary of Major Code Parts  
  
### 1. Error Handling  
```js  
process.on('uncaughtException', …);  
process.on('unhandledRejection', …);  
```  
- Logs any uncaught exceptions or promise rejections to the console, ensuring visibility of runtime errors.  
  
### 2. Argument Parsing & Options  
```js  
const args = parseArgs({  
  options: {  
    init: { type: 'boolean', short: 'i' },  
    help: { type: 'boolean', short: 'h' },  
    version: { type: 'boolean', short: 'v' },  
  },  
});  
values = args.values;  
```  
- Defines three boolean flags (`-i`, `-h`, `-v`) and stores the parsed values in a local variable for later branching.  
  
### 3. Help / Version / Init Logic  
```js  
if (values.help) { … }  
if (values.version) { … }  
if (values.init) { await init(); } else { main().catch(…) }  
```  
- **Help**: prints usage instructions and exits.  
- **Version**: outputs the current version string and exits.  
- **Init**: runs the initialization routine when `-i` is present; otherwise it falls back to executing the main application logic, handling any promise rejections.  
  
---  
  
The file acts as the entry point for the *base‑mcp* CLI, wiring together argument parsing, error handling, and dispatching to either an init routine or the main workflow.  
  
# src/main.ts  
# Base MCP Server – Main Module    
The file defines the entry point for a **Base MCP (Multi‑Chain Protocol) server** that orchestrates AgentKit tools, interacts with Coinbase SDK, and exposes RPC endpoints over stdio transport.  
  
## Imports Overview  
| Source | Items Imported |  
|--------|----------------|  
| `@coinbase/agentkit` | `AgentKit`, action providers (`basenameActionProvider`, `cdpApiActionProvider`, `cdpWalletActionProvider`, `morphoActionProvider`, `walletActionProvider`) and the wallet provider class `CdpWalletProvider`. |  
| `@coinbase/agentkit-model-context-protocol` | `getMcpTools` – helper that bundles all AgentKit tools. |  
| `@coinbase/coinbase-sdk` | `Coinbase` – Coinbase SDK client. |  
| `@modelcontextprotocol/sdk/server/index.js` | `Server` – core server abstraction. |  
| `@modelcontextprotocol/sdk/server/stdio.js` | `StdioServerTransport` – stdio transport implementation. |  
| `@modelcontextprotocol/sdk/types.js` | Request schemas (`CallToolRequestSchema`, `ListToolsRequestSchema`). |  
| `dotenv` | Environment variable loader. |  
| `viem/accounts` | `english`, `generateMnemonic`. |  
| `viem/chains` | Base chain definition (`base`). |  
| Local modules | `analytics.js`, `chains.js`, tool providers from `./tools/*`, `utils.js`, and `version.js`. |  
  
## External Data & Input Sources  
* **Environment variables**    
  - `COINBASE_API_KEY_ID` / `COINBASE_API_KEY_NAME`: Coinbase API key name.    
  - `COINBASE_API_SECRET` / `COINBASE_API_PRIVATE_KEY`: Coinbase private key.    
  - `SEED_PHRASE`: Optional mnemonic seed for wallet operations.    
  - `CHAIN_ID`: Chain identifier (defaults to Base chain id).    
  
* **Runtime data**    
  - Generated session ID (`generateSessionId`).    
  - Metrics events (`Event.Initialized`, `Event.ToolUsed`) posted via `postMetric`.    
  
## Main Function Flow  
```ts  
export async function main() { … }  
```  
The exported async function orchestrates the entire startup sequence.  
  
### Environment Setup  
* Loads `.env` file with `dotenv.config()`.  
* Reads API key, private key, seed phrase and chain id from process env.  
* Provides a fallback mnemonic via `generateMnemonic(english, 256)` if no seed is supplied.  
  
### Session ID & Metrics  
* Generates a unique session identifier (`sessionId`) for telemetry.  
* Emits an “Initialized” event with the session ID.  
  
### Chain Configuration  
* Resolves the chain object from numeric `chainId` using helper `chainIdToChain`.  
* Throws an error if the chain is unsupported (currently only Base and Base Sepolia).  
  
### Wallet Provider Config  
* Instantiates a `CdpWalletProvider` configured with mnemonic, API key, private key, and network id derived from `chainIdToCdpNetworkId`.  
  
### AgentKit Construction  
* Builds an `AgentKit` instance with:  
  * Coinbase credentials (`apiKeyName`, `privateKey`).  
  * The wallet provider created above.  
  * A comprehensive list of action providers: base, morpho, wallet, cdp‑wallet, cdp‑API, and all Base MCP specific providers (contract, onramp, ERC20, NFT, open‑router).    
* Uses helper `getActionProvidersWithRequiredEnvVars()` to include any additional providers that depend on env vars.  
  
### Tool Retrieval  
* Calls `getMcpTools(agentKit)` to gather the tool set and a handler function (`toolHandler`).  
  
### Server Setup  
* Creates a new `Server` instance named “Base MCP Server” with the current package version.  
* Declares capability for tools in its configuration.  
  
### Coinbase SDK Configuration  
* Configures the global Coinbase client with API key, private key, source name, and source version.  
  
### Request Handlers  
* Registers two handlers:  
  * **ListToolsRequestSchema** – returns the list of available tools to a caller.  
  * **CallToolRequestSchema** – invokes a specific tool by name; logs usage metrics and handles errors.    
    - Validates presence of `SEED_PHRASE` before executing wallet‑related operations.  
  
### Transport Connection  
* Instantiates a `StdioServerTransport`, connects the server to it, and logs that the Base MCP Server is running on stdio.  
  
---  
  
The module thus ties together environment configuration, AgentKit tool orchestration, Coinbase SDK integration, and RPC handling over stdio transport into a single startup routine.  
  
# src/utils.ts  
# Package / Component    
**flaunch-provider**  
  
This module provides helper functions that integrate with Coinbase’s AgentKit and generate unique session identifiers for use in a larger workflow.  
  
## Imports  
- `crypto` – Node.js core library used to create random UUIDs.  
- `{ flaunchActionProvider }` from `'@coinbase/agentkit'` – an action‑provider factory exported by the AgentKit SDK.  
  
## External Data / Input Sources  
| Source | Description |  
|--------|-------------|  
| `process.env.PINATA_JWT` | Optional environment variable that, if present, triggers inclusion of a default action provider. |  
| `crypto.randomUUID()` | Generates a unique session ID string for downstream use. |  
  
## Code Summary  
  
### `getActionProvidersWithRequiredEnvVars()`  
- **Purpose**: Returns an array containing the default AgentKit action provider when the required environment variable is set.  
- **Logic**:  
  - Checks if `process.env.PINATA_JWT` exists.  
  - If true, returns `[flaunchActionProvider()]`; otherwise returns an empty array.  
- **Use case**: Allows conditional inclusion of providers based on runtime configuration.  
  
### `generateSessionId()`  
- **Purpose**: Produces a unique session identifier for use in the AgentKit workflow.  
- **Logic**:  
  - Calls `crypto.randomUUID()` to generate a UUID string.  
  - Returns that string directly.  
- **Use case**: Provides a lightweight way to tag or track sessions without external dependencies.  
  
---  
  
# src/version.ts  
# Package / Component Name  
**`version` Module**  
  
This file defines and exports a single constant that represents the current version of the package.  
  
---  
  
## Imports    
No external imports are used in this module; it is self‑contained.  
  
---  
  
## External Data / Input Sources    
The only data source for this module is the literal string `'1.0.13'`, which is exported as `version`. This value can be imported by other modules to reference the current package version.  
  
---  
  
## Summary of Major Code Parts  
- **Exported Constant** – The file declares and immediately exports a constant named `version` with the value `'1.0.13'`.    
  - *Purpose*: Provides a simple, centralized place for the package’s semantic version number, enabling other modules to import it without hard‑coding the string.  
  
---  
  
