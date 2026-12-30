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

- **Latest Release:** **v1.0.1 (BETA 7)**
  - Sideload / Test APK (Debug-signed): [`AetherisWallet_v1.0.1_BETA7.apk`](./AetherisWallet_v1.0.1_BETA7.apk) or [`AetherisWallet_Latest.apk`](./AetherisWallet_Latest.apk)
  - SHA-256 (`BETA 7 APK`): `8b9d8846b406a42658c8aed73b63de2172ba84ec771f943df5c0ab35a3833257`
  - Google Play App Bundle (BETA 6 Unsigned Release): [`AetherisWallet_v1.0.1_BETA6_playstore.aab`](./AetherisWallet_v1.0.1_BETA6_playstore.aab)
  - Play / Production APK (BETA 6 Unsigned Release): [`AetherisWallet_v1.0.1_BETA6_release_unsigned.apk`](./AetherisWallet_v1.0.1_BETA6_release_unsigned.apk)
- **PGP Release Verification:** Verify `SHA256SUMS.txt.asc` attached to each [Release](../../releases) using [`Aetheris-Signing-Key.asc`](./Aetheris-Signing-Key.asc) (Fingerprint: `9E12 8336 2B18 335C A2A6 5D24 F897 B50E 8383 32DE`).
- All releases can also be found in the [Releases](../../releases) section.

---

## Latest Updates (BETA 7)

- **Staking Deposit & Unstake Fixes:** Fixed `BRWalletManager.publishCallback()` unexpectedly closing the app after Stake deposit confirmations, fixed `CalledFromWrongThreadException` in `FragmentStake` after PIN entry, fixed `FragmentPin` dismissal via `SupportFragmentManager`, and added `onSaveInstanceState` / lifecycle guards in `AuthManager`, `LoginActivity`, and `BRDialog`.
- **Startup & Cosmic Login UI:** Eliminated the brief Create/Recover wallet flash on startup for existing wallets and redesigned the PIN/Biometric lockscreen with the Aetheris logo and dark cosmic styling matching the wallet interior (removing the static `1 AETH = 0.00 USD` row).
- **Automatic Crash & Error Reporting:** Added `ErrorReporter` to securely report uncaught crashes and non-fatal staking/auth failures (without PINs, passwords, or recovery phrases) to the Aetheris backend (`versionCode 20261228`).

- **Stability & Crash Fixes:** Fixed a critical JNI `NewGlobalRef` memory leak in `getTransactions()`, fixed `txDeleted` JNI signature handling, guarded native pthread callbacks (`PushLocalFrame`/`ExceptionCheck`), throttled sync/API polling (`SyncManager`, `BRApiManager`, `HistoryFragment`), shared a single `OkHttpClient`, bounded `BRExecutor` thread pools, made `TxMetaData` `Serializable`, and added null/bounds/lifecycle guards across activities and adapters.
- **Full Localization & Language Switching:** Fixed runtime locale switching (`LocaleHelper`) across all 17 supported languages, added full **Romanian (`ro`)** support, completed **Polish (`pl`)** translations, and moved hardcoded Home, Staking, Menu, Settings, and Terminal texts into localized XML resources.
- **GitHub Releases Auto-Updater:** Added `GitHubUpdateManager` to check `aetherischain/Aetheris-android` Releases at startup and from Settings / About, download the signed APK, and launch the Android installer via `FileProvider` (automatically disabled via `-PplayStore=true` and for Play Store installs, `versionCode 20261225`).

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
