# Automated Hardware Research Validation

DriveLink uses automated checks to assist maintainers
when reviewing community hardware contributions.

## Validation checks

- JSON schema compliance.
- Duplicate JSON properties.
- Unique hardware product identifiers.
- Consistent manufacturer and model directories.
- Consistent cross-file product identifiers.
- Firmware fingerprint formatting.
- Flash memory boundaries.
- Canonical memory coverage.
- Analogue input resolution limits.
- Conflicting pin assignments.
- Missing research references.
- Prohibited file types and directories.
- Public firmware installation approval restrictions.

## Validation results

Errors prevent the validation check from passing.

Warnings identify incomplete research or evidence that
requires further investigation.

A successful validation result does not establish physical
hardware compatibility or firmware installation safety.

## Local validation

Python 3.12 is recommended.

From the repository root:

    python -m pip install -r Tools/requirements.txt
    python Tools/validate_hardware.py

## Security

The validation workflow uses read-only repository permissions.

Contributors must not submit proprietary firmware, EEPROM
dumps, private source code or credentials.

Automated checks do not replace manual content review.

Changes to validation scripts, schemas, dependencies and
GitHub workflows require additional maintainer scrutiny.

Final hardware approval remains the responsibility of
the DriveLink maintainer.

---

[Original research document](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/Documentation/AutomatedValidation.md)

[Licensing information](https://github.com/N0M4Dcode/DriveLink-Community/blob/main/LICENSE.md)