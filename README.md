
# NFT Collection with On-Chain SVG

A complete NFT collection implementation using ERC-721 standard with on-chain SVG generation and IPFS metadata integration.

<br/>
<p align="center">
<img src="./img/pug.png" width="225" alt="NFT Pug">
<img src="./img/happy.svg" width="225" alt="NFT Happy">
<img src="./img/sad.svg" width="225" alt="NFT Frown">
</p>
<br/>

## 🎨 Overview

This project demonstrates advanced NFT development techniques including:
- Dynamic on-chain SVG generation
- IPFS metadata storage
- Efficient encoding patterns
- Gas-optimized minting mechanisms

Built as part of Cyfrin Updraft's Advanced Foundry course.

## 🛠️ Tech Stack

- **Smart Contracts:** Solidity ^0.8.19
- **Development Framework:** Foundry
- **Token Standard:** ERC-721 (OpenZeppelin)
- **Storage:** On-chain SVG + IPFS
- **Testing:** Foundry (Forge)
- **Deployment:** Ethereum Sepolia Testnet

## 📋 Features

### Core Functionality
- ✅ ERC-721 compliant NFT collection
- ✅ On-chain SVG rendering (fully decentralized)
- ✅ IPFS metadata integration
- ✅ Dynamic tokenURI generation
- ✅ Base64 encoding for SVG data
- ✅ Minting with access control
- ✅ Enumerable token tracking

### Technical Highlights
- **Gas Optimized:** Efficient storage patterns
- **Security:** OpenZeppelin libraries + custom security checks
- **Encoding:** Proper use of `abi.encode` vs `abi.encodePacked`
- **Metadata:** JSON metadata with image URIs
- **Flexibility:** Support for both on-chain and off-chain assets

## 🏗️ Architecture

```
contracts/
├── BasicNft.sol              # Simple ERC-721 with IPFS
├── MoodNft.sol               # Dynamic NFT with on-chain SVG
└── libraries/
    └── Base64.sol            # Base64 encoding utility
```

### Contract Design

**BasicNft.sol:**
- Standard ERC-721 implementation
- Metadata stored on IPFS
- Simple minting mechanism

**MoodNft.sol:**
- Advanced ERC-721 with dynamic properties
- On-chain SVG generation
- Mood-based image changes
- Demonstrates state-dependent metadata

## 🚀 Getting Started

### Prerequisites

```bash
# Install Foundry
curl -L https://foundry.paradigm.xyz | bash
foundryup

# Clone the repository
git clone https://github.com/Apenko/nft-collection
cd nft-collection
```

### Installation

```bash
# Install dependencies
forge install

# Build contracts
forge build

# Run tests
forge test

# Run tests with gas report
forge test --gas-report
```

## 🧪 Testing

Comprehensive test suite covering:

```bash
# Run all tests
forge test

# Run with verbosity
forge test -vvv

# Test specific contract
forge test --match-contract BasicNftTest

# Coverage report
forge coverage
```

### Test Coverage
- ✅ Minting functionality
- ✅ TokenURI generation
- ✅ Ownership transfers
- ✅ Access control
- ✅ Edge cases

## 📦 Deployment

### Deploy to Testnet

```bash
# Set up environment variables
cp .env.example .env
# Add your PRIVATE_KEY and SEPOLIA_RPC_URL

# Deploy BasicNft
forge script script/DeployBasicNft.s.sol --rpc-url sepolia --broadcast --verify

# Deploy MoodNft
forge script script/DeployMoodNft.s.sol --rpc-url sepolia --broadcast --verify
```

### Deployed Contracts

**Sepolia Testnet:**
- BasicNft: `[YOUR_CONTRACT_ADDRESS]`
- MoodNft: `[YOUR_CONTRACT_ADDRESS]`

[View on Etherscan](https://sepolia.etherscan.io/address/YOUR_ADDRESS)

## 💡 Key Learnings

### On-Chain vs Off-Chain Storage

**On-Chain (SVG):**
- ✅ Fully decentralized
- ✅ Truly permanent
- ✅ No external dependencies
- ❌ Higher gas costs
- ❌ Limited to simple graphics

**Off-Chain (IPFS):**
- ✅ Lower gas costs
- ✅ Complex images supported
- ✅ Industry standard
- ❌ Depends on IPFS pinning
- ❌ Not fully immutable

### Encoding Patterns

```solidity
// abi.encode - Padded, decodable
bytes memory encoded = abi.encode("Hello", "World");

// abi.encodePacked - Compressed, NOT always decodable
bytes memory packed = abi.encodePacked("Hello", "World");

// Use encodePacked for string concatenation
string memory uri = string(abi.encodePacked("ipfs://", hash));
```

## 🎯 Use Cases

This NFT implementation can be adapted for:
- Digital art collections
- Achievement badges
- Gaming assets
- Membership tokens
- Dynamic NFTs (changing based on conditions)
- Proof of attendance (POAPs)

## 🔐 Security Considerations

- ✅ OpenZeppelin's audited ERC-721 implementation
- ✅ Access control for minting
- ✅ Reentrancy protection where needed
- ✅ Input validation
- ⚠️ On-chain SVG: validated for XSS vulnerabilities

## 📚 Resources

- [ERC-721 Standard](https://eips.ethereum.org/EIPS/eip-721)
- [OpenZeppelin Contracts](https://docs.openzeppelin.com/contracts/)
- [Foundry Book](https://book.getfoundry.sh/)
- [IPFS Documentation](https://docs.ipfs.tech/)
- [Cyfrin Updraft](https://updraft.cyfrin.io/)

## 👤 Author

**Ezenwanne Ikechukwu Solomon (Apenko)**

- GitHub: [@Apenko](https://github.com/Apenko)
- Twitter: [@apenko2](https://twitter.com/@apenko2)
- LinkedIn: [Ezenwanne Ikechukwu Solomon](https://linkedin.com/in/ezenwanne-ikechukwu-solomon-880a80345)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Patrick Collins](https://twitter.com/PatrickAlphaC) for Cyfrin Updraft course
- [OpenZeppelin](https://openzeppelin.com/) for secure contract libraries
- [Foundry](https://getfoundry.sh/) team for amazing development tools

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

**Built with ❤️ in Port Harcourt, Nigeria 🇳🇬**

**Part of my journey to becoming a professional Web3 developer.**