# src/tools/types.ts  
# OpenRouterTypes  
  
## Imports    
- `Tool` from **@modelcontextprotocol/sdk/types.js**    
- `PublicActions`, `WalletClient` from **viem**  
  
---  
  
## External Data / Input Sources    
The file declares types that model the shape of a transfer‑intent response, a handler function that operates on a wallet client, and a composite type that couples a tool definition with its handler. These types are used by other modules in the OpenRouter package to build and execute transfer intents.  
  
---  
  
## Code Overview    
  
### `OpenRouterTransferIntentResponse`    
A nested data structure representing the full response of a transfer intent request. It contains:  
- **id**, **created_at**, **expires_at** timestamps  
- **web3_data.transfer_intent.metadata**: chain ID, contract address, sender  
- **call_data**: all parameters needed to execute the intent (amounts, deadlines, signatures, etc.)  
  
### `ToolHandler`    
A function type that receives a wallet client (`WalletClient & PublicActions`) and arbitrary arguments, returning a promise of a string. It is intended as an async handler for executing transfer intents.  
  
### `ToolWithHandler`    
An object type that bundles a tool definition (`Tool`) with its corresponding handler (`ToolHandler`). This allows passing both the configuration and execution logic together through the OpenRouter workflow.  
  
