# EXP-001 — Folio Navigation Exploratory Testing

## 1. Session Information

| Attribute | Details |
|---|---|
| Session ID | EXP-001 |
| Date | 2026-12-01 |
| Testing type | Manual exploratory testing |
| Application | Folio |
| Application package version | 0.7.5-2 |
| Operating system | Omarchy 4.6.0rc1-2 |
| Kernel | 7.3.6-1-omarchy |
| Window manager | Hyprland 0.57.2 |
| Environment | QEMU/KVM virtual machine |
| Session status | Navigation exploration completed; follow-up required |

## 2. Test Charter

Explore Folio's navigation functionality to identify functional defects, usability issues and potential regression risks associated with directory navigation, path resolution, keyboard shortcuts and display modes.

## 3. Testing Objectives

- Verify successful application launch.
- Explore navigation between directories.
- Verify relative and absolute path handling.
- Evaluate navigation using keyboard shortcuts.
- Verify the visibility of existing files and directories.
- Compare list, grid and column display modes.
- Evaluate application behaviour at different window dimensions.
- Identify potential defects and candidates for structured regression testing.

## 4. Test Environment and Preconditions

- Omarchy RC installed and operational.
- Folio installed and accessible.
- Virtual machine baseline snapshot available.
- Terminal available for independent filesystem verification.
- No system updates performed during the exploratory session.
- Disposable test file created in the user's home directory.

Test file creation:

```bash
touch ~/folio-test.txt
```

Filesystem verification:

```bash
ls -la ~
```

## 5. Testing Approach

Manual exploratory testing was performed by interacting with Folio through its graphical interface and comparing application behaviour against filesystem information obtained through the terminal.

The following techniques and activities were applied:

- Exploratory testing.
- Positive and negative testing.
- Retesting of unexpected behaviour.
- Comparison across display modes.
- Variation of window dimensions.
- Independent filesystem verification.

Structured navigation test cases were derived retrospectively from the exploratory testing activities.

## 6. Areas Explored

| Area | Activities |
|---|---|
| Application launch | Launch through terminal and application launcher |
| Directory navigation | Navigation using sidebar directory shortcuts |
| Home navigation | Investigation of the home directory shortcut |
| Path resolution | Navigation using absolute and relative paths |
| File visibility | Verification of existing files against terminal output |
| Hidden files | Enabling hidden file visibility |
| List view | Verification of directory contents |
| Grid view | Verification of directory contents |
| Column view | Parent and selected directory representation |
| Window resizing | Comparison between narrow and full-width application windows |

## 7. Findings

### OBS-004 — File initially not visible in home directory

An existing test file was initially not visible in Folio. Its existence was independently verified through the terminal.

The file was subsequently visible when Folio occupied the full desktop width.

**Conclusion:** A functional defect has not been established.

### OBS-005 — Parent directory column hidden in narrow windows

When using column view, the available window width affected the visibility of the parent directory column.

Increasing the window width revealed both the parent directory contents and the contents of the selected directory.

Filesystem verification confirmed that the displayed directory contents existed and corresponded to the selected directory.

**Conclusion:** Potential usability issue requiring further investigation of the intended design.

## 8. Test Limitations

- Testing was conducted in a virtual machine rather than on physical Omarchy hardware.
- Testing was limited to a single application version and environment.
- The complete navigation test suite was not executed as a predefined regression suite.
- No automated GUI testing was performed.
- Screenshot evidence for the recorded observations was not retained.
- Intended column-view behaviour requires further verification.

## 9. Session Summary

| Metric | Result |
|---|---:|
| Structured navigation test cases | 16 |
| Passed | 15 |
| Failed | 0 |
| Not Run | 0 |
| Inconclusive | 1 |
| Observations recorded | 2 |
| Confirmed software defects | 0 |
| External bug reports submitted | 0 |

## 10. Follow-up Activities

- Investigate file visibility across different window dimensions.
- Verify intended column-view behaviour.
- Conduct exploratory testing of file and folder operations.
- Identify suitable candidates for future automated regression testing.

## 11. Related Documentation

- [Test Strategy](../docs/test-strategy.md)
- [Test Environment](../docs/test-environment.md)
- [Known Observations](../docs/known-observations.md)
- [Folio Navigation Test Cases](../test-cases/folio-navigation.csv)
