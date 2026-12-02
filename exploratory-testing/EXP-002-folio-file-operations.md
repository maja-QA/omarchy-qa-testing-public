# EXP-002 — Folio File Operations Exploratory Testing

## 1. Session Information

| Attribute | Details |
|---|---|
| Session ID | EXP-002 |
| Date | 2026-12-02 |
| Application | Folio |
| Application version | 0.7.5-2 |
| Operating system | Omarchy 4.6.0rc1-2 |
| Testing approach | Manual exploratory and structured functional testing |
| Environment | QEMU/KVM virtual machine |
| Status | Completed |

## 2. Test Charter

Explore Folio's file and directory manipulation functionality to evaluate functional correctness, input validation, data integrity, conflict resolution and recovery mechanisms.

Investigate unexpected behaviour and distinguish application defects from environmental limitations or configuration-related interference.

## 3. Scope

### In Scope

- Folder creation and renaming.
- Duplicate and invalid name validation.
- Minimum and maximum filename length boundaries.
- Cyrillic and Unicode filename support.
- File and recursive directory copying.
- File and directory movement.
- Filename conflict resolution.
- Hidden file manipulation.
- Multiple item selection.
- Undo and redo functionality.
- File extension modification.
- File duplication.
- Soft deletion and Trash functionality.
- File restoration with and without naming conflicts.
- Permanent deletion.

### Out of Scope

- Large-scale file transfer performance.
- Network filesystem operations.
- External storage devices.
- Cross-filesystem operations.
- Physical hardware compatibility.
- Automated GUI testing.
- Exhaustive security testing.

## 4. Testing Techniques and Approaches

| Technique | Application |
|---|---|
| Equivalence partitioning | Valid and invalid folder names |
| Boundary value analysis | Minimum and maximum filename lengths |
| State transition testing | Undo, redo, deletion and restoration |
| Exploratory testing | Investigation of unexpected application behaviour |
| Zero-One-Many heuristic | Empty files, empty directories and multiple item selection |
| Internationalization testing | Cyrillic input, rendering and file manipulation |
| Positive functional testing | Valid file and directory operations |
| Negative functional testing | Invalid input and filename conflicts |
| Data integrity verification | File content and checksum comparisons |

## 5. Test Data

A dedicated disposable test directory was established under `~/folio-qa/` to isolate testing activities from unrelated user files.

Test data included:

- Zero-byte files.
- Text files containing different content.
- Hidden files.
- Empty directories.
- Non-empty directories containing nested files.
- Cyrillic filenames and directory names.
- Directory names containing spaces.
- ASCII names containing 254, 255 and 256 characters.
- Files with `.txt` and `.log` extensions.

The filesystem's maximum filename length was independently verified using `getconf NAME_MAX`, which returned 255 bytes.

## 6. Test Execution Results

| Functional area | Test cases | Passed | Inconclusive | Failed |
|---|---:|---:|---:|---:|
| Folder creation and renaming validation | FO-001–FO-014 | 10 | 4 | 0 |
| Upper filename length boundary | FO-015–FO-017 | 3 | 0 | 0 |
| File and directory copying | FO-018–FO-020 | 3 | 0 | 0 |
| Conflict handling and recovery | FO-021–FO-026 | 6 | 0 | 0 |
| File and directory movement | FO-027–FO-028 | 2 | 0 | 0 |
| Multiple selection and copying | FO-029–FO-030 | 2 | 0 | 0 |
| Undo and redo | FO-031–FO-032 | 2 | 0 | 0 |
| File renaming and duplication | FO-033–FO-035 | 3 | 0 | 0 |
| Move conflict handling | FO-036 | 1 | 0 | 0 |
| Deletion and restoration | FO-037–FO-040 | 4 | 0 | 0 |
| **Total** | **40** | **36** | **4** | **0** |

## 7. Key Findings

### 7.1 Filename Length Boundary

The maximum supported filename length was verified as 255 bytes.

| Input length | Expected result | Actual result |
|---|---|---|
| 254 bytes | Accepted | Accepted |
| 255 bytes | Accepted | Accepted |
| 256 bytes | Rejected | Rejected |

The upper filename length boundary was successfully verified using three-value boundary value analysis.

### 7.2 Data Integrity

File contents were independently verified using SHA-256 checksum comparisons and recursive directory comparisons.

Matching checksums were observed across tested copy, move, rename, duplicate, undo/redo and restoration operations where checksum verification was performed.

Recursive directory comparisons identified no differences in the tested directory structures and file contents.

### 7.3 Filename Conflict Resolution

Folio successfully handled the following copy conflict resolution options:

