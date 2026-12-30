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

## Open Source & Binary Verification
Both the release binaries and the complete Android + native C SPV source code are open source under the MIT License:
- Releases & APKs: https://github.com/aetherischain/Aetheris-android
- Full Source Code: https://github.com/aetherischain/AetherisWallet-android-source
- **Automated Security Scanning:** Public static security analysis via GitHub CodeQL runs on both `aetheris-source` and `AetherisWallet-android-source` (no paid third-party commercial audit has been commissioned yet; all source code is public for independent review).
- **PGP & SHA-256 Release Verification:** Official release checksums (`SHA256SUMS.txt`) are detached-signed (`SHA256SUMS.txt.asc`) with the Aetheris Release Signing Key ([Aetheris-Signing-Key.asc](./Aetheris-Signing-Key.asc), fingerprint `9E12 8336 2B18 335C A2A6 5D24 F897 B50E 8383 32DE`):
  ```bash
  gpg --import Aetheris-Signing-Key.asc
  gpg --verify SHA256SUMS.txt.asc SHA256SUMS.txt
  sha256sum -c SHA256SUMS.txt
  ```

---

## Reporting a Vulnerability
If you discover a security issue in AetherisWallet or Aetheris Core, please open an issue in this repository or contact the team via Discord (`https://discord.gg/PykGYppcDy`).

---

## Read More
- **Backup Guide:** [how-to-backup.md](./how-to-backup.md)
- **Back to README:** [README.md](./README.md)
