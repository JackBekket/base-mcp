# src/lib/constants.ts  
## Package / Component    
**usdc-config.ts**  
  
### Imports  
No external imports are used in this file; it only declares two constants that will be consumed by other modules within the same package.  
  
### External Data / Input Sources  
- **USDC_ADDRESS** – The Ethereum address of the USDC token contract (`0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`).    
- **USDC_DECIMALS** – The number of decimal places for USDC (6), which is required when converting balances or calculating amounts.  
  
### Summary of Major Code Parts  
#### 1. Constant Declaration: `USDC_ADDRESS`  
Defines the contract address for the USDC token, enabling other modules to reference this value without hard‑coding it in multiple places.  
  
#### 2. Constant Declaration: `USDC_DECIMALS`  
Specifies the decimal precision used by USDC, which is essential for accurate arithmetic when interacting with the token (e.g., converting wei to human‑readable amounts).  
  
These two constants together provide a lightweight configuration module that can be imported wherever USDC contract details are needed.  
  
