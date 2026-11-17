# Play Integrity

Settings > System > Play Integrity. Everything is built into the ROM, no root or extra module is needed.

## Play Integrity Fix
When enabled, the ROM fetches the current Pixel Canary build fingerprint and applies it to the DroidGuard process (`com.google.android.gms.unstable`) only. The rest of the system and other apps keep the real device identity. Tap the active profile to fetch the latest one (`frameworks_base` 0014).

## Keybox
A `keybox.xml` can be loaded from storage or removed from the same page. Keystore uses it to sign key attestation (`system_security` 0001 and 0002). The keybox is managed through `IKeystoreMaintenance` and only the system UID can change it. The page checks the loaded keybox against Google's revocation list.

No keybox is shipped with the ROM.

## Verified boot state
The bootloader is unlocked, but the ROM reports a green verified boot state and a locked device to userspace.

## Meta apps
Instagram and Facebook choose their software video decoder threads from the device model. `frameworks_base` 0013 shows a newer Galaxy identity to these apps only, which makes Reels and video playback smoother.
