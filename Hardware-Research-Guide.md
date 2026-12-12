# Hardware Research Methodology

## Research principles

Preserve the original hardware and firmware.
Record evidence before drawing conclusions.
Never assume two products are electrically identical.

## Research stages

1. Identify the product and manufacturer.
2. Identify the Control Box and attached modules.
3. Record USB identifiers and connection behaviour.
4. Identify the PCB revision and microcontroller.
5. Establish the correct read-only backup procedure.
6. Create two independent firmware backups where supported.
7. Compare decoded memory contents.
8. Generate firmware and application fingerprints.
9. Research the communication protocol.
10. Map analogue and digital input positions.
11. Investigate peripheral output circuitry.
12. Document supported hardware capabilities.
13. Submit findings for maintainer review.

## Safety

Disconnect power and USB before opening hardware.

Do not flash experimental firmware or activate unknown
electrical outputs during initial research.

Do not bypass microcontroller read protection.

Keep original backups privately and securely.

## Evidence classifications

- Observed: Directly measured or inspected.
- Reported: Supplied by another contributor.
- Inferred: A conclusion requiring further verification.
- Unknown: Insufficient evidence.

Do not present inferred information as verified hardware data.

---

[Original research document](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/Documentation/HardwareResearch.md)

[Licensing information](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/LICENSE.md)