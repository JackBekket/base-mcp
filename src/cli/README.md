# Base MCP CLI – “Base MCP” Package  

**Short Summary**  
The `src/cli` package implements a small command‑line wizard that writes configuration files for two popular MCP (Machine‑to‑Machine‑Protocol) clients: **Claude Desktop** and **Cursor**.  The wizard collects Coinbase API credentials, optional integration keys, generates or accepts a BIP39 mnemonic, persists a root config file in the user’s home directory, and then calls client‑specific helpers (`configureClaude` / `configureCursor`) to write the appropriate JSON files for each chosen tool.

---

## Environment variables, flags & command‑line arguments  

| Variable | Description | Where it is used |
|----------|-------------|------------------|
| `cdpKeyId` | Coinbase API key name | `configureClaude`, `configureCursor` |
| `cdpSecret` | Coinbase private key | `configureClaude`, `configureCursor` |
| `mnemonicPhrase` | Seed phrase for the client (12‑24 words) | `configureClaude`, `configureCursor` |
| `optionalKeys` | Additional key/value pairs supplied by the user | `configureClaude`, `configureCursor` |

The wizard itself is invoked via the exported async function **`init()`** in `src/cli/init.ts`.  It accepts no explicit command‑line flags; all data are collected interactively.  The only “flag” that can be passed to the helper functions is the *client name* (`'claude' | 'cursor'`) which determines where the config will be written.

---

## File structure (project package)

```
src/
└─ cli/
   ├─ claude.ts      ← writes/updates $HOME/Library/Application Support/Claude/claude_desktop_config.json
   ├─ cursor.ts      ← writes/updates $HOME/.cursor/mcp.json
   ├─ init.ts        ← orchestrates the wizard, collects keys & clients, calls helpers
   └─ utils.ts       ← shared types and `writeRootConfig()` helper
```

---

## Relations between code entities  

* **`init()`** builds a *root config* object that contains all environment variables (`cdpKeyId`, `cdpSecret`, `mnemonicPhrase`, plus any optional keys).  It writes this object to `$HOME/.base-mcp` via `writeRootConfig()`.  
* After the root file is written, `init()` iterates over the selected clients and calls either **`configureClaude(...)`** or **`configureCursor(...)`**, passing the same options object.  Each helper then merges its section into the existing config file (or creates a minimal one if none exists).  
* The helpers use the shared type **`ConfigureMcpClientOptions`** defined in `utils.ts`.  This keeps the shape of the data consistent across modules.  
* The wizard uses `@clack/prompts` for interactive prompts, `chalk` for styling, and `viem/accounts` to generate a mnemonic if none is supplied.

---

## Edge cases & launch scenarios  

| Scenario | How it can be launched |
|----------|------------------------|
| **Fresh install** – No existing config files exist.  `configureClaude` / `configureCursor` will create minimal JSON objects and write them. |
| **Existing config present** – The helpers read the current file, merge a new `base` server entry into `mcpServers`, and overwrite it after user confirmation. |
| **Multiple clients selected** – `init()` can configure both Claude *and* Cursor in one run; each helper will be called sequentially. |
| **CLI entry point** – The package is intended to be executed via a TypeScript runner (e.g., `ts-node src/cli/init.ts`) or compiled to JavaScript and invoked with `node dist/cli/init.js`.  In either case the user sees an ASCII banner, then two interactive steps. |

---

## Project package name guess  

Given the file paths (`src/cli/...`) and the focus on “Base MCP” configuration for Claude Desktop and Cursor, a natural package name is **`base-mcp-cli`** (or simply `base-mcp`).  The header above reflects that.

---