# Halite app: security model

Status: started 2026-11-29 from what's built (M1-S1 to S3); unlocking and the encrypted backup come in M1-S4 and S7.

## What it protects
The TOTP secrets: whoever has them can produce your codes.

## How
| Layer | Protection |
|---|---|
| At rest | the vault is encrypted with ChaCha20-Poly1305 under a random 256-bit data key; the data key is sealed by a hardware-backed Android Keystore key (StrongBox or TEE) that needs the user's authentication on every use and is invalidated when new biometrics are enrolled (D30) |
| Tampering | the file's header is authenticated; any changed byte or truncation makes it unreadable (tested, fuzzed) |
| In memory | the data key and secrets are zeroized when no longer needed; never shown in debug output |
| Leaving the device | no Android cloud backup or device transfer at all; the only backup is the app's own encrypted export (M1-S7) |
| On screen | screenshots and the Recents preview blocked (`FLAG_SECURE`); copied codes marked sensitive in the clipboard |
| Code | all `unsafe` and JNI confined to `halite-app-platform`; the Java helper never sees the vault |

## Limits and open items
- **Android 9–10 can only unlock with strong biometrics**, not the device PIN (those versions can't bind a key to the device credential per use). A device on Android 9 or 10 without a fingerprint or face sensor therefore can't use the vault. Decision D29 (biometrics or PIN) fully applies from Android 11.
- **New biometric enrolment makes the vault unreadable by design** (D30); recovery is restoring the encrypted backup, which setup will require (M1-S7).
- **Testing so far:** only the PIN path can be tested on the M500 (TEE, no biometric sensor, no StrongBox); the full flow waits for the owner to set a PIN on it.
- The temporary "Developer check" in Settings must be removed before release.
