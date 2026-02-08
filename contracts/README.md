# ⚡ WattShare - Perpetual Futures Simulator

> 🚀 A decentralized perpetual futures trading platform built on Stacks blockchain with funding rates and margin mechanics

## 📋 Overview

WattShare is a smart contract implementation of a perpetual futures exchange that allows users to open leveraged positions (long or short) on STX with automatic funding rate mechanisms and margin call liquidations. This MVP demonstrates the core mechanics of modern crypto derivatives trading.

## ✨ Features

- 📈 **Long/Short Positions** - Open leveraged positions up to 10x
- 💰 **Funding Rates** - Automatic funding payments between long and short traders
- 🔒 **Margin Requirements** - Minimum 150% margin ratio with 110% liquidation threshold
- ⚡ **Liquidations** - Automatic position closure when margin falls below threshold
- 💵 **STX Settlement** - All positions and payments settled in STX tokens
- 🎯 **Oracle Price Feed** - Simulated price oracle for position valuation

## 🎓 What You'll Learn

- **Funding Rates**: How perpetual futures stay pegged to spot prices through funding payments
- **Leverage Mechanics**: How borrowed capital amplifies both gains and losses
- **Margin Calls**: When and why positions get liquidated
- **Position Management**: Opening, maintaining, and closing leveraged trades

## 🛠️ Core Functions

### Deposit & Withdraw
```clarity
(deposit (amount uint))
(withdraw (amount uint))
```
Manage your STX balance in the contract.

### Position Management
```clarity
(open-position (size uint) (margin uint) (leverage uint) (is-long bool))
(close-position)
```
Open a new leveraged position or close your existing one.

### Funding Mechanism
```clarity
(apply-funding-payment)
(update-funding-rate)
```
Apply periodic funding payments and update the rate based on long/short imbalance.

### Liquidation
```clarity
(liquidate (user principal))
```
Liquidate positions that fall below minimum margin requirements.

### Read-Only Functions
```clarity
(get-position (user principal))
(get-balance (user principal))
(get-oracle-price)
(get-funding-rate)
(calculate-margin-ratio (user principal))
```

## 📊 Key Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| Max Leverage | 10x | Maximum position leverage |
| Min Margin Ratio | 150% | Minimum margin to position value |
| Liquidation Threshold | 110% | Margin ratio triggering liquidation |
| Funding Interval | 144 blocks | ~24 hours between funding payments |
| Basis Points | 10,000 | Precision for calculations |

## 🎮 Usage Example

1. **Deposit STX**
   ```clarity
   (contract-call? .wattshare deposit u1000000)
   ```

2. **Open Long Position** (2x leverage)
   ```clarity
   (contract-call? .wattshare open-position u10 u500000 u2 true)
   ```

3. **Check Your Position**
   ```clarity
   (contract-call? .wattshare get-position tx-sender)
   ```

4. **Apply Funding Payment** (after 144 blocks)
   ```clarity
   (contract-call? .wattshare apply-funding-payment)
   ```

5. **Close Position**
   ```clarity
   (contract-call? .wattshare close-position)
   ```

6. **Withdraw STX**
   ```clarity
   (contract-call? .wattshare withdraw u1000000)
   ```

## ⚠️ Risk Warnings

- 🔴 High leverage amplifies both profits AND losses
- 🔴 Positions can be liquidated if margin falls below 110%
- 🔴 Funding payments occur every 144 blocks (~24 hours)
- 🔴 Price movements can cause rapid margin erosion
- 🔴 This is educational software - use at your own risk

## 🏗️ Project Structure

```
wattshare/
├── contracts/
│   └── wattshare.clar
├── tests/
│   └── wattshare_test.ts
└── README.md
```

## 🚦 Getting Started

### Prerequisites
- Clarinet installed
- Basic understanding of Clarity smart contracts
- STX tokens for testing

### Installation

```bash
clarinet new wattshare
cd wattshare
# Copy wattshare.clar to contracts/
clarinet test
```

### Testing

```bash
clarinet console
```

Then interact with the contract using the usage examples above.

## 🔮 Future Enhancements

- [ ] Multiple trading pairs
- [ ] Real oracle integration (Redstone, Pyth)
- [ ] Advanced order types (limit, stop-loss)
- [ ] Partial position closing
- [ ] Insurance fund for liquidations
- [ ] Dynamic leverage limits
- [ ] Position history tracking

## 📚 Learning Resources

- [Binance Perpetual Futures Guide](https://www.binance.com/en/support/faq/perpetual-futures)
- [Funding Rate Explained](https://www.binance.com/en/support/faq/funding-rates)
- [Clarity Language Book](https://book.clarity-lang.org/)
- [Stacks Documentation](https://docs.stacks.co/)

## 🤝 Contributing

Contributions welcome! Please open an issue or PR.

## 📄 License

MIT License

## ⚡ Built With

- Clarity Smart Contract Language
- Stacks Blockchain
- Clarinet Development Environment

---

**Disclaimer**: This is educational software demonstrating perpetual futures mechanics. Not financial advice. Trade responsibly.