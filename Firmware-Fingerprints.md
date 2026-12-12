# Firmware Fingerprints

DriveLink uses SHA-256 fingerprints to assist firmware
identification and integrity verification.

File hashes and decoded memory hashes represent different
forms of data and must not be confused.

## Original firmware file fingerprints

### originalFlashBackup

Representation: Intel HEX file bytes

SHA-256:

    9748F159922C75F0A12E9F58C2A8E142CFD209376A6D6496B6D744D191B14FC7

### originalApplicationRecovery

Representation: Intel HEX file bytes

SHA-256:

    806A0F591629A649C2A73292E98432713226FE94BBE68EAB0C339E6DFDA1D094

## Canonical memory fingerprints

### fullFlash

SHA-256:

    54CCAB05CBE11090A3504664912120C5115DB101622E91C18A7553201D3E9F29

- Start address: 0
- Region length: 32768
- Explicit bytes: 32730
- Complete coverage: False

### application

SHA-256:

    806A0F591629A649C2A73292E98432713226FE94BBE68EAB0C339E6DFDA1D094

- Start address: 0
- Region length: 28672
- Explicit bytes: 28672
- Complete coverage: True

### bootloaderRegion

SHA-256:

    612479750610C977055CEF15D0A8688BF212D46ECFD40BA4DAC11158EB9F86F6

- Start address: 28672
- Region length: 4096
- Explicit bytes: 4058
- Complete coverage: False


Omitted Intel HEX addresses are assumed to contain FF.

Incomplete explicit coverage must not be interpreted
as independently verified physical memory contents.

## Limitations

- Intel HEX file hashes depend on file representation.
- These are reference fingerprints, not unique device identifiers.
- Matching USB identifiers do not establish product compatibility.
- Matching firmware fingerprints do not prove electrical compatibility.

[Public source definition](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/Hardware/EliteDrive/V8M/Fingerprints.json)