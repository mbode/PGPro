# PROJECT KNOWLEDGE BASE

**Generated:** 2026-01-18
**Commit:** d82b5f3
**Branch:** revive-2026-01

## OVERVIEW

iOS OpenPGP encryption app. Swift + ObjectivePGP framework. Feature-based MVC architecture with static service layer. GPL-3.0 licensed.

## STRUCTURE

```
PGPro/
├── Encryption/          # Encrypt message flow (MVC)
├── Decryption/          # Decrypt message flow (MVC)
├── Keychain/            # Key management (MVC)
├── Settings/            # App settings (MVC)
├── Global/
│   ├── Controller/      # AppDelegate lives HERE (non-standard)
│   ├── Model/
│   │   ├── Services/    # Core business logic (see subdirectory AGENTS.md)
│   │   ├── Data/        # Core Data: Contact entity
│   │   ├── Extensions/  # Swift extensions
│   │   └── Utilities/   # Logger, country codes
│   └── View/            # Shared UI components
├── Localizations/       # .xcloc localization catalogs
fastlane/                # Build automation (beta, release, screenshots)
docs/                    # Jekyll website for pgpro.app
PGProTests/              # Unit tests with PGP key fixtures
FLSnapshot/              # UI tests for App Store screenshots
```

## WHERE TO LOOK

| Task | Location | Notes |
|------|----------|-------|
| App entry point | `Global/Controller/AppDelegate.swift` | Builds UITabBarController programmatically |
| Encrypt/decrypt logic | `Global/Model/Services/CryptographyService.swift` | Wraps ObjectivePGP |
| Key storage | `Global/Model/Data/Contact+*.swift` | Core Data + Keychain hybrid |
| Add new feature tab | `AppDelegate.buildTabBarController()` | Follow existing MVC pattern |
| Build/deploy | `fastlane/Fastfile` | `beta`, `release`, `screenshots` lanes |
| Add test keys | `PGProTests/Keys/` + `PGProTestsKeys.swift` | .asc files + metadata struct |

## CODE MAP

| Symbol | Type | Location | Role |
|--------|------|----------|------|
| `AppDelegate` | Class | Global/Controller/ | Entry point, tab bar construction |
| `CryptographyService` | Static Class | Global/Model/Services/ | PGP encrypt/decrypt/verify |
| `ContactListService` | Static Class | Global/Model/Services/ | Contact CRUD, in-memory cache |
| `PersistenceService` | Static Class | Global/Model/Services/ | Core Data stack |
| `KeychainService` | Static Class | Global/Model/Services/ | Secure passphrase storage |
| `Contact` | NSManagedObject | Global/Model/Data/ | name, email, keyData |
| `Constants` | Enum | Global/Model/ | App ID, notification names |

## CONVENTIONS

- **Feature MVC**: Each feature (Encryption, Decryption, etc.) has own `Controller/`, `Model/`, `View/` subdirs
- **AppDelegate nested**: Lives in `Global/Controller/`, not project root
- **No SceneDelegate**: Single-window lifecycle, supports older iOS
- **Programmatic UI**: No Main.storyboard, only LaunchScreen.storyboard
- **Static services**: All services use `private init()` + static methods, no DI
- **SwiftLint**: Only `line_length` disabled

## ANTI-PATTERNS (THIS PROJECT)

| Pattern | Location | Reason |
|---------|----------|--------|
| Force unwrap passphrase | `CryptographyService.swift:79` | "hic sunt dracones" - known dangerous |
| `fatalError` in persistence | `PersistenceService.swift` | Core Data failures crash app |
| Empty catch blocks | `CodeScannerView.swift` | Silent failures |
| `#warning("TODO: ...")` | `EncryptionTableViewController.swift:146` | Unfinished cleanup |
| Hacky UI fixes | `DecryptionViewController`, `EncryptionViewController` | Manual height calculations |

## UNIQUE STYLES

- **Completion handlers**: Use `Result<T, Error>` pattern, no async/await
- **Build numbers**: Auto-incremented via `number_of_commits` in Fastlane
- **Test keys**: Stored as `.asc` resources with metadata in `PGProTestsKeys.swift`
- **In-memory cache**: `ContactListService` maintains static array synced with Core Data

## DEPENDENCIES (SPM)

| Package | Purpose |
|---------|---------|
| ObjectivePGP | OpenPGP cryptography (security audited by Cure53) |
| MimeParser | Parse encrypted email/MIME |
| SwiftTryCatch | Handle Obj-C exceptions in Swift |
| SPAlert | Toast-style alerts |
| ThirdPartyMailer | Open third-party mail apps |
| EmptyDataSet-Swift | Empty state UI |

## COMMANDS

```bash
# Development
open PGPro.xcodeproj

# Fastlane
bundle exec fastlane ios beta        # Build + upload to TestFlight
bundle exec fastlane ios release     # Build + upload to App Store
bundle exec fastlane ios screenshots # Generate App Store screenshots

# Tests
xcodebuild test -scheme PGPro -destination 'platform=iOS Simulator,name=iPhone 15'
```

## NOTES

- **No CI**: Builds triggered manually via Fastlane from local machine
- **ObjectivePGP bridging**: Heavy Obj-C interop via `SwiftTryCatch` for exception handling
- **Contact+Key.swift:27**: Hacky workaround for ObjectivePGP framework bug - check if still needed
- **Massive ViewControllers**: `EncryptionViewController` (546 lines), `KeychainViewController` (417 lines) - refactor candidates
