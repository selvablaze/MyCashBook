# MyCashBook

**Version:** `1.0` (`versionCode = 1`, `versionName = "1.0"`)  
**Package / Application ID:** `com.example.mycashbook`  
**Platform:** Android 11+ (`minSdk = 30`, `compileSdk = 37`, `targetSdk = 37`)  

**MyCashBook** is a completely offline, privacy-first personal finance application for Android built with **Jetpack Compose**, **Room**, and **SQLCipher**. Designed around **double-entry accounting** in exact integer **INR paise (`Long`)**, two-tier authentication, an encrypted quick-entry inbox (**ADR-001**), and portable encrypted `.mcbak` backups, MyCashBook stores zero data in the cloud and declares **no `INTERNET` permission**.

---

## Core Design Principles

- **100% Offline & Zero Telemetry:** No `INTERNET` permission, no analytics SDKs, no remote servers, and `android:allowBackup="false"`.
- **Two-Layer Zero-Trust Security:** Separate Level 1 (**Application Lock**) and Level 2 (**Financial Vault**) credentials, backed by Android Keystore hardware encryption and PBKDF2-HMAC-SHA256 verifiers.
- **Exact Monetary Precision:** All financial calculations use integer **paise (`Long`)** formatted for Indian Rupees (`en-IN`, e.g., `₹50,000.00`)—avoiding floating-point rounding errors.
- **Audit-Grade Double-Entry Accounting:** Every financial mutation validates balanced `SUM(Debit) == SUM(Credit)` journal entries atomically inside SQLite transactions, using reversal entries instead of destructive edits.

---

## Features

### 1. Dual-Layer Authentication & Recovery
- **Initial Security Setup:** Enforces distinct Level 1 (App) and Level 2 (Financial Vault) passwords alongside a generated **256-bit Master Recovery Key**.
- **Application Lock (Level 1):** Protects entry into the app with configurable background relock (`30s` background timeout) and manual lock controls.
- **Financial Vault (Level 2):** Gates all balances, accounts, transaction ledgers, loans, reports, and backups behind an independent Vault password or hardware **`BiometricPrompt` (`BIOMETRIC_STRONG`)**.
- **Brute-Force Protection:** Exponential backoff rate-limiting triggers after 3 consecutive failed attempts on either App or Vault authentication.
- **In-Memory State Scrubbing:** Locking the vault revokes the active session token and clears all sensitive financial state from ViewModel/Repository memory immediately.
- **Master Key Recovery:** Independently resets forgotten App or Vault passwords using the offline 256-bit Master Recovery Key without data loss.

### 2. Encrypted Quick-Entry Mode (ADR-001)
- Record **Income, Expenses, Transfers, Loans, Debts, Savings, Investments, and Assets** right from the Quick-Entry Home screen **without unlocking the Financial Vault**.
- **Zero Balance Exposure:** Home screen displays only action tiles and a non-sensitive queued count; account selectors display masked identifiers without balances.
- **Immediate Encryption & Idempotent Reconciliation:** Entries are encrypted immediately with **AES-256-GCM** and queued with UUID idempotency keys, then validated and reconciled atomically into the double-entry ledger upon the next Vault unlock. Failed items are retained with diagnostics and never silently dropped.

### 3. Double-Entry Financial Ledger & Portfolio Management
- **Accounts & Balances:** Track Savings/Current Bank Accounts, Physical Cash wallets, and Credit Cards.
- **Credit Card Billing Cycles:** Tracks unbilled vs. billed statement balances, available credit limits, month-end/leap-year closing & due dates, and card repayments modeled as liability transfers (preventing duplicate expense counting).
- **Loans & EMIs:** Manage both **Borrowed Loans (Liabilities)** and **Money Lent (Receivables)** with separate principal and interest repayment tracking.
- **Savings, Investments & Physical Assets:** Track goal progress, investment valuations, and asset holdings contributing to consolidated **Net Worth (`Assets - Liabilities`)**.
- **Immutable Ledger & Reversals:** Search active and archived transactions with category/type filters and post balanced `REVERSAL` entries with audit reasons.

