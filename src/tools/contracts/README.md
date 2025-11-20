# BaseMcpContractActionProvider Package Summary

The **BaseMcpContractActionProvider** is a lightweight ActionProvider that lets you call any function on a contract deployed to the Base or Base‑Sepolia networks.  
It parses an ABI, validates the target address, looks up the requested function, and either reads data from the contract or sends a transaction, returning a URL for the resulting transaction.

## Project structure
```
src/
└─ tools/
   └─ contracts/
      ├─ index.ts          # provider implementation
      └─ schemas.ts         # Zod schema for call payloads
```

## Key code entities

| File | Entity | Purpose |
|------|--------|---------|
| `index.ts` | `BaseMcpContractActionProvider` | ActionProvider subclass that exposes the action name `baseMcpContract`. |
| `index.ts` | `callContract` (decorated with `@CreateAction`) | Main method that performs the contract call. |
| `index.ts` | `supportsNetwork(network: Network)` | Declares support for Base and Base‑Sepolia chains. |
| `index.ts` | `baseMcpContractActionProvider` factory | Convenience function to instantiate the provider. |
| `schemas.ts` | `CallContractSchema` | Zod schema that validates the payload used by `callContract`. |

## Environment variables, flags & CLI arguments

The action expects the following runtime values (typically supplied via AgentKit or a custom CLI):

- **ABI** – passed as `args.abi`; parsed into a Viem `Abi`.
- **contractAddress** – string containing the contract’s address (`isAddress` validation).
- **functionName** – name of the function to invoke.
- **functionArgs** – array of strings for the function arguments.
- **value** – optional Ether value to send with the transaction (defaults to 0 if omitted).

The provider automatically resolves the correct chain object using `chainIdToChain` and constructs a BaseScan URL via `constructBaseScanUrl`.

## How it works

1. **Constructor**  
   ```ts
   constructor() {
     super('baseMcpContract', []);
   }
   ```
   Registers the action name with no dependencies.

2. **callContract**  
   * Parses ABI → Viem `Abi`.  
   * Validates address (`isAddress`).  
   * Looks up function definition by name.  
   * Resolves chain via wallet provider’s network ID.  
   * If the function is a view/pure, performs a read; otherwise sends a transaction with encoded calldata and value.  
   * Returns a JSON string containing the transaction hash and a BaseScan URL.

3. **supportsNetwork**  
   ```ts
   supportsNetwork(network: Network): boolean {
     return network.id === base.id || network.id === baseSepolia.id;
   }
   ```
   Ensures the provider works on both Base and Base‑Sepolia networks.

4. **Factory export** – `baseMcpContractActionProvider` creates a new instance for use in AgentKit or other tooling.

## Edge cases & launch scenarios

| Scenario | How to invoke |
|----------|----------------|
| **Read-only call** | Provide a function that is marked as `view`/`pure`; the provider will automatically perform a read and return the result. |
| **Send transaction** | Supply a non‑zero `value` argument; the provider will send a transaction instead of reading. |
| **Base network** | Use the action on a wallet connected to Base (`base.id`). |
| **Base Sepolia network** | Use the action on a wallet connected to Base‑Sepolia (`baseSepolia.id`). |

To run this as a CLI/AgentKit command, add it to your `agentkit.json` (or equivalent) under actions:

```json
{
  "actions": [
    {
      "name": "baseMcpContract",
      "provider": "./src/tools/contracts/index.ts"
    }
  ]
}
```

Then execute with:

```bash
npx agentkit run baseMcpContract --abi="..." --contractAddress="0x..." --functionName="transfer" --functionArgs="[...]"
```

The provider will return a JSON string that includes the transaction hash and a link to BaseScan.

---