# MeritBase 🏆

*A decentralized CV Wallet for freelancers and hirers*

## 📌 Problem

Freelancers and gig workers in Nairobi (and globally) must repeatedly prove their skills across multiple platforms like Upwork, Fiverr, and local job apps. Each platform owns their ratings, and reputation is fragmented — making it hard to build trust across borders.

## 💡 Solution

**MeritBase** is a **Web3-powered CV wallet** where freelancers control their verified work history.

* One profile across all platforms
* Clients issue **verified "stamps"** for completed jobs
* Hirers are also **verified**, ensuring real people post jobs
* Portable reputation that can’t be deleted or locked by any platform

## ✨ Features

* 📄 **Digital CV Wallet**: One wallet holds your work history and reviews
* ✅ **Verified Stamps**: Clients confirm successful jobs with ratings and feedback
* 🛡 **Hirer Verification**: Only authentic users can hire and issue stamps
* 🌍 **Borderless Trust**: Reputation lives on the blockchain, not on centralized apps
* 🦄 **Scaffold-ETH 2 Powered**: Fast development with Hardhat, Next.js, wagmi, RainbowKit

## 🛠 Tech Stack

* [Scaffold-ETH 2](https://github.com/scaffold-eth/scaffold-eth-2)
* **Smart Contracts**: Solidity + Hardhat + hardhat-deploy
* **Frontend**: Next.js + wagmi + RainbowKit + TailwindCSS
* **Wallets**: Burner Wallet, MetaMask, WalletConnect
* **Chain**: Local Hardhat (dev), Ethereum testnets (Sepolia, etc.)

## 🚀 Getting Started

### 1. Clone Repo

```bash
git clone https://github.com/Talent-Index/MeritBase.git
cd MeritBase
```

### 2. Install Dependencies

```bash
corepack enable
yarn install
```

### 3. Run Local Hardhat Chain

```bash
yarn chain
```

### 4. Deploy Contracts

```bash
yarn deploy
```

### 5. Start Frontend

```bash
yarn start
```

Visit 👉 [http://localhost:3000](http://localhost:3000)

## 📂 Project Structure

```
meritbase/
 ├── packages/
 │   ├── hardhat/     # Solidity contracts + deploy scripts
 │   └── nextjs/      # Frontend app (Next.js + wagmi)
 ├── README.md
 └── ...
```

## 📜 Smart Contract

**MeritBase.sol**

* `issueStamp(freelancer, jobTitle, feedback, rating)` → Client stamps freelancer’s profile
* `getStamps(freelancer)` → Returns all verified work history

## 🧪 Testing

Run smart contract tests:

```bash
yarn hardhat:test
```

## 🌍 Deploy to Testnet

Add `.env` in `packages/hardhat`:

```
ALCHEMY_API_KEY=your_api_key
DEPLOYER_PRIVATE_KEY=0xYOUR_PRIVATE_KEY
```

Deploy:

```bash
yarn hardhat:deploy --network sepolia
```

## 🔮 Vision

MeritBase empowers freelancers to **own their reputation** and build a **borderless digital CV** that grows with every job — portable, verifiable, and future-proof.

---
