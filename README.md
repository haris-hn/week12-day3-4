# 🔀 TokenA Swap: Automated Market Maker (AMM) DEX

A premium, modern Decentralized Exchange (DEX) and Automated Market Maker (AMM) application built with **Solidity smart contracts** and a **Next.js frontend**. The system operates on a constant product formula ($x \times y = k$) to facilitate seamless token swaps, liquidity provisioning, and testing on the **Ethereum Sepolia Testnet**.

---

## 🌟 Key Features

- **Constant Product AMM**: Powered by a Solidity-based pricing curve ($x \times y = k$) with zero-fee swaps.
- **Liquidity Provisioning**: Users can supply liquidity to the Token A / Token B pool, updating pool reserves in real-time.
- **Faucet Integration**: Integrated faucet to mint test tokens (`tokenA` and `TKNB`) directly to any address on the Sepolia network.
- **Responsive Premium Frontend**: High-fidelity Web3 interface built with Next.js, Wagmi, Viem, and custom Glassmorphic dark-mode styling.
- **Automatic Price Previews**: Instant swap rate previews, price impact calculations, and minimum received estimates.
- **Smart Contract Diagnostics**: Built-in Javascript and TypeScript utility scripts for monitoring reserves, checking balances, and simulating swap failures.

---

## 📂 Project Architecture

The project is structured into two main workspaces:

```
├── dex/                       # Hardhat Smart Contract Workspace
│   ├── contracts/             # Solidity Source Code
│   │   ├── SimpleSwap.sol     # The main AMM Pool contract
│   │   ├── Simple.sol         # tokenA (Token A ERC20 contract)
│   │   └── TokenB.sol         # TokenB (Token B ERC20 contract)
│   ├── ignition/              # Hardhat Ignition Deployment Modules
│   ├── scripts/               # Blockchain helper scripts
│   └── *.js                   # Contract verification & diagnostic scripts
│
└── frontend/                  # Next.js Web Client Workspace
    ├── src/
    │   ├── app/               # Next.js pages & styling
    │   │   ├── globals.css    # Premium CSS Theme System
    │   │   └── page.tsx       # Interactive Swap & Pool UI
    │   └── lib/
    │       └── contracts.ts   # Contract ABIs & deployed Sepolia addresses
```

---

## 🔗 Deployed Contracts (Sepolia Testnet)

| Contract | Address | Etherscan Link |
| :--- | :--- | :--- |
| **tokenA (Token A)** | `0x5f717C0FaB4f759C0e92c4B11FA407AA01Ea4b64` | [Etherscan Sepolia](https://sepolia.etherscan.io/address/0x5f717C0FaB4f759C0e92c4B11FA407AA01Ea4b64) |
| **TokenB (Token B)** | `0xcdfa30192eb4258366Fc8cde98eea1D27a66a02E` | [Etherscan Sepolia](https://sepolia.etherscan.io/address/0xcdfa30192eb4258366Fc8cde98eea1D27a66a02E) |
| **SimpleSwap Pool**  | `0x7b9484DF3dff9cc0164225C1a2e740fE8F441342` | [Etherscan Sepolia](https://sepolia.etherscan.io/address/0x7b9484DF3dff9cc0164225C1a2e740fE8F441342) |

---

## 🛠️ Tech Stack

### Smart Contracts (Backend)
- **Solidity** `^0.8.28`
- **Hardhat** v3 (Beta) with Ignition deployment framework
- **OpenZeppelin Contracts** v5 (ERC20 & ERC20Permit)
- **Viem** (Contract interactions & wallet connections)
- **Node.js Native Test Runner** (`node:test`)

### Frontend Web App
- **Next.js** (App Router)
- **React** & **TypeScript**
- **Wagmi** & **TanStack React Query** (Web3 state management)
- **Custom CSS** (Advanced glassmorphic visual system with smooth hover animations)

---

## 🚀 Setup & Installation Instructions

### 1. Prerequisites
- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- A browser wallet (e.g., [MetaMask](https://metamask.io/)) with Sepolia Testnet ETH.

---

### 2. Smart Contract Setup (`/dex`)

1. **Navigate to the directory**:
   ```bash
   cd dex
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Create a `.env` file in the `dex/` directory:
   ```env
   SEPOLIA_RPC_URL="your-sepolia-rpc-provider-url"
   PRIVATE_KEY="your-wallet-private-key-here"
   ```

4. **Compile Contracts**:
   ```bash
   npx hardhat compile
   ```

5. **Run Tests**:
   ```bash
   npx hardhat test
   ```

6. **Deploy Contracts (using Hardhat Ignition)**:
   ```bash
   npx hardhat ignition deploy ignition/modules/DEX.ts --network sepolia
   ```

7. **Use Utility Scripts**:
   Verify state or balances using predefined scripts:
   - Check DEX token linkages: `node check_dex.js`
   - Check reserves & actual contract balances: `node check_reserves.js`
   - Simulating liquidity addition: `node add_liquidity_test.js`

---

### 3. Frontend Setup (`/frontend`)

1. **Navigate to the directory**:
   ```bash
   cd ../frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   Create a `.env.local` file in the `frontend/` directory (pointing to your Web3 provider if needed):
   ```env
   NEXT_PUBLIC_SEPOLIA_RPC_URL="your-sepolia-rpc-url"
   ```

4. **Launch Local Development Server**:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

5. **Build for Production**:
   ```bash
   npm run build
   ```

---

## 💡 How It Works

### Swap Pricing Formula
Swaps are calculated using the Constant Product Market Maker (CPMM) invariant:
$$x \times y = k$$
When swapping $A$ in for $B$ out, the output amount is computed as:
$$\Delta B = \frac{R_B \times \Delta A}{R_A + \Delta A}$$
Where:
- $R_A, R_B$ are the reserve amounts of Token A and Token B in the pool.
- $\Delta A$ is the input amount of Token A.
- $\Delta B$ is the resulting output amount of Token B.

*Note: This implementation does not charge swap fees, guaranteeing maximum theoretical output based purely on reserves.*

---

## 🎨 User Interface Walkthrough

1. **Wallet Connection**: Connect via the navbar button. The application alerts you and prompts an automatic network switch if your wallet is not on the **Sepolia Test Network**.
2. **Faucet Tab**: Claim free test `tokenA` and `TKNB` tokens to your address to start testing.
3. **Swap Tab**: Choose the swap direction (A $\rightarrow$ B or B $\rightarrow$ A), enter the amount, preview output and price impact, approve the token, and perform the swap transaction.
4. **Pool Tab**: Add custom liquidity proportions to increase pool depth and decrease price impact for future traders.
5. **Real-time Stats**: Track total reserves, current pricing ratios, and contract links directly in the sidebar.

---

## 📄 License

This project is licensed under the MIT License - see the [SimpleSwap.sol](file:///c:/Users/4brothers/Desktop/Netixsol/week12%20day3-4/dex/contracts/SimpleSwap.sol) file for details.
