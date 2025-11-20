# src/cli/claude.ts  
# Package / Component    
**configureClaude** – a helper that writes or updates the Base MCP configuration for Claude Desktop.  
  
## Imports  
```ts  
import fs from 'fs';  
import os from 'os';  
import path from 'path';  
import { confirm, log } from '@clack/prompts';  
import { ConfigureMcpClientOptions } from './utils.js';  
```  
- `fs`, `os` and `path` provide file‑system utilities.    
- `confirm` & `log` are UI helpers for user prompts and console output.    
- `ConfigureMcpClientOptions` defines the shape of the options object that drives the configuration.  
  
## External Data / Input Sources  
| Variable | Description |  
|----------|-------------|  
| `cdpKeyId` | Coinbase API key name used by Base MCP. |  
| `cdpSecret` | Coinbase private key for authentication. |  
| `mnemonicPhrase` | Seed phrase for the client. |  
| `optionalKeys` | Additional environment variables that may be supplied. |  
  
These values are passed into the exported async function `configureClaude`.  
  
## Summary of Major Code Parts  
  
### 1. Configuration File Path Construction  
```ts  
const claudeConfigPath = path.join(  
  os.homedir(),  
  'Library',  
  'Application Support',  
  'Claude',  
  'claude_desktop_config.json',  
);  
```  
- Builds the absolute path to `claude_desktop_config.json` inside the user’s home directory.  
  
### 2. Base MCP Configuration Object  
```ts  
const baseMcpConfig = {  
  command: 'npx',  
  args: ['-y', 'base-mcp@latest'],  
  env: {  
    COINBASE_API_KEY_NAME: cdpKeyId,  
    COINBASE_API_PRIVATE_KEY: cdpSecret,  
    SEED_PHRASE: mnemonicPhrase,  
    ...optionalKeys,  
  },  
};  
```  
- Prepares the command, arguments and environment variables that will be inserted into the config file.  
  
### 3. Existing Config Check & Merge  
```ts  
if (fs.existsSync(claudeConfigPath)) {  
  const existingConfig = JSON.parse(  
    fs.readFileSync(claudeConfigPath, 'utf8'),  
  );  
  ...  
}  
```  
- Reads the current configuration if it already exists.  
  
### 4. User Confirmation for Overwrite  
```ts  
const shouldOverwrite = await confirm({  
  message:  
    'Base MCP is already configured in Claude Desktop. Would you like to overwrite it?',  
});  
```  
- Prompts the user; if they decline, the function exits early with a log message.  
  
### 5. New Config Construction  
```ts  
const newConfig = {  
  ...existingConfig,  
  mcpServers: {  
    ...existingConfig.mcpServers,  
    base: baseMcpConfig,  
  },  
};  
```  
- Merges the new Base MCP section into any existing `mcpServers` block.  
  
### 6. File Write & Success Logging  
```ts  
fs.writeFileSync(claudeConfigPath, JSON.stringify(newConfig, null, 2));  
log.success('✓ Base MCP configured for Claude Desktop.');  
```  
- Serialises the updated config to disk and prints a success message.  
  
If no existing file is found, the function creates a minimal config with only the `base` server entry.  
  
---  
  
# src/cli/cursor.ts  
**Package/Component:** `configureCursor` (module for setting up a base MCP configuration in Cursor)  
  
---  
  
### Imports  
```ts  
import fs from 'fs';  
import os from 'os';  
import path from 'path';  
import { confirm, log } from '@clack/prompts';  
import type { ConfigureMcpClientOptions } from './utils.js';  
```  
* `fs`, `os` and `path` provide file system, operating‑system, and path utilities.    
* `confirm` & `log` are UI helpers for prompting the user and printing status messages.    
* The function signature uses a custom type `ConfigureMcpClientOptions` defined in `utils.js`.  
  
---  
  
### External Data / Input Sources  
| Source | Description |  
|--------|-------------|  
| `cdpKeyId`, `cdpSecret`, `mnemonicPhrase`, `optionalKeys` | Parameters of the exported async function. They form the environment variables for the base MCP configuration. |  
  
