# Decentralized On-Chain Governance Platform

A full-stack governance DApp built with Hardhat (Solidity) and Next.js, featuring both Standard (1T1V) and Quadratic Voting mechanisms.

## Project Structure
- `/contracts`: Contains smart contracts such as (`GovernanceToken.sol`, `MyGovernor.sol`).
- `/frontend`: Next.js frontend application styled with Tailwind CSS.
- `/scripts`: Scripts used for deploying contracts.
- `/test`: Unit testing files.

## Prerequisites
- Docker & Docker Compose
- *OR* Node.js v18+ (if running locally)

## Features
- **ERC-20 Token with Voting Support**: Token includes built-in delegation and snapshot functionality.
- **Two Voting Methods**:
  - **Standard Voting**: One token equals one vote.
  - **Quadratic Voting**: Voting cost follows the formula (Votes)².
- **Frontend Dashboard**:
  - Wallet connection functionality.
  - Proposal creation with selectable voting method.
  - Real-time proposal status and voting interface.

## Quick Start (Docker)
The easiest way to run the project is using Docker, as it handles all dependencies.

```bash
docker-compose up --build
```
- **Frontend**: http://localhost:3000
- **Hardhat Node**: http://localhost:8545

## Local Development (Manual)
If you prefer running locally or encounter Docker issues:

### 1. Backend
```bash
# Install dependencies
npm install

# Run local node
npx hardhat node

# Deploy contracts (in a separate terminal)
npx hardhat run scripts/deploy.js --network localhost
```

### 2. Frontend
Update `frontend/config.ts` with the deployed contract addresses.

```bash
cd frontend
npm install
npm run dev
```

## Troubleshooting
- **npm install errors**: Ensure you have C++ build tools installed (for Hardhat dependencies).
- **Docker connection**: Ensure Docker Desktop is running.