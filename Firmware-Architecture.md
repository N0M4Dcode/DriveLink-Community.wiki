# EliteDrive V8M Hardware Architecture

## Research reference

Research performed by N0M4Dcode during December 2026.

The V8M was investigated through physical inspection,
firmware backup, communication analysis, analogue input
measurements and independently developed experimental firmware.

## Control Box

The Control Box contains a removable Arduino Micro using
the ATmega32U4 microcontroller.

Observed hardware includes:

- DCHANGE V8 V1.0 main PCB.
- S692126A_P6_231016 display PCB.
- Single seven-segment display.
- Physical front button.
- Rocker power switch.
- Proprietary peripheral connections.

The Arduino Micro is responsible for the observed input
processing, USB communication and peripheral output control.

## Black Hole

The Black Hole is the stalk mounting and connection assembly.

The reference configuration contains:

- Upper-left indicator and lighting stalk.
- Lower-left cruise control stalk.
- Upper-right wiper and washer stalk.
- Lower-right ignition key module.

Available evidence suggests the Black Hole primarily routes
electrical signals between attached modules and the Control Box.

The absence of an independent programmable controller or
identification EEPROM has not been conclusively established.

## Shared analogue inputs

Several physical controls share analogue input channels.

This means that simultaneous control activation can temporarily
obscure another control's electrical state.

Firmware must account for shared inputs rather than assuming
that an unavailable reading represents a released control.

## Firmware memory

The researched controller uses an ATmega32U4 with 32 KiB flash
and 1 KiB EEPROM.

The reference application boundary is 28 KiB, with the remaining
4 KiB reserved for the bootloader.

Original firmware backups were read independently and retained
privately.

Experimental DriveLink firmware has been installed and tested
on the reference unit.

Restoration of the original firmware has not yet been
physically demonstrated.

## Compatibility

These findings describe one researched V8M reference unit.

They must not be treated as proof that other EliteDrive
products or hardware revisions use identical circuitry.

---

[Original research document](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/Hardware/EliteDrive/V8M/Architecture.md)

[Licensing information](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/LICENSE.md)