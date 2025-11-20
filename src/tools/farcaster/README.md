# Farcaster Tool Package

## Overview  
The **farcaster** package supplies an `ActionProvider` that resolves a Farcaster username to an Ethereum address by querying the Neynar API. It validates input via Zod, parses the JSON response into a typed structure, and returns a compact result object.

---

### Environment Variables & Configuration
| Variable | Purpose |
|----------|---------|
| `NEYNAR_API_KEY` | API key for Neynar service (used in `index.ts`). |

The provider is named `"farcaster"` and supports the chain whose ID matches `base.id` from **viem/chains**.

---

### Command‑line / CLI Usage  
If this package is used as a command/CLI entry point, it can be invoked through AgentKit’s action system:

```bash
# Example (pseudo)
agentkit run farcaster --username="alice" --walletProvider=...
```

The `farcasterUsername` method receives:
- `walletProvider: EvmWalletProvider`
- `args: z.infer<typeof FarcasterUsernameSchema>` – a single field `username`.

It returns a JSON stringified object containing:
```ts
{
  success: boolean;
  username: string;
  fid: number;
  ethAddress: string;
}
```

---

### File Structure

```
src/
└─ tools/
   └─ farcaster/
      ├─ index.ts
      ├─ schemas.ts
      └─ types.ts
```

- **`index.ts`** – main provider implementation.
- **`schemas.ts`** – Zod schema for input validation (`FarcasterUsernameSchema`).
- **`types.ts`** – TypeScript type describing the Neynar API response (`NeynarUserResponse`).

---

### Code Relationships

| File | Key Export | How It Is Used |
|------|------------|----------------|
| `schemas.ts` | `FarcasterUsernameSchema` | Imported into `index.ts`; used to infer argument types for `farcasterUsername`. |
| `types.ts` | `NeynarUserResponse` | Imported into `index.ts`; used to type‑check the API response. |
| `index.ts` | `class FarcasterActionProvider extends ActionProvider<EvmWalletProvider>` | Provides the action; uses the schema and type above. |

The provider’s `supportsNetwork` method ensures it only runs on the chain whose ID equals `base.id`. The `@CreateAction` decorator registers `farcasterUsername` as an executable action within AgentKit.

---

### Edge Cases & Launch Scenarios

| Scenario | What to check |
|----------|---------------|
| **Chain mismatch** | If `network.chainId !== base.id`, the provider will return `false`; ensure you run on the correct chain. |
| **No users returned** | The code checks for at least one user; if none, it throws an error. |
| **Multiple verified addresses** | It picks the first primary address (`verified_addresses.primary.eth_address`) or falls back to the first in the array. |

---

### Summary of Logic Flow

1. `index.ts` imports the schema and type.
2. The constructor registers the provider name `"farcaster"`.
3. `farcasterUsername`:
   - Reads `NEYNAR_API_KEY` from env.
   - Calls Neynar API with query `q=<username>`.
   - Validates response status; throws on failure.
   - Parses JSON into `NeynarUserResponse`.
   - Extracts the first matching user, verifies Ethereum addresses, and returns a JSON stringified result.

This package can be dropped into any AgentKit‑based project that needs to resolve Farcaster usernames to Ethereum addresses.