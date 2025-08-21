# BitLend Nexus - Bitcoin-Collateralized Lending Engine

[![Clarity Version](https://img.shields.io/badge/Clarity-v3-blue)](https://docs.stacks.co/clarity)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/Tests-Passing-brightgreen.svg)](tests/)

> A decentralized credit protocol powered by Bitcoin-backed collateral on the Stacks blockchain

## 🚀 Overview

BitLend Nexus redefines decentralized lending by combining the stability of Bitcoin with programmable smart contracts. The protocol introduces a trust-minimized system where users can lock Bitcoin, mint loans, and repay debt seamlessly on-chain while maintaining healthy collateralization levels through automated liquidation mechanisms.

### Key Features

- 🔒 **Secure Bitcoin-backed loan issuance** with automated collateral validation
- 📈 **Dynamic interest accrual** and comprehensive loan lifecycle management
- ⚡ **Automated liquidation** of undercollateralized positions
- 🏛️ **Configurable governance parameters** for collateral ratios and price feeds
- 📊 **Comprehensive visibility** into loan status, platform metrics, and active assets
- 🛡️ **Transparent risk management** mechanisms for lenders and participants

## 🏗️ Architecture

### Smart Contract Structure

```text
BitLend Nexus Contract
├── Core Constants & Error Codes
├── Data Variables (Platform state)
├── Data Maps (Loans, Users, Prices)
├── Private Functions (Calculations & Validations)
├── Public Functions (Core Protocol Logic)
├── Governance Functions (Admin Controls)
└── Read-Only Functions (Query Interface)
```

### Key Components

1. **Loan Management**: Create, track, and manage Bitcoin-collateralized loans
2. **Collateral System**: Secure Bitcoin deposits with automated validation
3. **Interest Calculation**: Dynamic interest accrual based on block height
4. **Liquidation Engine**: Automated position liquidation when collateral ratios fall below threshold
5. **Price Oracle Integration**: Real-time asset price feeds for accurate collateral valuation
6. **Governance Controls**: Administrative functions for protocol parameter management

## 📋 Contract Specifications

### Constants & Parameters

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| Minimum Collateral Ratio | 150% | Required collateral-to-loan ratio |
| Liquidation Threshold | 120% | Ratio that triggers liquidation |
| Platform Fee Rate | 1% | Protocol fee on operations |
| Interest Rate | 5% | Annual interest rate on loans |
| Supported Assets | BTC, STX | Valid collateral assets |

### Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u100 | ERR-NOT-AUTHORIZED | Unauthorized operation |
| u101 | ERR-INSUFFICIENT-COLLATERAL | Collateral below minimum requirement |
| u102 | ERR-BELOW-MINIMUM | Amount below minimum threshold |
| u103 | ERR-INVALID-AMOUNT | Invalid amount specified |
| u104 | ERR-ALREADY-INITIALIZED | Platform already initialized |
| u105 | ERR-NOT-INITIALIZED | Platform not yet initialized |
| u106 | ERR-INVALID-LIQUIDATION | Invalid liquidation attempt |
| u107 | ERR-LOAN-NOT-FOUND | Loan ID does not exist |
| u108 | ERR-LOAN-NOT-ACTIVE | Loan is not in active state |
| u109 | ERR-INVALID-LOAN-ID | Invalid loan identifier |
| u110 | ERR-INVALID-PRICE | Invalid price value |
| u111 | ERR-INVALID-ASSET | Unsupported asset type |

## 🔧 Installation & Setup

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v2.0+
- [Node.js](https://nodejs.org/) v18+
- [Git](https://git-scm.com/)

### Quick Start

1. **Clone the repository**

   ```bash
   git clone https://github.com/yushau-alabi/bitlend-nexus.git
   cd bitlend-nexus
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Run contract checks**

   ```bash
   clarinet check
   ```

4. **Execute tests**

   ```bash
   npm test
   ```

5. **Start development console**

   ```bash
   clarinet console
   ```

## 🎯 Usage Guide

### Core Operations

#### 1. Initialize Platform

```clarity
(contract-call? .bitlend-nexus initialize-platform)
```

#### 2. Deposit Collateral

```clarity
(contract-call? .bitlend-nexus deposit-collateral u1000000) ;; 1 BTC in satoshis
```

#### 3. Request Loan

```clarity
(contract-call? .bitlend-nexus request-loan u1000000 u500000) ;; 1 BTC collateral, 0.5 BTC loan
```

#### 4. Repay Loan

```clarity
(contract-call? .bitlend-nexus repay-loan u1 u550000) ;; Loan ID 1, repay with interest
```

### Governance Operations

#### Update Collateral Ratio

```clarity
(contract-call? .bitlend-nexus update-collateral-ratio u175) ;; Set to 175%
```

#### Update Price Feed

```clarity
(contract-call? .bitlend-nexus update-price-feed "BTC" u4500000000000) ;; Update BTC price
```

### Query Functions

#### Get Loan Details

```clarity
(contract-call? .bitlend-nexus get-loan-details u1)
```

#### Get Platform Statistics

```clarity
(contract-call? .bitlend-nexus get-platform-stats)
```

## 🧪 Testing

The project includes comprehensive test suites covering all contract functionality:

### Run All Tests

```bash
npm test
```

### Run with Coverage Report

```bash
npm run test:report
```

### Watch Mode (Development)

```bash
npm run test:watch
```

### Test Categories

- **Unit Tests**: Individual function testing
- **Integration Tests**: End-to-end workflow testing
- **Edge Cases**: Boundary condition and error handling
- **Governance Tests**: Administrative function validation

## 🔐 Security Considerations

### Audit Checklist

- ✅ **Reentrancy Protection**: All state changes before external calls
- ✅ **Integer Overflow Protection**: Safe arithmetic operations
- ✅ **Access Control**: Proper authorization checks
- ✅ **Input Validation**: Comprehensive parameter validation
- ✅ **Liquidation Logic**: Secure undercollateralized position handling
- ✅ **Price Oracle Security**: Valid price feed mechanisms

### Known Limitations

1. **Price Oracle Dependency**: Relies on external price feeds for accurate collateral valuation
2. **Single Asset Collateral**: Currently supports BTC collateral only
3. **Fixed Interest Rates**: Interest rates are not dynamically adjusted based on market conditions
4. **Liquidation Timing**: Liquidation depends on external triggers

## 🤝 Contributing

We welcome contributions to BitLend Nexus! Please follow these guidelines:

### Development Workflow

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes** and add tests
4. **Run the test suite**: `npm test`
5. **Commit your changes**: `git commit -m 'Add amazing feature'`
6. **Push to the branch**: `git push origin feature/amazing-feature`
7. **Open a Pull Request**

### Code Standards

- Follow Clarity best practices
- Maintain comprehensive test coverage
- Document all public functions
- Use descriptive variable and function names
- Include error handling for all edge cases

## 📊 Contract Metrics

| Metric | Value |
|--------|-------|
| Contract Size | ~300 lines |
| Public Functions | 8 |
| Private Functions | 6 |
| Read-Only Functions | 4 |
| Data Maps | 3 |
| Test Coverage | 95%+ |

## 🗺️ Roadmap

### Phase 1: Core Protocol ✅

- [x] Basic loan creation and management
- [x] Collateral deposit and withdrawal
- [x] Interest calculation and accrual
- [x] Liquidation mechanism

### Phase 2: Enhanced Features 🔄

- [ ] Multi-asset collateral support
- [ ] Dynamic interest rates
- [ ] Governance token integration
- [ ] Flash loan capabilities

### Phase 3: Ecosystem Integration 📅

- [ ] DEX integration for liquidations
- [ ] Cross-chain bridge support
- [ ] Insurance mechanisms
- [ ] Lending pool optimization

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- **Documentation**: [BitLend Nexus Docs](https://docs.bitlend-nexus.io)
- **Stacks Explorer**: [View Contract](https://explorer.stacks.co)
- **Community**: [Discord](https://discord.gg/bitlend-nexus)
- **Twitter**: [@BitLendNexus](https://twitter.com/bitlendnexus)

## ⚠️ Disclaimer

BitLend Nexus is experimental software. Use at your own risk. The protocol has not been audited by third-party security firms. Never invest more than you can afford to lose in decentralized finance protocols.

---

Built with ❤️ by the BitLend Nexus Team

Empowering decentralized finance through Bitcoin-backed lending
