# Hardware Validation

DriveLink distinguishes product identification from firmware
installation compatibility.

## Validation evidence

- Manufacturer and product identifier.
- PCB revision.
- USB identifiers.
- Microcontroller signature.
- Bootloader identification.
- Flash and EEPROM capacity.
- Application memory boundary.
- Original firmware fingerprints.
- Input and output mappings.
- Hardware capability assessment.

## Important limitations

A USB identifier or microcontroller signature alone cannot
establish product compatibility.

A firmware fingerprint identifies firmware contents, not
necessarily a unique physical device.

Unknown or conflicting hardware evidence must prevent
automatic firmware installation.

Final compatibility approval requires maintainer review
and appropriate physical testing.

---

[Original research document](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/Documentation/HardwareValidation.md)

[Licensing information](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/LICENSE.md)