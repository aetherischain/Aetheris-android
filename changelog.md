# AetherisWallet Changelog

All notable changes to **AetherisWallet** will be documented in this file.

---

## [1.0.1-BETA7] - 2026-12-28
### Fixed & Added
- **Staking Deposit & Send Exit Fix:** Fixed `BRWalletManager.publishCallback()` calling `Activity.onBackPressed()` after the `"Sent!"` confirmation overlay (`FragmentSignal`) dismissed itself; when initiating Stake deposits directly from `FragmentStake` (empty backstack), this previously called `finish()` on `BreadActivity` and closed the wallet. Now it only pops open overlay fragments cleanly when `getBackStackEntryCount() > 0`, and guards `BRAnimator.showBreadSignal` / `FragmentSignal` against saved-state commits.
- **Staking Unstake Crash Fix:** Fixed `CalledFromWrongThreadException` in `FragmentStake` after entering PIN (`FragmentPin.handleSuccess()` executes `BRAuthCompletion` off the main thread); all auth callbacks and UI state helpers (`setBusy`, `setLoading`, `showHint`, `clearHint`) now safely dispatch to the main Looper and check fragment lifecycle state, and `onPause()` no longer drops active action callbacks when OS Keyguard prompts for credentials.
- **PIN & Auth Lifecycle Fixes:** Fixed `AuthManager.checkAuth()` incrementing `failCount` even on a matching PIN before `authSuccess()` ran (which previously left failed attempts counted whenever `BETA6` crashed mid-auth, escalating `Wallet Disabled` lockouts to 5+ minutes), called `authSuccess()` before `completion.onComplete()` in `FragmentPin`, guarded `DisabledActivity` countdown timer bounds, fixed `FragmentPin` to pop itself cleanly from `FragmentActivity.getSupportFragmentManager()` instead of the deprecated platform `FragmentManager`, added cancellation callbacks on dismiss/outside tap, guarded `AuthManager.authPrompt` and `BRDialog` against committing after `onSaveInstanceState`, and cancelled delayed biometric auto-prompts in `LoginActivity.onPause()`.
- **Automatic Crash & Error Reporting (`ErrorReporter`):** Added secret-free uncaught crash persistence (`pending_crash_reports/`) + automatic upload and retry on startup, plus non-fatal staking/auth error reporting to `https://aetherischain.go.ro/staking-api/client-error`.
- **Startup Intro Flash & Modern Cosmic Login Screen:** Eliminated the brief flash of the "New / Recover Wallet" (`IntroActivity`) screen on app launch when a wallet already exists, applied dark cosmic window theme (`CosmicLaunchTheme`), removed the outdated `1 AETH = 0.00 USD` block from `LoginActivity`, and redesigned the login screen with the circular Aetheris logo and cosmic dark card/keypad styling matching the wallet interior.

---

## [1.0.1-BETA6] - 2026-12-25
### Added & Fixed
- **Crash & Memory Leak Fixes:** Eliminated the JNI `NewGlobalRef` transaction-array leak in `wallet.c`, fixed `txDeleted` JNI arguments, added `PushLocalFrame`/`PopLocalFrame` and exception checks to native callbacks in `wallet.c` and `PeerManager.c`, slowed excessive 100ms sync UI/API polling (`SyncManager`, `BRApiManager`, `HistoryFragment`), shared one `OkHttpClient`, bounded `BRExecutor` pools, implemented `Serializable` on `TxMetaData`, and hardened transaction/lifecycle edge cases.
- **Translations & Language Switching:** Fixed `LocaleHelper` runtime resource switching across all activities, added full Romanian (`ro`) localization, completed Polish (`pl`) translations, and localized previously hardcoded Home, Staking, Terminal, Menu, and Settings strings across all 17 supported languages.
- **GitHub Releases In-App Auto-Updater:** Added `GitHubUpdateManager` with automatic startup checks and manual checks in Settings/About against `aetherischain/Aetheris-android` GitHub Releases (`versionCode 20261225`, disabled on `-PplayStore=true` builds and Play Store installs).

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
