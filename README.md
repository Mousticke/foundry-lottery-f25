# Foundry Lottery (Raffle)

A professional-grade smart contract lottery system built with **Foundry** and powered by **Chainlink VRFv2.5** for verifiable randomness on the Ethereum blockchain.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Deployment](#deployment)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Smart Contract Architecture](#smart-contract-architecture)
- [Security Considerations](#security-considerations)
- [Gas Optimization](#gas-optimization)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

Foundry Lottery is a decentralized raffle protocol built on Solidity 0.8.19. It leverages **Chainlink VRFv2.5** for cryptographically secure random number generation and **Chainlink Automation** for autonomous winner selection. Players can enter the raffle by paying an entrance fee, and a winner is selected at regular intervals.

### Key Characteristics

- **Transparent & Fair**: Uses Chainlink's verifiable randomness
- **Automated**: Chainlink Automation handles winner selection without manual intervention
- **Gas Efficient**: Optimized for minimal gas consumption
- **Testable**: Comprehensive unit and integration tests
- **Production Ready**: Deployed on Sepolia testnet

## ✨ Features

- **Secure Entry System**: Players enter by paying the entrance fee
- **Chainlink VRFv2.5 Integration**: Cryptographically verifiable randomness
- **Automated Upkeep**: Chainlink Automation triggers winner selection
- **Event Logging**: Full event emission for off-chain tracking
- **Immutable Configuration**: Critical parameters set at deployment
- **Winner Selection**: Automatic random winner selection at configurable intervals
- **Fund Transfer**: Secure ETH transfer to winners

## 🔧 Prerequisites

Before you begin, ensure you have the following installed:

- **Foundry**: [Installation Guide](https://book.getfoundry.sh/getting-started/installation)
- **Git**: Version control
- **Solc**: Solidity compiler (managed by Foundry)

### System Requirements

- Unix-like operating system (Linux, macOS) or WSL2 on Windows
- Minimum 2GB RAM
- Node.js 16+ (optional, for tooling)

## 📦 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd foundry-lottery-f25
```

### 2. Install Dependencies

Run the installation command to fetch all required dependencies:

```bash
make install
```

This installs:

- **Chainlink Brownie Contracts (v1.1.1)**: VRF and Automation interfaces
- **Foundry DevOps (v0.2.2)**: Deployment utilities
- **Forge Std (v1.8.2)**: Standard library
- **Solmate (v6)**: Optimized Solidity libraries

Alternatively, install manually:

```bash
forge install cyfrin/foundry-devops@0.2.2
forge install smartcontractkit/chainlink-brownie-contracts@1.1.1
forge install foundry-rs/forge-std@v1.8.2
forge install transmissions11/solmate@v6
```

### 3. Build the Project

```bash
make build
```

Or:

```bash
forge build
```

## ⚙️ Configuration

Environment Variables
Create a `.env` file in the project root:

```bash
# RPC URLs
SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/your-key
MAINNET_RPC_URL=https://eth-mainnet.g.alchemy.com/v2/your-key

# Private Key (NEVER commit this)
PRIVATE_KEY=your_private_key_here

# Etherscan API Key (for verification)
ETHERSCAN_API_KEY=your_etherscan_key_here
```

> ⚠️ Security Warning: Never commit your `.env` file to version control. Add it to .gitignore.

### Wallet Setup

Import your wallet into Foundry:

```bash
make wallet-default
```

This will prompt you to enter your private key securely.

## 📖 Usage

### Building

```bash
make build
```

Compiles all Solidity contracts.

### Running Tests

Execute the full test suite:

```bash
make test
```

Or run specific tests:

```bash
forge test --match-path test/unit/RaffleTest.t.sol
```

With verbose output:

```bash
forge test -vvv
```

### Code Quality

Format your code:

```bash
forge fmt
```

### Gas Analysis

Generate a gas snapshot:

```bash
forge snapshot
```

### Local Development

Start a local Ethereum node:

```bash
anvil
```

This provides a local testnet at `http://127.0.0.1:8545`.

## 🚀 Deployment

Deploy to Sepolia Testnet

```bash
make deploy-sepolia
```

This command:

- Compiles contracts
- Creates/funds a Chainlink VRF subscription (if needed)
- Deploys the Raffle contract
- Adds the contract as a VRF consumer
- Verifies the contract on Etherscan

Manual Deployment

```bash
forge script script/DeployRaffle.s.sol:DeployRaffle \
  --rpc-url $SEPOLIA_RPC_URL \
  --account default \
  --broadcast \
  --verify \
  --etherscan-api-key $ETHERSCAN_API_KEY \
  -vvvv
```

Deployment Parameters
The deployment script uses HelperConfig to manage network-specific parameters:

- **Entrance Fee**: Amount required to enter (default: 0.01 ETH on Sepolia)
- **Interval**: Time between draws (default: 30 seconds)
- **VRF Gas Lane**: Chainlink VRF gas price key hash
- **Callback Gas Limit**: Gas allowed for VRF callback (default: 500,000)

## 🧪 Testing

Test Structure

```
test/
├── unit/
│   └── RaffleTest.t.sol        # Core contract tests
└── integration/
    └── Interactions.t.sol      # End-to-end tests
```

### Unit Tests

Comprehensive tests covering:

- Entry validation
- Fee requirements
- State transitions
- Winner selection logic
- Upkeep conditions
- Event emissions
- Error handling

### Running Tests

```bash
# All tests
forge test

# Specific test file
forge test --match-path test/unit/RaffleTest.t.sol

# Specific test function
forge test --match testEnterRaffle

# With gas report
forge test --gas-report

# With coverage
forge coverage
```

### Mock Usage

The project includes `VRFCoordinatorV2_5Mock` for simulating Chainlink VRF responses in testing.

## 📂 Project Structure

```bash
foundry-lottery-f25/
├── src/
│   └── Raffle.sol              # Main raffle contract
├── script/
│   ├── DeployRaffle.s.sol      # Deployment script
│   ├── HelperConfig.s.sol      # Network configuration
│   └── Interactions.s.sol      # VRF subscription management
├── test/
│   ├── unit/
│   │   └── RaffleTest.t.sol    # Unit tests
│   ├── integration/
│   │   └── Interactions.t.sol  # Integration tests
│   └── mocks/
│       └── LinkToken.sol       # Mock LINK token
├── lib/                        # External dependencies
├── foundry.toml                # Foundry configuration
├── Makefile                    # Development tasks
└── README.md                   # This file
```

## 🏗️ Smart Contract Architecture

### Raffle Contract

Location: `Raffle.sol`

### State Variables

`i_entranceFee`: Immutable entrance fee
`i_interval`: Immutable draw interval
`s_players`: Array of current players
`s_recentWinner`: Address of the last winner
`s_raffleState`: Current raffle state (OPEN/CALCULATING)
`s_lastTimeStamp`: Last draw timestamp

### Key Functions

```solidity
enterRaffle(): Allows players to enter the raffle
checkUpkeep(): Checks if draw conditions are met
performUpkeep(): Requests random winner selection
fulfillRandomWords(): Receives VRF result and selects winner
```

### Events

```solidity
RaffleEntered(address indexed player): Emitted when a player enters
WinnerPicked(address indexed winner): Emitted when winner is selected
RequestedRaffleWinner(uint256 indexed requestId): Emitted when VRF is requested
```

### Configuration Management

Location: `HelperConfig.s.sol`
Handles network-specific parameters for:

### Local testing (Anvil)

Sepolia testnet
Mainnet (future)

## 🔒 Security Considerations

### Implemented Security Measures

- **VRFv2.5 Integration**: Cryptographically secure randomness
- **State Management**: Proper state transitions (OPEN → CALCULATING)
- **Re-entrancy Protection**: Safe fund transfers
- **Access Control**: Restricted function calls
- **Immutable Configuration**: Prevents parameter manipulation
- **Event Logging**: Full audit trail

### Best Practices

- Uses SafeTransferLib patterns
- Validates entrance fees
- Proper error handling
- Comprehensive testing

### Known Limitations

- Dependent on Chainlink VRF and Automation services
- Subject to blockchain congestion (gas prices, latency)

## ⛽ Approximate Gas Costs

- Optimizations Applied
- Immutable variables for constants
- Efficient state variable packing
- Optimized loop iterations
- Minimal storage writes

| Action              | Gas Estimate      |
| ------------------- | ----------------- |
| enterRaffle()       | 50,000 – 100,000  |
| checkUpkeep (view)  | ~30,000           |
| performUpkeep (VRF) | 200,000 – 500,000 |

## 📚 Additional Resources

- Foundry Documentation
- Chainlink VRFv2.5 Docs
- Chainlink Automation Docs
- Solidity Best Practices

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

### Fork the repository

- Create a feature branch (`git checkout -b feature/amazing-feature`)
- Make your changes
- Add tests for new functionality
- Run tests and format code (make test && forge fmt)
- Commit with clear messages
- Push to your fork
- Submit a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

**Built with:** Foundry • Solidity 0.8.19 • Chainlink VRFv2.5  
**Author:** Mousticke (Akim B.)
**Last Updated:** January 2026  
**License:** MIT

> ⚠️ **Important:** Add `.env` to `.gitignore`!
