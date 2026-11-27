# Omarchy QA Testing

## Project Overview

An independent software testing project focused on evaluating the functionality, stability, usability and reliability of Omarchy, an Arch Linux-based operating system.

The objective is to contribute useful testing feedback to the Omarchy open-source community through structured manual testing, exploratory testing, defect reproduction and release validation.

## Testing Scope

- Installation and system startup testing
- Smoke testing
- Functional testing
- Regression testing
- Release candidate validation
- System upgrade and migration testing
- Exploratory testing
- Defect reproduction and reporting
- Snapshot recovery verification

## Testing Methodology

Testing activities are based on ISTQB principles and include:

- Risk-based testing
- Equivalence partitioning
- Boundary value analysis
- State transition testing
- Error guessing
- Exploratory testing

## Test Environment

Testing is performed in an isolated QEMU/KVM virtual machine hosted on Linux Mint.

Detailed environment specifications are available in [Test Environment](docs/test-environment.md).

## Test Execution Summary

| Version | Channel | Testing Activity | Result |
|---|---|---|---|
| 4.5.0-3 | Stable | Smoke testing | 16/16 passed |
| 4.5.0-3 | Stable | Snapshot recovery | Passed |
| 4.6.0rc1-2 | RC | Upgrade verification | Passed |
| 4.6.0rc1-2 | RC | Regression testing | 16/16 passed |
| 4.6.0rc1-2 | RC | Chrome migration | 6/6 passed |

Results apply only to the executed test scenarios and documented environment.

## Repository Structure

- `docs/` — Test strategy, environment specifications and known observations.
- `test-cases/` — Reusable test cases and expected results.
- `test-execution/` — Test execution reports organized by release.
- `exploratory-testing/` — Testing charters, session notes and findings.
- `bug-reports/` — Defect reports and reporting templates.
- `evidence/` — Sanitized screenshots and system logs.

## Project Status

Active — initial stable and release candidate validation completed. Further functional and exploratory testing is planned.

## Resources

- [Omarchy Official Website](https://omarchy.org/)
- [Omarchy GitHub Repository](https://github.com/omacom/omarchy)
- [Omarchy Documentation](https://omarchy.org/manual/)
- [Omarchy Releases](https://github.com/omacom/omarchy/releases)

## Disclaimer

This is an independent QA project and is not an official Omarchy testing repository.