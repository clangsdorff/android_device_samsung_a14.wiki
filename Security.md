# Security

- SELinux Enforcing. The kernel is built with `CONFIG_SECURITY_SELINUX_ALWAYS_ENFORCE`, permissive cannot be set.
- The vendor policy is rewritten for the open source HAL services.
- Android Verified Boot is enabled for the images the ROM builds.
- File based encryption with metadata encryption on `/data`.
- No root. `adb root` is not included.
- Security patch level follows LineageOS 24.0. The vendor patch level is the one of A145FXXSEDZF2.

For Play Integrity and key attestation, see [Play Integrity](Play-Integrity).
