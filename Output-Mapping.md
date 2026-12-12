# EliteDrive V8M Output Mapping

## Peripheral outputs

| Function | Arduino pin | Active level | Physically tested |
|---|---:|---|---|
| Ignition LED | 2 | HIGH | True |
| Ignition vibration motor | 3 | HIGH | True |

## Display architecture

| Property | Value |
|---|---|
| Type | Seven segment |
| Data pin | 13 |
| Clock pin | 1 |
| Latch pin | 0 |
| Shift order | LSB first |
| Register bits | 16 |
| Decimal point present | True |
| Decimal point connection verified | False |

## Research limitations

- Output mappings apply to the researched reference unit.
- Electrical maximum ratings have not been independently established.
- Do not activate unknown outputs on other hardware revisions.

[Public source definition](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/Hardware/EliteDrive/V8M/OutputMapping.json)