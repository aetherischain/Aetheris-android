# AetherisWallet FAQ

---

## General

### Is AetherisWallet free?

Yes. AetherisWallet is free to download and use. You only pay standard Aetheris network fees (typically under $0.01) when sending on-chain transactions, plus a `1%` pool fee on rewards when using the built-in PoS staking pool (`240 AETH` minimum).

### Is AetherisWallet open source?

Yes. Both the release repository ([Aetheris-android](https://github.com/aetherischain/Aetheris-android)) and the full Android/native source code ([AetherisWallet-android-source](https://github.com/aetherischain/AetherisWallet-android-source)) are open source on GitHub under the MIT License.

### Is AetherisWallet custodial?

No. AetherisWallet is **non-custodial**. Your private keys and 12-word recovery phrase stay locally on your Android device and are never uploaded to any server. Always back up your 12-word phrase offline before updating or switching devices.

### What platforms does Aetheris support?

- **Mobile SPV Wallet:** **Android** (`AetherisWallet v1.0.1`)
- **Full Node / Desktop Qt & Daemon (`v13.3.0`):** **Windows** and **Linux** (available on [github.com/aetherischain](https://github.com/aetherischain))

---

## Security & Staking

### Where are my private keys stored?

Locally on your Android device, encrypted and protected by Android Keystore and your PIN/biometrics. Keys are never transmitted over the network.

### What is the 12-word recovery phrase?

It is a standard BIP-39 cryptographic seed that generates all your Aetheris addresses and keys. Anyone with the 12 words can restore your wallet on a compatible device, so store it safely offline and never share it.

### How does in-wallet PoS Staking work?

AetherisWallet connects to Aetheris's PoS Staking backend (`https://aetherischain.go.ro/staking-api/`):
- **Minimum stake:** `240 AETH` (`10` confirmations)
- **Pool fee:** `1%` on staking rewards
- **Security:** Unstake requests are cryptographically signed on-device using your wallet key (`verifymessage`), ensuring only the key holder can authorize withdrawals.

---

## Technical

### What is AetherisWallet's relationship to Aetheris Core?

AetherisWallet is an SPV (Simplified Payment Verification) light client. Instead of downloading the entire blockchain, it connects directly to Aetheris network peers (`aetherischain.go.ro:25198`) and verifies transactions cryptographically.

### How fast are Aetheris blocks?

Aetheris targets **5-minute** block spacing (`300s`), with `10`-block maturity on coinbase and PoS stake outputs.

### What is the latest version?

See the [Changelog](./changelog.md) and [Releases](../../releases).

---

## Support & Links

- **Official Website:** https://aetherischain.com
- **Block Explorer:** https://aetherischain.go.ro
- **Official Mining Pool:** https://aetherischain.go.ro:8080
- **Discord Community:** https://discord.gg/PykGYppcDy
- **Security Policy:** [security.md](./security.md)

### Will AetherisWallet support ask for my recovery phrase?

**Never.** Support and moderators will never ask for your 12-word recovery phrase, private keys, or PIN.

---

## Read More

- **Back to README:** [README.md](./README.md)