The function writes/reads a JSON file located at `$HOME/.cursor/mcp.json`.  
  
---  
  
## Summary of Major Code Parts  
  
### 1. Configuration Path Construction  
```ts  
const cursorConfigPath = path.join(os.homedir(), '.cursor', 'mcp.json');  
```  
* Builds the absolute path to the Cursor configuration file in the user’s home directory.  
  
### 2. Base MCP Config Object  
```ts  
const baseMcpConfig = {  
  command: 'npx',  
  args: ['-y', 'base-mcp@latest'],  
  env: { … }  
};  
```  
* Defines the command, arguments and environment variables that will be stored under `mcpServers.base`.  
  
### 3. Existing Config Check  
```ts  
if (fs.existsSync(cursorConfigPath)) {  
  const existingConfig = JSON.parse(fs.readFileSync(cursorConfigPath, 'utf8'));  
  …  
}  
```  
* Reads the current configuration if it already exists.  
  
### 4. User Confirmation & Merge Logic  
```ts  
const shouldOverwrite = await confirm({ message: … });  
if (!shouldOverwrite) { log.message('Skipping configuration...'); return; }  
const newConfig = { … };  
fs.writeFileSync(cursorConfigPath, JSON.stringify(newConfig, null, 2));  
log.success('✓ Base MCP configured for Cursor.');  
```  
* Prompts the user to confirm overwriting an existing base server entry.    
* Merges the new `base` config into any pre‑existing `mcpServers`.  
  
### 5. File Creation When Absent  
```ts  
} else {  
  const config = { mcpServers: { base: baseMcpConfig } };  
  fs.writeFileSync(cursorConfigPath, JSON.stringify(config, null, 2));  
  log.success('✓ Base MCP configured for Cursor.');  
}  
```  
* Handles the case where no configuration file exists yet by creating a minimal one.  
  
---  
  
**<end_of_output>**  
  
# src/cli/init.ts  
# Base MCP CLI – `init.ts`  
  
## Imports  
| Module | Purpose |  
|--------|---------|  
| `@clack/prompts` | UI helpers (`group`, `isCancel`, `log`, `multiselect`, `password`, `text`) for interactive prompts |  
| `chalk` | Color styling (used to create a blue base color) |  
| `viem/accounts` | English mnemonic generation (`english`, `generateMnemonic`) |  
| `../analytics.js` | Event logging (`Event.CliInit`, `postMetric`) |  
| `./claude.js` | Helper for configuring the Claude client |  
| `./cursor.js` | Helper for configuring the Cursor client |  
| `./utils.js` | Utility functions (`isUuid`, `validateMnemonic`, `writeRootConfig`) |  
  
## External Data / Input Sources  
* **User input** – API keys and optional integration keys are collected via prompts.  
* **Configuration files** – The function writes a root config file with the gathered environment variables and selected clients.  
* **Analytics event** – A metric is posted at the start of the CLI run.  
  
---  
  
## Summary of Major Code Parts  
  
### 1. Package Overview  
The file implements an asynchronous `init` function that drives a two‑step interactive wizard for setting up a new MCP server. It gathers API keys, optional integration credentials, and configures selected clients (Claude or Cursor).  
  
### 2. Constants & Types  
* **`ToolWithKeys`** – Describes a tool name and its required key fields.  
* **`TOOLS_WITH_REQUIRED_KEYS`** – Static list of tools that can be added: OpenRouter, Alchemy (NFTs), Flaunch, Neynar (Farcaster). Each entry contains the key names that will later be prompted for.  
* **`baseBlue`** – A chalk color helper used to print ASCII art.  
  
### 3. Initialization Flow  
1. **ASCII Art & Welcome Message** – Prints a stylized banner and a short description of the CLI.  
2. **Step 1: API Keys**    
   * Logs step heading.    
   * Prompts for Coinbase Developer Platform (CDP) key ID, secret, and an optional mnemonic phrase. Validation ensures required fields are present and that the mnemonic is valid if supplied.  
