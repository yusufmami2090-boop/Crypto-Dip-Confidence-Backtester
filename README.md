# Crypto-Dip-Confidence-Backtester

> Validates that every dip is, in fact, the dip you definitely bought.

## Overview

The Crypto-Dip-Confidence-Backtester is a smart contract system built on the Stacks blockchain that helps traders analyze and validate their "buy the dip" strategies. This project provides a humorous yet functional approach to tracking market sentiment and trading decisions during cryptocurrency price dips.

## Features

### Paper Hands Thermometer
Measures the sweat level on your trackpad at -8% price drops. This contract tracks panic-selling indicators and provides metrics on investor confidence during market downturns.

**Key Capabilities:**
- Track price drop percentages
- Monitor panic-selling events
- Calculate confidence scores
- Historical data analysis
- Real-time sentiment tracking

### HODL Narrative Generator
Synthesizes retrospective courage for suboptimal exits. This contract helps traders craft compelling narratives for their trading decisions, regardless of outcomes.

**Key Capabilities:**
- Generate post-trade justifications
- Track holding periods
- Calculate exit timing metrics
- Provide narrative templates
- Historical performance review

## Architecture

The system consists of two independent smart contracts:

1. **paper-hands-thermometer.clar** - Monitors and measures trading anxiety during price dips
2. **hodl-narrative-generator.clar** - Creates retrospective analysis of trading decisions

Both contracts are designed to work independently without cross-contract calls or trait dependencies.

## Technical Stack

- **Language**: Clarity
- **Blockchain**: Stacks
- **Development Tool**: Clarinet
- **Testing Framework**: Vitest

## Project Structure

```
Crypto-Dip-Confidence-Backtester/
├── contracts/
│   ├── paper-hands-thermometer.clar
│   └── hodl-narrative-generator.clar
├── tests/
│   ├── paper-hands-thermometer.test.ts
│   └── hodl-narrative-generator.test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js and npm
- Basic understanding of Clarity smart contracts

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Crypto-Dip-Confidence-Backtester
```

2. Install dependencies:
```bash
npm install
```

### Development

Check contract syntax:
```bash
clarinet check
```

Run tests:
```bash
npm test
```

Start a local console:
```bash
clarinet console
```

## Usage

### Paper Hands Thermometer

The paper-hands-thermometer contract allows you to:
- Record price dip events
- Track user anxiety levels
- Calculate panic scores
- Query historical dip data

### HODL Narrative Generator

The hodl-narrative-generator contract enables you to:
- Store trading decisions
- Generate exit narratives
- Review past trades
- Calculate retrospective metrics

## Smart Contract Functions

Detailed documentation for each contract's public functions can be found in the respective contract files within the `contracts/` directory.

## Testing

Run the test suite:
```bash
npm test
```

Run specific contract tests:
```bash
npm test paper-hands-thermometer
npm test hodl-narrative-generator
```

## Deployment

Deploy to testnet:
```bash
clarinet deploy --testnet
```

Deploy to mainnet:
```bash
clarinet deploy --mainnet
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License - See LICENSE file for details

## Disclaimer

This project is for educational and entertainment purposes. Not financial advice. Always DYOR (Do Your Own Research) and trade responsibly.

## Acknowledgments

Built with Clarinet and the Stacks blockchain ecosystem.

---

*Remember: The best time to buy was yesterday. The second best time is at the bottom. The third best time is wherever we are now.*
