# N0: the shared mobile core (plan)

Status: **draft plan**, 2026-12-01, by the app's developer, following D49–D55. Nothing is built yet. **Waiting on the owner's choice of distribution** (point 5). It lives in `halite-mobile-core`, today's `halite-app` repository, which is renamed later (D53).

## 1. Who does what
- **Native side:** the biometric prompt and the Keystore or Keychain.
- **Rust:** the cryptography and the accounts.
- **Unlocking:** the native side unwraps the vault's data key behind the prompt and passes it to Rust. Rust opens the vault and keeps the accounts in memory that's wiped on lock. Rust never calls back into the interface.
- **Trade-off:** the data key passes briefly through Kotlin or Swift memory, and the native code wipes it at once. On Android, `Cipher` returns it there anyway.

## 2. Workspace
- `halite-core` (renamed from `halite-app-core`): the vault store and the session logic move in from the Slint app, free of any interface code.
- `halite-net` (from `halite-app-net`): unchanged; exported later for the ID and CI/CD apps.
- `halite-ffi` (new): the UniFFI exports (uniffi 0.33, proc-macros, library mode).
- The Slint app moves to `legacy/`, outside the build (D55).

## 3. Exported API (the Authenticator's scope)
- **`VaultStore`:** whether a vault exists, reading and saving the wrapped key, making a new data key, `open(data key)`.
- **`Vault`** (unlocked):
  - the accounts, with search and the current codes;
  - add by link, edit, delete;
  - whether a backup is needed, create a backup, mark the backup done;
  - lock, which wipes the key.
  - Creating a backup runs Argon2id; the native side calls it off the UI thread.
- **Restore** a backup into a new vault.
- **`find_otpauth`** on a camera frame.
- **Auto-lock timing stays native:** `ProcessLifecycleOwner` on Android, `scenePhase` on iOS. D31's 1 minute still applies.

## 4. Shared native libraries
- **Android:**
  - `halite-core-android`, an AAR with the Kotlin bindings and the `.so` files for `arm64-v8a` and `x86_64`;
  - `halite-ui-android`, a Compose theme with the suite's colours and type.
- **iOS:**
  - `HaliteCore`, a Swift package around an XCFramework for `aarch64-apple-ios`, `aarch64-apple-ios-sim` and `x86_64-apple-ios-sim` (the last for the owner's Intel Mac);
  - `HaliteUI`, SwiftUI design tokens.

## 5. How the app repositories get the core (**the owner's choice, pending**)
- **Recommended:**
  - the AAR from a private GitHub Packages Maven feed;
  - the XCFramework as a release asset that SwiftPM fetches by checksum;
  - each app repository reads them with its own read-only token.
- **Alternative:** a git submodule of the core in each app repository.

## 6. Tests and CI
- The Rust tests and fuzz targets carry over.
- Kotlin binding tests run on Linux (JNA with the host library). Swift tests run on macOS: GitHub's runners and the owner's Mac.
- CI builds the AAR and the XCFramework, and publishes them on a version tag.

## 7. Not in N0
- **No app screens.**
- **N1** is the Halite Authenticator for Android (repository `halite-authenticator`), matching the Slint app's M1. It needs that repository created, with the owner's OK.

## Notes from the documentation review
- **Name clash:** halite-common already has a crate called `halite-core` (config, logging, health checks; [../common/README.md](../common/README.md)). A second `halite-core` in the mobile core would make the names ambiguous across the suite, and it would collide outright if the mobile core ever depends on halite-common. A distinct name avoids that, for example `halite-mobile` or `halite-vault`. *Raised with the app's developer.*
- **The data key on the native side:** beyond the copy Android's `Cipher` returns, UniFFI passes byte buffers by copying them across the boundary. Each copy (the JVM `byte[]`, the FFI buffer, Swift's `Data`) needs wiping, and the JVM's garbage collector may move or keep copies that can't be wiped. These copies are short-lived and inside the app's own process, so this is a small widening of what the Slint app had, where the key only ever lived in Rust's wiped memory. It belongs in the security model when N0 is built.