- Replace.
- Skip.
- Keep Both.

Replacing an existing file moved the previous version to Trash.

Restoring a file when its original filename was already occupied resulted in an automatically generated unique filename. Both existing and restored file contents were preserved.

### 7.4 Unicode Support

Cyrillic input and filename rendering were successfully verified.

The tested Unicode file and directory operations preserved filenames and file contents during renaming and movement.

### 7.5 Undo and Redo

Folio successfully reversed and reapplied a file copy operation.

Independent filesystem verification confirmed the expected file presence and content following these operations.

### 7.6 Deletion and Recovery

Soft deletion successfully moved files and directories to Trash.

Restoration returned files to their original location or assigned unique filenames when naming conflicts existed.

Permanent deletion removed the selected test file without moving it to Trash or affecting the other verified test data.

## 8. Inconclusive Results

| Test case | Observed behaviour | Classification rationale |
|---|---|---|
| FO-003 | Cancelling after a duplicate folder naming conflict leaves an Untitled Folder | Intended cancellation behaviour not established |
| FO-004 | Cancelling normal folder naming leaves an automatically named folder | Folder creation and renaming appear to be separate operations |
| FO-007 | Empty rename input closes the dialog without validation feedback | Original folder preserved but intended feedback behaviour not established |
| FO-008 | Whitespace-only rename input closes the dialog without validation feedback | Original folder preserved but intended feedback behaviour not established |

These scenarios were retained as inconclusive because the intended application behaviour could not be fully established.

No confirmed functional defects or data loss were identified in these scenarios.

## 9. Environment Investigation

During multiple item selection testing, inconsistent behaviour was observed when using Alt + Click.

Investigation identified that the Linux Mint Cinnamon host was configured to use Alt as its window manipulation modifier.

The modifier was temporarily disabled to isolate potential host interference.

Following this configuration change, individual selection and deselection worked correctly, and FO-029 and FO-030 were completed successfully.

The original host configuration was restored after testing.

The behaviour was classified as test environment interference rather than a confirmed Folio defect.

The investigation and configuration changes are documented in `docs/test-environment.md`.

## 10. Independent Verification Methods

Application behaviour was verified through graphical inspection and independent terminal-based filesystem checks.

| Command | Purpose |
|---|---|
| `ls` | Verify file and directory existence |
| `cat` | Verify text file contents |
| `find` | Verify directory structures |
| `sha256sum` | Verify file content integrity |
| `diff -r` | Compare directory structures and contents recursively |
| `getconf NAME_MAX` | Determine filesystem filename length limit |
| `wc -c` | Verify generated boundary input length |
| `gsettings` | Investigate and isolate host shortcut interference |

These methods provided verification beyond the graphical application's displayed state.

## 11. Test Limitations

- Testing was performed in a virtualized environment.
- Testing was limited to one Folio version and one Omarchy release candidate.
- The structured test cases were developed progressively during exploratory testing.
- Not all notification messages were captured verbatim.
- Formal application requirements were not available for all investigated behaviours.
- No automated GUI testing was performed.
- The results do not establish exhaustive functional coverage or guarantee the absence of defects.

## 12. Session Summary

| Metric | Result |
|---|---:|
| Structured file operation test cases | 40 |
| Executed | 40 |
| Passed | 36 |
| Inconclusive | 4 |
| Failed | 0 |
| Not Run | 0 |
| Execution completion | 100% |
| Pass rate across executed cases | 90% |
| Confirmed software defects | 0 |
| External bug reports submitted | 0 |

## 13. Conclusion

Folio demonstrated successful functionality across the tested file and directory manipulation scenarios.

Independent filesystem verification confirmed expected file presence, directory structures and data integrity across the relevant operations.

Unexpected behaviour was investigated before assigning defect classifications. Host shortcut interference was isolated and resolved, while four scenarios were retained as inconclusive due to uncertainty regarding intended application behaviour.

The completed test cases provide a foundation for subsequent regression testing and test automation.

## 14. Follow-up Activities

- Review inconclusive scenarios if additional application requirements become available.
- Select high-value regression scenarios for automation.
- Investigate suitable desktop GUI automation tools.
- Develop reusable test data preparation and cleanup procedures.
- Automate filesystem and data integrity assertions.
- Execute selected regression tests against future Folio releases.

## 15. Related Documentation

- [Test Strategy](../docs/test-strategy.md)
- [Test Environment](../docs/test-environment.md)
- [Known Observations](../docs/known-observations.md)
- [Folio Navigation Exploratory Testing](EXP-001-folio-navigation.md)
- [Folio File Operations Test Cases](../test-cases/folio-file-operations.csv)