# AetherisWallet Changelog

All notable changes to **AetherisWallet** will be documented in this file.

---

## [1.0.1-BETA5] - 2026-12-20
### Added & Fixed
- **Aetheris PoS Staking:** Replaced broken P2CS staking with backend-managed node PoS staking (`https://aetherischain.go.ro/staking-api/`), `240 AETH` minimum stake, `1%` pool fee, dedicated deposit address, live reward/pending status, and cryptographic `verifymessage` withdrawals.
- **Home UI Redesign:** Replaced static header/greeting with a dark cosmic hero balance card (`Spendable + Staking`), live asset cards (`Aetheris`, `PoS Staking`, `QuTrade Price`), action buttons (`Trimite`, `Primește`, `Cumpără`), modern dark transaction rows, `Vezi tot` search/expand, and high-contrast bottom navigation.
- **Block Explorer & Peer Discovery:** Updated transaction explorer URLs to `https://aetherischain.go.ro/tx/`, replaced `mining-p2pool.go.ro` / `aetherischain.net` with `aetherischain.go.ro`, added hostname support in `setFixedPeer`/`TrustedNode`, and upgraded `TerminalFragment` peer diagnostics + cache refresh.
- **Play Store & Rebranding Cleanup:** Removed unused `NexusWalletInfoActivity` / legacy third-party wallet strings & PNG assets across all 15 locales, removed unused `AppsFlyer` SDK and location/storage/Ad-ID permissions, set `usesCleartextTraffic="false"`, set `exported="false"` on internal activities, bumped `versionCode` to `20261220`, and generated release `.apk` & `.aab` bundles with 0 `lintVital` errors.

---

## [1.0.1-BETA4] - 2026-07-24
### Added
- **Staking Support:** Added Stake fragment UI for Aetheris PoS staking.
- **Side Menu:** Moved Terminal to the main navigation menu.
- **Notifications with Audio:** Integrated sound notifications for wallet events.
- **Support & Buy Links:** Updated Buy AETH URL and Customer Support contact links.
- **Localization:** Expanded multi-language support (added Polish translations and updated language selector).
- **Branding & Assets:** Updated high-resolution Aetheris logotypes, launcher icons, and branding.

---

## [1.0.0-aetheris] - 2026-05-20
### Added
- Initial release and rebranding to AetherisWallet.
