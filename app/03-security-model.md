# Halite app: security model

> **Frozen reference (D55, 2026-12-01).** The owner replaced this single Slint app with a suite of native mobile apps on a shared Rust core (D49–D54): see [../mobile/](../mobile/). After halite-app PRs #16, #13 and #15 merge, this app is frozen as a reference until the native apps reach parity, then removed. What follows documents the Slint app as built.

Status: started 2026-11-29 from what's built (M1-S1 to S5, S7).

## What it protects
The TOTP secrets: whoever has them can produce your codes. From M2: the Halite ID sign-in, whose tokens act for you in the suite's apps (at first Halite CI/CD), and the device key, which deploying and rolling back require.

## How
| Layer | Protection |
|---|---|
| At rest | the vault is encrypted with ChaCha20-Poly1305 under a random 256-bit data key; the data key is sealed by a hardware-backed Android Keystore key (StrongBox or TEE) that needs the user's authentication on every use and is invalidated when new biometrics are enrolled (D30) |
| Tampering | the file's header is authenticated; any changed byte or truncation makes it unreadable (tested, fuzzed) |
| Consistency | every change is made on a copy and only takes effect once the encrypted vault is saved, so a failed save never leaves the app showing something the vault doesn't hold (M1-S5) |
| In memory | the data key and secrets are held only while unlocked and zeroized on lock; the app locks itself 60 seconds after you leave it, even in the background (D31); never shown in debug output |
| Leaving the device | no Android cloud backup or device transfer at all; the only backup is the app's own encrypted export (M1-S7): a passphrase of at least 12 characters, stretched with Argon2id (64 MiB, 3 passes) into a ChaCha20-Poly1305 key, the header authenticated, and restore limits so a crafted file can't exhaust memory |
| On screen | screenshots and the Recents preview blocked (`FLAG_SECURE`); copied codes marked sensitive in the clipboard; locking also clears search text, the link field and the editor, so no account names stay on screen behind the lock (M1-S5) |
| Sign-in (M2-S1, halite-app PR #11) | tokens sealed under the vault's data key in `signin.hal` (own magic `HALS`), never in backups, deleted when the key changes, wiped from memory when dropped; HTTPS only with bundled Mozilla roots and no redirects; PKCE, `state` and `nonce`; ID tokens ES256 only, all claims checked; the callback is a verified App Link (D41), and an unexpected one is ignored |
| Suite page (M2-S2, halite-app PR #12) | the access token goes only to Halite CI/CD, over HTTPS, as a Bearer token; refusals renew once, then sign out and delete the stored sign-in; the lists, project and job pages are cleared on lock and sign-out (M2-S3; at most 64 KiB of a job's log is kept in memory); the App Link is handed over only when its `state` matches the waiting sign-in, so a forged link can't use up a sign-in |
| Deploying (M2-S4, halite-app PR #15) | deploy, rollback and abandon need a signature from the phone's Keystore key (P-256, StrongBox or TEE). The key needs biometrics or the PIN on every use and is invalidated by new biometrics, so a stolen token alone can't deploy (D40). Each signature covers the method, path, body hash, a single-use 60-second nonce, the key id and the token's `jti`, so it can't be replayed or moved to another request or token. A major-version change needs an explicit confirmation |
| Code | all `unsafe` and JNI confined to `halite-app-platform`; the Java helper never sees the vault |

## Limits and open items
- *Resolved (2026-11-29):* Android 9–10 could only unlock with strong biometrics (they can't bind a key to the device PIN per use), so a device without a sensor couldn't use the vault. The owner raised the minimum to Android 11 (D32, amended), so every supported device gets biometrics or the PIN (D29); applied in M1-S4 (checked against its commit).
- **New biometric enrolment makes the vault unreadable by design** (D30); recovery is restoring the encrypted backup, which setup will require (M1-S7).
- **Testing so far:** the PIN path passed on the M500 on 2026-12-01 (TEE, no biometric sensor, no StrongBox): setup, unlock, lock, auto-lock, nothing shown while locked, and the required backup. Biometrics and StrongBox can't be tested on it. Two bugs found there are fixed (halite-app PR #16): the missing `USE_BIOMETRIC` permission, which stopped the vault being created, and auto-lock never firing.
- *Done:* the temporary "Developer check" was removed in M1-S4.
- *Resolved (2026-11-29, halite-app PR #6):* backup headers are checked (magic, version, reserved bytes, the Argon2 cost limits, the nonce/body split) before any key derivation, and a `backup_file` fuzz target checks that accepted headers stay within the limits and that the parts add up to the input; 14.6 million runs in 60 s without a crash.
- **Backups are enforced and reminded:** the first backup is required right after the first account is added (D30), and a banner returns whenever the vault has changed since the last one (that banner only works since S8's fix; as first merged it never appeared). A backup shared through the share sheet counts as made once the sheet opens; the app can't confirm it arrived.
- **Sharing a backup** goes through a read-only, unexported provider that only serves the shared file, to the app given a one-time grant; no storage permissions.
- **QR scanning:** the camera permission is asked only when scanning; the scanner screen blocks screenshots; camera frames and the scanned link are wiped from memory after use, and the link goes from the decoder to the vault without passing back through Java.
- **The release signing key** (not yet made by the owner): every future update must be signed with the same key, or Android refuses to install it over the existing app; losing it means users must uninstall (and restore from a backup), and anyone holding it could sign an update that installs over the real app. Keep it off the repository, with a safe, encrypted backup.
- **Revocation on sign-out depends on ID-A** (a known limit, not shown in the app; the app developer's call on 2026-12-01). The app skips revocation when Halite ID publishes no revocation endpoint. In practice no real sign-in can exist without it: today's Halite ID can't issue the app's tokens (resource indicators and JWT access tokens, D39), and ID-A brings those together with the revocation endpoint. The fake Halite ID has both. ID-A is in review (halite-id PR #16, in review, version 0.4.0).
- **M2-S1 not yet tested on a device or against the real Halite ID:** that needs ID-A, which brings the `halite-app` client, the App Link files and JWT access tokens.
- **No key attestation yet:** the app registers its device key with `attestation: null`, so Halite CI/CD can't verify that the key really lives in the phone's secure hardware. It trusts the app's word, from a fresh sign-in (under 5 minutes old). Android key attestation could be added later.
- **Signing out while offline** deletes the Keystore key but can't remove the registration at Halite CI/CD. That registration can't be used: the private key is gone from the Keystore, so nothing can sign with that `key_id` any more. It's only clutter on the account page, where CICD-B plans a list of device keys with revocation.
- **The desktop device key is unprotected** (a ring key in a development file): desktop builds are for development only.
- **M2-S4 not yet tested on a device** (the Keystore prompt) or against the real Halite CI/CD, which needs CICD-B.
- **Root certificates are bundled** (webpki-roots), not the device's: a change to Mozilla's list reaches users only with an app update.
- **If the key is lost** (new biometrics, or the screen lock removed), the vault can't be opened; the app offers restoring a backup (M1-S7) or starting over (which deletes everything).
