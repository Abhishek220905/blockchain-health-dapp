# Blockchain HealthCare DApp

Blockchain HealthCare DApp is a Next.js and Solidity-based decentralized healthcare system for managing doctors, patients, appointments, prescriptions, and medicines on the blockchain.

## Project Structure

- `pages/`, `components/`, `hooks/`, `config/`, `utils/` - Frontend application
- `web3/` - Hardhat project for smart contract development and deployment
- `public/` - Static assets and sample JSON data

## Prerequisites

Install these before running the project:

- Node.js 20 or later
- npm
- MetaMask
- VS Code or another editor
- A Sepolia RPC provider if you want to deploy to testnet

## 1) Install Dependencies

Run these commands from the project root:

```powershell
npm install
```

Then install the smart contract dependencies:

```powershell
cd web3
npm install
cd ..
```

## 2) Configure Environment Variables

The frontend reads values from `.env.local` in the project root.

Create or update `.env.local` with your values:

```env
NEXT_PUBLIC_WALLET_CONNECT_PROJECT_ID=your_walletconnect_project_id
NEXT_PUBLIC_CONTRACT_ADDRESS=your_deployed_contract_address
NEXT_PUBLIC_RPC_URL=your_rpc_url
NEXT_PUBLIC_CHAIN_ID=1337
NEXT_PUBLIC_CHAIN_NAME=localhost
NEXT_PUBLIC_CHAIN_SYMBOL=ETH
NEXT_PUBLIC_BLOCK_EXPLORER=
NEXT_PUBLIC_PINATA_JWT=your_pinata_jwt
NEXT_PUBLIC_PINATA_GATEWAY=https://gateway.pinata.cloud
NEXT_PUBLIC_PLATFORM_NAME=HealthChain
NEXT_PUBLIC_ENVIRONMENT=development
NEXT_PUBLIC_APP_VERSION=1.0.0
NEXT_PUBLIC_DEBUG_MODE=true
NEXT_PUBLIC_DEFAULT_GAS_PRICE=30
NEXT_PUBLIC_TX_TIMEOUT=300000
```

The Hardhat project uses `web3/.env`.

Create or update `web3/.env` with:

```env
NETWORK_RPC_URL=your_sepolia_or_localhost_rpc_url
PRIVATE_KEY=your_wallet_private_key
ADDRESS=your_deployer_wallet_address
```

Important:

- Never commit secret keys to GitHub
- Replace `NEXT_PUBLIC_CONTRACT_ADDRESS` after deploying the contract
- If you use localhost, keep the chain ID as `1337`

## 3) Run the Smart Contract Project

Open a terminal in `web3/` and start the local Hardhat chain:

```powershell
cd web3
npm run node
```

Open a second terminal in `web3/` and compile the contract:

```powershell
npm run compile
```

To deploy to localhost:

```powershell
npm run deploy-localhost
```

To deploy to Sepolia:

```powershell
npm run deploy-sepolia
```

After deployment, copy the deployed contract address into `NEXT_PUBLIC_CONTRACT_ADDRESS` in `.env.local`.

## 4) Configure MetaMask

For localhost testing, add a custom network in MetaMask:

- Network Name: `localhost`
- RPC URL: `http://127.0.0.1:8545`
- Chain ID: `1337`
- Currency Symbol: `ETH`
- Block Explorer URL: leave empty

If you switch accounts while testing, clear the wallet connection state if the app keeps showing the wrong role or wallet.

## 5) Run the Frontend

From the project root, start the Next.js app:

```powershell
npm run dev
```

Open the app in your browser at:

```text
http://localhost:3000
```

## 6) Production Build

To create a production build:

```powershell
npm run build
```

If you want to preview the Next.js production server:

```powershell
npm run start
```

## Common Workflow

1. Start Hardhat node with `npm run node` inside `web3/`
2. Compile and deploy the contract
3. Copy the contract address into `.env.local`
4. Run the frontend with `npm run dev`
5. Connect MetaMask and test the doctor, patient, and admin flows

## Notes

- The frontend contract address is read from `config/contract.js`
- The smart contract ABI is already embedded in the frontend config
- Root `package.json` controls the Next.js app, while `web3/package.json` controls the contract project

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
