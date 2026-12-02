# Omarchy QA Testing

## Project Overview

An independent software testing project focused on evaluating the functionality, stability, usability and reliability of Omarchy, an Arch Linux-based operating system, and its associated applications.

The objective is to contribute useful testing feedback to the Omarchy open-source community through structured manual testing, exploratory testing, defect reproduction and release validation.

The project emphasizes reproducible test scenarios, independent verification of application behaviour, accurate documentation and investigation of unexpected results before defect classification.

## Testing Scope

### Omarchy System Testing

- Installation and system startup testing
- Smoke testing
- Functional testing
- Regression testing
- Release candidate validation
- System upgrade and migration testing
- Snapshot recovery verification

### Folio File Manager Testing

- Navigation and keyboard shortcuts
- File and directory manipulation
- Input validation and filename length boundaries
- Cyrillic and Unicode filename support
- Hidden file operations
- Multiple item selection
- Filename conflict resolution
- Recursive directory operations
- File content integrity
- Undo and redo functionality
- Trash and data recovery
- Permanent deletion

## Testing Methodology

Testing activities are based on ISTQB principles and include:

- Risk-based testing
- Equivalence partitioning
- Boundary value analysis
- State transition testing
- Error guessing
- Exploratory testing
- Positive and negative functional testing
- Internationalization testing
- Zero-One-Many heuristic

Unexpected behaviour is investigated to distinguish potential software defects from environmental limitations, configuration issues and intended application behaviour.

Detailed information is available in the [Test Strategy](docs/test-strategy.md).

## Test Environment

Testing is performed in an isolated QEMU/KVM virtual machine hosted on Linux Mint.

Virtual machine snapshots provide controlled recovery points for release validation and regression testing.

Environment configuration changes and investigations are documented to support reproducibility.

Detailed environment specifications are available in [Test Environment](docs/test-environment.md).

## Test Execution Summary

### Omarchy Release Validation

| Version | Channel | Testing Activity | Result |
|---|---|---|---|
| 4.5.0-3 | Stable | Smoke testing | 16/16 passed |
| 4.5.0-3 | Stable | Snapshot recovery | Passed |
| 4.6.0rc1-2 | RC | Upgrade verification | Passed |
| 4.6.0rc1-2 | RC | Regression testing | 16/16 passed |
| 4.6.0rc1-2 | RC | Chrome migration | 6/6 passed |

### Folio Exploratory Testing

**Application version:** Folio 0.7.5-2

**Operating system:** Omarchy 4.6.0rc1-2

| Session | Testing Area | Executed | Passed | Inconclusive | Failed |
|---|---|---:|---:|---:|---:|
| EXP-001 | Navigation | 16 | 15 | 1 | 0 |
| EXP-002 | File and directory operations | 40 | 36 | 4 | 0 |
| **Total** | | **56** | **51** | **5** | **0** |

All 56 structured Folio test scenarios were executed.

Inconclusive results represent scenarios where intended application behaviour or sufficient evidence could not be fully established. They are not classified as confirmed software defects.

Results apply only to the executed test scenarios, application versions and documented environment.

## Exploratory Testing Sessions

### EXP-001 — Folio Navigation

**Date:** 2026-12-01

Focused on directory navigation, keyboard shortcuts, path handling, hidden file visibility, display modes and application behaviour under different window dimensions.

- [Exploratory Testing Report](exploratory-testing/EXP-001-folio-navigation.md)
- [Navigation Test Cases](test-cases/folio-navigation.csv)

### EXP-002 — Folio File Operations

**Date:** 2026-12-02

Focused on file and directory manipulation, input validation, boundary values, Unicode support, conflict resolution, data integrity, undo/redo and recovery mechanisms.

Key testing achievements:

- Verified the filesystem filename length boundary using 254, 255 and 256-byte inputs.
- Verified Cyrillic filename and directory operations.
- Validated recursive directory copying and deletion.
- Tested Replace, Skip and Keep Both conflict resolution options.
- Verified file restoration with and without naming conflicts.
- Validated undo and redo functionality.
- Independently verified file contents using SHA-256 checksums.
- Investigated and isolated host window manager shortcut interference.

- [Exploratory Testing Report](exploratory-testing/EXP-002-folio-file-operations.md)
- [File Operations Test Cases](test-cases/folio-file-operations.csv)

## Independent Verification

Graphical application behaviour is supplemented by terminal-based verification to validate actual filesystem state and file contents.

| Tool or Command | Purpose |
|---|---|
| `ls` | Verify file and directory existence |
| `cat` | Verify text file contents |
| `find` | Verify directory structures |
| `sha256sum` | Verify file content integrity |
| `diff -r` | Compare directory structures and contents |
| `getconf NAME_MAX` | Determine filename length limits |
| `wc -c` | Verify boundary test input length |
| `gsettings` | Investigate host configuration interference |
| Python CSV validation | Verify test case structure and identifier consistency |

## Test Artifacts

### Test Cases

- [Smoke Tests](test-cases/smoke-tests.csv)
- [Snapshot Recovery Tests](test-cases/snapshot-recovery.csv)
- [Upgrade Tests](test-cases/upgrade-tests.csv)
- [Browser Migration Tests](test-cases/browser-migration.csv)
- [Folio Navigation Tests](test-cases/folio-navigation.csv)
- [Folio File Operations Tests](test-cases/folio-file-operations.csv)

### Release Execution Reports

- [Omarchy 4.5.0-3 — Stable](test-execution/2026-11-26-stable-4.5.0-3.md)
- [Omarchy 4.6.0rc1-2 — Release Candidate](test-execution/2026-11-27-rc-4.6.0rc1-2.md)

### Supporting Documentation

- [Test Strategy](docs/test-strategy.md)
- [Test Environment](docs/test-environment.md)
- [Known Observations](docs/known-observations.md)
- [Bug Report Template](bug-reports/bug-report-template.md)

## Repository Structure

- `docs/` — Test strategy, environment specifications and known observations.
- `test-cases/` — Structured test cases and expected results.
- `test-execution/` — Test execution reports organized by release.
- `exploratory-testing/` — Testing charters, session reports and findings.
- `bug-reports/` — Defect reports and reporting templates.
- `evidence/` — Intended storage for sanitized screenshots and system logs.

## Project Status

Active — initial stable and release candidate validation completed, together with two Folio exploratory testing sessions covering 56 structured test scenarios.

### Completed Activities

- Stable release smoke testing
- Snapshot recovery verification
- Release candidate upgrade and regression testing
- Chrome migration validation
- Folio navigation exploratory testing
- Folio file operations exploratory testing
- Independent filesystem and data integrity verification
- Test environment interference investigation

### Planned Activities

- Contribute reproducible testing feedback to the open-source community.
- Investigate high-risk application functionality.
- Select suitable regression scenarios for automation.
- Evaluate desktop application automation tools.
- Develop reusable test data preparation and cleanup procedures.
- Implement automated filesystem and data integrity assertions.
- Perform regression testing against future releases.

## Resources

- [Omarchy Official Website](https://omarchy.org/)
- [Omarchy GitHub Repository](https://github.com/omacom/omarchy)
- [Omarchy Documentation](https://omarchy.org/manual/)
- [Omarchy Releases](https://github.com/omacom/omarchy/releases)

## Disclaimer

This is an independent QA project and is not an official Omarchy testing repository.

Testing results reflect the documented environment and executed scenarios. They do not represent exhaustive coverage or guarantee the absence of software defects.