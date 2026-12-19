# AetherisWallet

**Non-custodial Aetheris wallet for Android.**

[![License](https://img.shields.io/badge/license-MIT-blue)](./LICENSE)

---

## About AetherisWallet

AetherisWallet is a self-custody Aetheris (`AETH`) wallet. Your keys. Your coins. No accounts, no KYC, no intermediaries.

- **Native AETH SPV** — fast SPV sync directly against Aetheris nodes (`aetherischain.go.ro`)
- **Aetheris PoS Staking** — server-managed pool staking (`240 AETH` minimum, `1%` pool fee) with cryptographic unstake signing
- **12-word recovery** — standard BIP-39 seed phrase
- **Free and open source** — MIT License

### Download & Releases

- **Latest Release:** **v1.0.1 (BETA 5)**
  - Sideload / Test APK (Debug-signed): [`AetherisWallet_v1.0.1_BETA5.apk`](./AetherisWallet_v1.0.1_BETA5.apk) or [`AetherisWallet_Latest.apk`](./AetherisWallet_Latest.apk)
  - Google Play App Bundle (Unsigned Release): [`AetherisWallet_v1.0.1_BETA5_release_unsigned.aab`](./AetherisWallet_v1.0.1_BETA5_release_unsigned.aab)
  - Play / Production APK (Unsigned Release): [`AetherisWallet_v1.0.1_BETA5_release_unsigned.apk`](./AetherisWallet_v1.0.1_BETA5_release_unsigned.apk)
- All releases can also be found in the [Releases](../../releases) section.

---

## Latest Updates (BETA 5)

- **Native Aetheris PoS Staking:** Fixed staking with real PoS backend (`https://aetherischain.go.ro/staking-api/`), `240 AETH` minimum stake, `1%` pool fee, dedicated deposit address, live APY/reward tracking, and signed `verifymessage` unstake withdrawals.
- **Redesigned Home Screen:** Cosmic dark UI with live total/spendable/staking balance, QuTrade price ticker, quick asset cards, action buttons, and glassmorphic transaction rows with expand/search (`Vezi tot`).
- **Block Explorer & Peers:** Updated explorer TX links to `https://aetherischain.go.ro/tx/`, replaced legacy `*.go.ro` seed domains with `aetherischain.go.ro`, added hostname support for manual nodes, and enhanced the `Terminal` peers list with port display & peer cache refresh.
- **Play Store Readiness:** Removed legacy third-party wallet branding/assets across all 15 languages, removed unused location/storage/ad-id permissions & AppsFlyer SDK, enforced HTTPS (`usesCleartextTraffic="false"`), locked down internal activity `exported="false"` flags, and passed `lintVital` with 0 errors (`versionCode 20261220`).

---

## Documentation

### Guides

- [What is Aetheris?](./what-is-aetheris.md) — Beginner's guide to AETH
- [Aetheris vs Bitcoin](./aetheris-vs-bitcoin.md) — Comparison of the two chains
- [How to back up your wallet](./how-to-backup.md) — Seed phrase security
- [How to send Aetheris](./how-to-send.md) — Step-by-step send guide

### Reference

- [FAQ](./faq.md) — Common questions
- [Security](./security.md) — Security model and practices
- [Changelog](./changelog.md) — Release history

---

## Key features

| Feature | Details |
|---|---|
| **Self-custody** | Private keys stored locally in Android KeyStore, never leave your device |
| **Aetheris PoW/PoS** | Native Scrypt PoW transactions and PoS pool staking support |
| **Block Explorer** | Direct transaction links to `https://aetherischain.go.ro/tx/` |
| **12-word recovery** | BIP-39 compatible |
| **Exchange & Market** | Live QuTrade AETH/USDT pricing and purchase links |
| **Open source** | MIT License |

---

## Contributing to Aetheris

Found a bug or issue? Please use the issues section of this repository.

- **Security:** See [security.md](./security.md) for responsible disclosure

---

## License

MIT — see [LICENSE](./LICENSE).