3. **Optional Tool Selection** – A multiselect lets the user choose any of the tools from `TOOLS_WITH_REQUIRED_KEYS`. For each chosen tool, a dynamic group of prompts is built to collect its specific keys (e.g., OpenRouter API key). The results are stored in `otherKeys`.  
4. **Step 2: Client Configuration** – Another multiselect asks which clients (Claude or Cursor) should be configured.  
5. **Mnemonic Generation** – If the user did not supply a seed phrase, one is generated automatically with `generateMnemonic(english, 256)`.  
6. **Root Config File** – Calls `writeRootConfig` to persist all collected environment variables (`keys` + `otherKeys`) and the selected clients.  
7. **Client‑Specific Setup** – For each chosen client, a dedicated configuration routine is invoked:  
   * `configureClaude(...)`  
   * `configureCursor(...)`  
  
### 4. Key Functions & Helpers  
* **`group()`** – Builds an object of async prompts for CDP keys and optional integration keys.  
* **`multiselect()`** – Provides a list of selectable tools or clients.  
* **`isCancel()`** – Detects if the user cancelled any prompt; exits gracefully if so.  
* **`writeRootConfig()`** – Persists environment variables and client selections to disk.  
  
---  
  
The file is a self‑contained CLI entry point that orchestrates user interaction, data collection, analytics logging, and downstream configuration of external services. It will later be referenced in the overall package summary for the Base MCP CLI toolset.  
  
# src/cli/utils.ts  
**Package / Component Name**    
`base-mcp/config.ts` – a TypeScript module that provides utilities for validating BIP39 mnemonic phrases, handling UUIDs, and persisting configuration data to the user’s home directory.  
  
---  
  
### Imports  
| Module | Purpose |  
|--------|---------|  
| `fs`   | File system access (write file) |  
| `os`   | Operating‑system helpers (home directory path) |  
| `path` | Path manipulation (join paths) |  
  
All imports are Node core modules, so no external dependencies beyond the standard library.  
  
---  
  
### External Data / Input Sources  
* **Mnemonic phrase** – passed to `validateMnemonic(value: string)`; expected to be a BIP39 mnemonic of 12/15/18/21/24 words.  
* **Configuration object** – passed to `writeRootConfig(config: RootConfig)`; will be serialized as JSON and written to `$HOME/.base-mcp`.  
  
---  
  
### Summary of Major Code Parts  
  
#### `isUuid(value: string)`  
Validates that a string matches the UUID v4 pattern.    
- Uses a regular expression to test for 8‑4‑4‑4‑12 hexadecimal groups separated by hyphens.    
- Returns a boolean indicating validity.  
  
#### `validateMnemonic(value: string)`  
Performs basic validation of a BIP39 mnemonic phrase.    
1. Trims whitespace and normalizes internal spaces.    
2. Checks that the input is non‑empty.    
3. Splits into words, verifies length against accepted word counts (12, 15, 18, 21, 24).    
4. Ensures only alphabetic characters and spaces are present.    
5. Returns `true` on success or an error message string.  
  
#### Types  
* **`ConfigureMcpClientOptions`** – describes options for configuring a client: key ID, secret, mnemonic phrase, and optional key/value pairs.    
* **`SupportedClient`** – literal union type `'claude' | 'cursor'`.    
* **`RootConfig`** – shape of the root configuration object: environment variables map and an array of supported clients.  
  
#### `writeRootConfig(config: RootConfig)`  
Persists a `RootConfig` instance to disk.    
- Builds a path `$HOME/.base-mcp` using `path.join(os.homedir(), '.base-mcp')`.    
- Serializes the config object as pretty‑printed JSON (`JSON.stringify(..., null, 2)`) and writes it synchronously with `fs.writeFileSync`.  
  
---  
  
All exported symbols are intended for use by other modules in the same package or by external consumers that need to validate mnemonics, generate UUIDs, and persist configuration data.  
  
