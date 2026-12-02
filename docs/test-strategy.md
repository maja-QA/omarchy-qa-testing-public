# Test Strategy — Omarchy QA Testing

## 1. Purpose

This document defines the testing approach for independently evaluating the quality of Omarchy across stable releases and release candidates.

The primary goal is to provide reliable, reproducible and actionable testing feedback to the open-source community.

## 2. Test Objectives

- Verify essential operating system functionality.
- Identify functional, usability and compatibility defects.
- Detect regressions introduced by new releases.
- Verify system upgrades and application migrations.
- Reproduce reported defects and validate fixes.
- Provide clear evidence to support testing findings.

## 3. System Under Test (SUT)

Omarchy, an Arch Linux-based operating system using Hyprland as its Wayland compositor.

### In Scope

- Installation and system startup
- System updates and release channel switching
- Desktop environment
- Window and workspace management
- Keyboard shortcuts
- Themes and appearance
- Application management
- Browser and web applications
- File management
- Notifications
- System settings

### Out of Scope

- Physical hardware compatibility testing
- Physical multi-monitor configurations
- Battery management
- Physical Bluetooth and Wi-Fi device compatibility
- Formal security penetration testing
- Hardware-level performance benchmarking

These areas are excluded from the current testing scope due to virtual environment limitations or the need for specialized testing resources.

## 4. Test Approach

| Testing Type | Purpose |
|---|---|
| Smoke testing | Verify critical system functionality before detailed testing. |
| Functional testing | Verify individual features against expected behaviour. |
| Regression testing | Identify unintended changes to existing functionality. |
| Confirmation testing | Verify that reported defects have been resolved. |
| Exploratory testing | Discover unexpected behaviour through structured exploration. |
| Upgrade testing | Verify successful migration between software versions. |
| Usability testing | Evaluate ease of use, readability and consistency. |

## 5. Test Design Techniques

The following techniques will be applied where appropriate:

- Equivalence partitioning
- Boundary value analysis
- Decision table testing
- State transition testing
- Error guessing
- Checklist-based testing
- Exploratory testing

## 6. Risk-Based Testing

Testing activities are prioritized according to the likelihood and impact of potential failures.

| Risk | Potential Impact | Priority |
|---|---|---|
| System fails to boot after an update | System becomes unusable | High |
| File operations cause data loss | Loss of user data | High |
| System update fails | System instability or incomplete upgrade | High |
| Applications fail to launch | Essential functionality unavailable | High |
| Keyboard shortcuts malfunction | Reduced productivity | Medium |
| Workspace management fails | Disrupted user workflow | Medium |
| Theme or icon inconsistencies | Reduced usability | Low to Medium |

## 7. Test Environment

Testing is performed inside a dedicated QEMU/KVM virtual machine hosted on Linux Mint.

Stable and release candidate snapshots are maintained to support version comparison and environment recovery.

Detailed specifications are documented in [Test Environment](test-environment.md).

## 8. Entry Criteria

- The target Omarchy build is available.
- The test environment is operational.
- The target version and release channel are documented.
- Relevant documentation or release notes are available.
- A recovery snapshot is available before potentially disruptive testing.

## 9. Exit Criteria

- Planned test cases have been executed or marked with an appropriate status.
- Critical functionality has been evaluated.
- Identified defects and observations have been documented.
- Test results and outstanding risks have been summarized.
- Testing limitations have been recorded.

Meeting the exit criteria does not guarantee that the software is defect-free.

## 10. Defect Management

Before reporting a defect:

1. Establish the expected behaviour.
2. Reproduce the observed failure.
3. Verify the affected software version.
4. Investigate possible environmental causes.
5. Search for existing reports.
6. Collect relevant screenshots or logs.
7. Document reproducible steps, expected results and actual results.
8. Report the issue through the appropriate community channel.

Unconfirmed findings are recorded as observations until sufficient evidence is available.

## 11. Test Deliverables

- Test strategy
- Test environment documentation
- Reusable test cases
- Test execution reports
- Exploratory testing charters
- Defect reports
- Sanitized screenshots and logs
- Known observations

## 12. Test Limitations

Testing is currently performed by a single independent tester within a virtualized environment.

Results are limited to the tested configurations, executed scenarios and available resources. Virtualization-specific behaviour may differ from physical hardware.

This strategy is maintained independently and does not represent the official Omarchy QA process.

## 13. Test Result Classification

| Status | Definition |
|---|---|
| Pass | The observed result satisfies the expected result. |
| Fail | The observed result does not satisfy the expected result. |
| Inconclusive | Available evidence is insufficient to determine whether the expected result has been satisfied. |
| Blocked | Test execution cannot proceed due to an unmet prerequisite or environmental issue. |
| Not Run | The test case has not yet been executed. |

A failed test does not automatically establish a confirmed software defect. Further investigation may be required to determine the cause of the failure.

## 14. Future Test Automation Strategy

Testing is currently performed manually, supported by terminal-based verification where appropriate.

Future automation activities will prioritize:

- Repetitive smoke and regression test scenarios.
- File system operations and data integrity verification.
- Automated test data preparation and cleanup.
- Application launch and system health checks.
- Selected graphical user interface interactions.
- Reusable and maintainable automated test scripts.

Automation tools will be evaluated according to their compatibility with the system under test, reliability and maintainability.

Manual exploratory and usability testing will continue alongside automated testing.

Automated test coverage will be introduced incrementally, prioritizing stable, repeatable and high-risk scenarios.