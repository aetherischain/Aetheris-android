# AetherisWallet Security

AetherisWallet is built around the principle that **you and only you** control your keys and coins. We never have access to your recovery phrase, private keys, or wallet PIN.

---

## Security Model

### 1. Non-Custodial (Self-Custody)
AetherisWallet generates and stores your BIP-39 keys strictly on your Android device.
- **Benefit:** You maintain direct control of your `AETH` without relying on a custodial exchange.
- **Responsibility:** Back up your 12-word recovery phrase offline.

### 2. Local Encryption & On-Device Signing
Private keys **never leave your device**. Standard transfers and PoS unstake authorization signatures (`verifymessage`) are signed locally using keys protected by **Android Keystore**, PIN, and biometrics.

### 3. SPV Verification
AetherisWallet acts as a lightweight SPV client communicating directly with Aetheris network nodes (`aetherischain.go.ro`) to verify blocks and transactions cryptographically.

### 4. Privacy-Safe Error Telemetry
Crash and critical error reports in `BETA 7+` (`ErrorReporter`) strip sensitive data — **zero PINs, passwords, keys, or 12-word seed phrases** ever leave your device.

---

## Open Source
Both the release binaries and the complete Android + native C SPV source code are open source under the MIT License:
- Releases & APKs: https://github.com/aetherischain/Aetheris-android
- Full Source Code: https://github.com/aetherischain/AetherisWallet-android-source

---

## Reporting a Vulnerability
If you discover a security issue in AetherisWallet or Aetheris Core, please open an issue in this repository or contact the team via Discord (`https://discord.gg/PykGYppcDy`).

---

## Read More
- **Backup Guide:** [how-to-backup.md](./how-to-backup.md)
- **Back to README:** [README.md](./README.md)
