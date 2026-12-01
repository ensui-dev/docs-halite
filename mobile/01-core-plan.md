# N0: the shared mobile core (plan)

Status: **draft plan**, 2026-12-01, by the app's developer, following D49–D55. Nothing is built yet. Distribution (point 5) was decided by the owner on 2026-12-01 (D58). It lives in `halite-mobile-core`, today's `halite-app` repository, which is renamed later (D53).

## 1. Who does what
- **Native side:** the biometric prompt and the Keystore or Keychain.
- **Rust:** the cryptography and the accounts.
- **Unlocking:** the native side unwraps the vault's data key behind the prompt and passes it to Rust. Rust opens the vault and keeps the accounts in memory that's wiped on lock. Rust never calls back into the interface.
- **Trade-off:** the data key passes briefly through Kotlin or Swift memory, and the native code wipes it at once. On Android, `Cipher` returns it there anyway.

## 2. Workspace
- `halite-mobile` (from `halite-app-core`): the core. The vault, store, session, `otpauth`, backup and QR decoding, with the vault store and session logic moving in from the Slint app, free of any interface code.
- `halite-mobile-net` (from `halite-app-net`): sign-in, the API clients and request signing; exported later for the ID and CI/CD apps.
- `halite-mobile-ffi` (new): the UniFFI exports (uniffi 0.33, proc-macros, library mode).

The names match the `halite-mobile-core` repository and avoid halite-common's `halite-core`.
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

## 5. How the app repositories get the core (**decided, D58**)
- **Chosen for now:**
  - the AAR from a private GitHub Packages Maven feed;
  - the XCFramework as a release asset that SwiftPM fetches by checksum;
  - each app repository reads them with its own read-only token.
- **Later:** Halite Forge's own package registry replaces GitHub Packages once Forge exists.
- *Not chosen:* a git submodule of the core in each app repository.

## 6. Tests and CI
- The Rust tests and fuzz targets carry over.
- Kotlin binding tests run on Linux (JNA with the host library). Swift tests run on macOS: GitHub's runners and the owner's Mac.
- CI builds the AAR and the XCFramework, and publishes them on a version tag.

## 7. Not in N0
- **No app screens.**
- **N1** is the Halite Authenticator for Android (repository `halite-authenticator`), matching the Slint app's M1. It needs that repository created, with the owner's OK.

## The data key outside Rust (a known limit)
N0 keeps the copies of the data key outside Rust few and short-lived:
- **Android:** the key is unwrapped with `Cipher.doFinal` into an output array the app allocates. That array goes to Rust in one call and is filled with zeros right after.
- **Rust** takes the key as a `Vec<u8>` and moves it at once into a zeroizing `DataKey`, so UniFFI's buffer copy is wiped when dropped.
- **Generating a key:** Rust makes the data key and returns it once, for the native side to wrap; it's wiped the same way.

**What can't be wiped:**
- On the JVM, UniFFI copies the bytes into a direct (off-heap) buffer. The garbage collector doesn't move it, but it can't be wiped, and the garbage collector may have copied the original `byte[]`.
- On iOS, `SecKeyCreateDecryptedData` returns `CFData`, which can't be reliably wiped.

These copies stay inside the app's own process. It's a small widening of the Slint app, where the key lived only in Rust's wiped memory.

**Alternative considered:** unwrapping into Rust-owned memory. That needs JNI calls from Rust again, which the native split (D49, D50) exists to remove, so it was rejected (the app's developer's call, 2026-12-01).

## Notes from the documentation review
- *Resolved:* the first draft named the core crate `halite-core`, clashing with halite-common's crate of that name. It's now `halite-mobile` (section 2).
- *Recorded:* the copies of the data key outside Rust are now a known limit, with what N0 does about them (above). It goes into the security model when N0 is built.
