# Firmware Backup Principles

Firmware backups are private recovery assets.

Before attempting firmware modification:

- Identify the microcontroller and bootloader.
- Establish the correct memory layout.
- Confirm that the backup operation is read-only.
- Perform independent reads where supported.
- Compare decoded memory contents.
- Calculate SHA-256 checksums.
- Preserve original files without modification.

A matching checksum confirms data integrity, not necessarily
hardware compatibility.

A verified backup is not proof that restoration will succeed.

Do not publish original firmware or EEPROM contents in
this repository.

Device-specific backup procedures require separate validation.

---

[Original research document](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/Documentation/FirmwareBackup.md)

[Licensing information](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/LICENSE.md)