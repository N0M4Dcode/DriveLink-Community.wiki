# DriveLink Hardware Definition Schemas

Schema version: 1

These JSON schemas establish the standard structure for
DriveLink community hardware research.

## Definitions

| Schema | Validates |
|---|---|
| Hardware.schema.json | Product identification and hardware revisions |
| Fingerprints.schema.json | Firmware hashes and memory fingerprints |
| InputMapping.schema.json | Analogue input observations |
| OutputMapping.schema.json | Peripheral output observations |

## Contribution requirements

Every hardware product must have a Hardware.json definition.

Additional research files should be supplied when supported
by actual observations or independently verified evidence.

Unknown hardware information must not be fabricated.

## Installation approval

Public hardware definitions cannot authorise firmware
installation. Installation approval is managed separately
by DriveLink's trusted compatibility system.

## Validation limitations

Schema validation establishes structural correctness only.

Additional automated checks must verify:

- Unique product identifiers.
- Consistent product identifiers across files.
- Valid memory boundaries.
- Memory coverage consistency.
- ADC readings within resolution limits.
- Conflicting pin assignments.
- Referenced research files.
- Prohibited or sensitive file types.

Physical compatibility requires separate maintainer review.

## Future hardware

Version 1 reflects the currently researched EliteDrive V8M
architecture. Future schema revisions may introduce support
for other microcontrollers, digital buses, HID devices,
rotary encoders and alternative display architectures.

Developed by N0M4Dcode.

---

[Original research document](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/Schemas/README.md)

[Licensing information](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/LICENSE.md)