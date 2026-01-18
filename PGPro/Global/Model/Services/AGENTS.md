# Services Layer

Core business logic. All services use **Static Class pattern** - no instantiation, no DI.

## PATTERN

```swift
class FooService {
    private init() {}  // Prevent instantiation
    static func doThing() { ... }
}
```

## SERVICE INVENTORY

| Service | Responsibility | State |
|---------|---------------|-------|
| `CryptographyService` | Encrypt/decrypt via ObjectivePGP | Stateless |
| `ContactListService` | Contact CRUD, maintains in-memory `[Contact]` | **Stateful** |
| `PersistenceService` | Core Data stack (`NSPersistentContainer`) | **Stateful** |
| `KeychainService` | Secure storage (passphrases) | Stateless |
| `AuthenticationService` | FaceID/TouchID via LocalAuthentication | Stateless |
| `WebKeyDirectoryService` | Fetch keys via WKD protocol | Stateless |
| `AppStoreReviewService` | Review prompt logic | Uses UserDefaults |
| `KeyConstructionService` | Build keys from armored strings | Stateless |
| `MimeParsingService` | Parse MIME from decrypted messages | Stateless |
| `ExampleDataService` | Generate sample data for testing | Stateless |

## ASYNC PATTERN

```swift
// Completion handler with Result
static func fetch(completion: @escaping (Result<Data, Error>) -> Void)

// Caller handles main thread
service.fetch { result in
    DispatchQueue.main.async { self.updateUI(result) }
}
```

No async/await. No Combine.

## ERROR HANDLING

Each service defines own error enum:
- `CryptographyError` - emptyMessage, invalidMessage, requiresPassphrase, wrongPassphrase, frameworkError, failedEncryption, failedDecryption
- `KeychainError` - itemNotFound, invalidItemFormat, unexpectedStatus
- `WKDError` - network/parsing failures

## COUPLING

Services call each other directly via static methods:
```
CryptographyService -> ContactListService.get()
                    -> AppStoreReviewService.increment()
ContactListService  -> PersistenceService.save()
```

No protocols. No mocking. Tight coupling by design.

## ANTI-PATTERNS

- `CryptographyService.swift:79`: Force-unwrap in passphrase closure (`passphrase!(contact!)`)
- `PersistenceService`: Uses `fatalError()` for Core Data failures
- Global mutable state in `ContactListService.contactList`

## ADDING NEW SERVICE

1. Create `NewService.swift` in this directory
2. Use `private init()` + static methods
3. Define error enum if needed
4. Follow completion handler pattern for async