### 4. Historical Archiving & Analytics
- **Encrypted Historical Archives:** Configurable active retention period (`1M`, `2M`, `3M`, `6M`, `12M`) GZIP-compresses and encrypts older periods (`AES-256-GCM`) with SHA-256 integrity verification prior to pruning active rows.
- **Financial Reports:** Monthly income/expense summaries, 6-month net cash flow trends, category expense breakdowns, net worth distribution, and both **Indian Financial Year (Apr–Mar)** and **Calendar Year (Jan–Dec)** totals—seamlessly incorporating archived periods while excluding reversed entries.

### 5. Portable Encrypted Backups (`.mcbak`)
- Export and restore full encrypted backups via Android **Storage Access Framework (SAF)**.
- **Format & Hardening:** `PRAGMA wal_checkpoint` + `VACUUM INTO` clean snapshot, GZIP compression, **PBKDF2-HMAC-SHA256 + AES-256-GCM** encryption under an independent **Backup Recovery Credential**, SHA-256 integrity verification, zip-bomb size limits (`100MB`), and atomic database swap with automatic rollback on verification failure.

### 6. Privacy & UI Protection
- **`FLAG_SECURE` Enforcement:** Blocks screenshots and recent-app thumbnail previews on sensitive screens.
- **Adaptive Material 3 UI:** Edge-to-edge Jetpack Compose interface with Light and Dark theme support (`MyCashBookTheme`).

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language & Build** | Kotlin `2.2.10`, Android Gradle Plugin `9.5.3`, KSP `2.3.6`, JVM `11` |
| **UI** | Jetpack Compose (BOM `2026.02.01`), Material 3, Material Icons Extended |
| **Database & Encryption** | Room `2.8.5`, SQLCipher for Android `4.21.0`, Android Keystore (`AES-256-GCM`) |
| **Async & Lifecycle** | Kotlin Coroutines & `StateFlow`, AndroidX Lifecycle (`2.11.1`) |
| **Testing** | JUnit 4, AndroidX Test / Espresso, Room & SQLCipher Instrumentation Tests |

---

## Project Structure

```text
app/src/main/java/com/example/mycashbook/
├── MainActivity.kt                  # App lifecycle, FLAG_SECURE, auth stage routing
├── data/FinancialRepository.kt      # Unified repository facade & report computations
├── db/                              # Room AppDatabase, Entities, DAOs, Migrations, SQLite helper
├── ledger/                          # Double-entry validation, posting, reversals, balance services
├── model/FinancialModels.kt         # Domain models & exact Long paise INR formatting
├── repository/                      # Repository contracts & vault-gated Room implementations
├── security/                        # Keystore, SQLCipher, VaultSessionManager, ADR-001, Archives, .mcbak Backups
├── viewmodel/FinancialViewModel.kt  # Startup & protected workspace state machine
└── ui/                              # Material 3 theme, reusable components, and 12 Compose screens
```

---

## Building & Testing

### Prerequisites
- Android Studio with **JDK 17+** (Gradle toolchain compiles with Java 11 target)
- Android SDK Platform `37` and Build Tools installed
- Android 11+ (`API 30+`) emulator or physical device for instrumented tests

### Common Gradle Commands

```bash
# Build Debug APK
./gradlew app:assembleDebug

# Run Local Unit Tests (45 tests)
./gradlew app:testDebugUnitTest

# Run Instrumented Android Tests on connected device/emulator (9 tests)
./gradlew app:connectedDebugAndroidTest

# Run Android Lint
./gradlew app:lintDebug

# Build Minified & Shrunk Release APK (R8)
./gradlew app:assembleRelease
```

---

## Version History

### `v1.0` (`versionCode 1`) — Initial Working Release
- Resolved AGP 9 / Kotlin / KSP build pipeline and Room + SQLCipher runtime initialization.
- Completed dual-layer App & Vault authentication, Master Key recovery, hardware `BiometricPrompt` integration, ADR-001 encrypted quick-entry reconciliation, double-entry ledger & reversals, credit card statement cycle handling, encrypted historical archiving, and `.mcbak` SAF backup/restore.
- Refactored project identity, theme (`Theme.MyCashBook`), R8 rules, Room schemas, and all source/test packages to `com.example.mycashbook`.
- Verified with `app:assembleDebug`, `app:assembleRelease`, `app:lintDebug`, **45/45 unit tests**, **9/9 instrumented tests**, and live Android emulator execution.
"# MyCashBook" 
