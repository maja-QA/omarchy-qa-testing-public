# Known Observations — Omarchy QA Testing

## 1. Purpose

This document tracks unexpected system behaviour and diagnostic messages identified during testing that have not been classified as confirmed defects.

Observations are maintained across releases to support regression analysis, further investigation and defect classification.

## 2. Observation Summary

| ID | Description | Stable 4.5.0-3 | RC 4.6.0rc1-2 | Status |
|---|---|---|---|---|
| OBS-001 | Intel TDX not supported | Present | Present | Environment limitation |
| OBS-002 | Duplicate Fcitx5 D-Bus service name | Present | Present | Open — investigation required |
| OBS-003 | Login keyring failed to unlock | Present | Present | Open — investigation required |
| OBS-004 | File initially not visible in Folio | Not tested | Observed | Functional defect not confirmed |
| OBS-005 | Parent directory column hidden in narrow windows | Not tested | Observed | Potential usability issue |

## 3. Detailed Observations

### OBS-001 — Intel TDX Not Supported

**First observed:** 2026-11-26

**Affected versions:**
- 4.5.0-3 Stable
- 4.6.0rc1-2 RC

**Detection method:** System journal inspection following system startup.

**Observed message:**

    virt/tdx: TDX not supported by the host platform

**Analysis:**

The current virtualization environment does not provide Intel Trust Domain Extensions (TDX) support.

**Observed impact:**

No functional impact identified within the executed test scope.

**Classification:** Environment limitation.

**Status:** No further investigation currently required.

---

### OBS-002 — Duplicate Fcitx5 D-Bus Service Name

**First observed:** 2026-11-26

**Affected versions:**
- 4.5.0-3 Stable
- 4.6.0rc1-2 RC

**Detection method:** System journal inspection following system startup.

**Observed message:**

    Ignoring duplicate name 'org.fcitx.Fcitx5' in service file '/usr/share/dbus-1/services/org.fcitx.Fcitx5.service'

**Analysis:**

The D-Bus broker reports a duplicate service name associated with Fcitx5, an input method framework.

The root cause has not been established.

**Potential impact:**

Possible effects on input method functionality or multilingual keyboard input.

**Observed impact:**

No functional impact identified within the executed test scope.

Keyboard layout switching between US and Macedonian layouts and Cyrillic text input were successfully verified on 2026-12-02. Dedicated Fcitx5 input method testing has not yet been performed.

**Further investigation:**

- Perform dedicated Fcitx5 input method testing.
- Investigate existing GitHub issues.
- Determine whether the observation occurs outside the virtualized environment.

**Classification:** Unconfirmed observation.

**Status:** Open.

---

### OBS-003 — Login Keyring Failed to Unlock

**First observed:** 2026-11-26

**Affected versions:**
- 4.5.0-3 Stable
- 4.6.0rc1-2 RC

**Detection method:** System journal inspection following system startup.

**Observed message:**

    gkr-pam: couldn't unlock the login keyring.

**Analysis:**

The authentication component reports that the login keyring could not be unlocked.

The underlying cause has not been established.

**Potential impact:**

Applications relying on the login keyring may experience credential retrieval or storage issues.

**Observed impact:**

No functional impact identified within the executed test scope. Dedicated credential-storage testing has not yet been performed.

**Further investigation:**

- Investigate keyring behaviour after system startup.
- Verify credential storage using non-sensitive test data.
- Investigate existing GitHub issues.
- Determine whether the behaviour is related to the login configuration.

**Classification:** Unconfirmed observation.

**Status:** Open.

## 4. Detection Procedure

1. Start Omarchy.
2. Unlock the encrypted virtual disk.
3. Access the desktop environment.
4. Open the terminal.
5. Execute the following commands:

    systemctl --failed

    systemctl --user --failed

    journalctl -b -p err --no-pager

6. Record failed services and error-level journal messages.
7. Compare results against previously tested releases.

## 5. Cross-Version Analysis

| Verification | Stable 4.5.0-3 | RC 4.6.0rc1-2 |
|---|---|---|
| Failed system services | 0 | 0 |
| Failed user services | 0 | 0 |
| Distinct journal observations recorded | 3 | 3 |
| Confirmed defects associated with observations | 0 | 0 |

All three observations were present before and after the upgrade from Stable to RC.

No additional error-level journal messages were identified in the inspected output following the upgrade.

There is currently insufficient evidence to classify any of these observations as regressions introduced by Omarchy 4.6 RC1.

## 6. Observation Management

Observations may be reclassified as confirmed defects when sufficient evidence establishes:

- Reproducible unexpected behaviour.
- A deviation from expected functionality.
- An identifiable functional impact or requirement violation.
- Relevant environmental conditions.

Observations will be reviewed during subsequent release testing and updated when additional evidence becomes available.

## 7. Folio Exploratory Testing 2026-12-01

- **Environment:** Omarchy 4.6.0rc1-2
- **Application:** Folio 0.7.5-2
- **Related exploratory session:** EXP-001

### OBS-004 — File initially not visible in home directory

- **Description:** The file `folio-test.txt` was not initially visible in Folio while browsing the home directory.
- **Verification:** The file's existence was confirmed through the terminal. It was subsequently visible in Folio when the application occupied the full desktop width.
- **Actual impact:** Temporary difficulty locating an existing file through the graphical interface.
- **Status:** Functional defect not confirmed.
- **Follow-up:** Investigate whether window dimensions or display modes affect file visibility.

### OBS-005 — Parent directory column hidden in narrow windows

- **Description:** In column view, reducing the available window width can hide the parent directory column while displaying the contents of a selected directory.
- **Verification:** When navigating to `/`, the narrow application window displayed the contents of the selected `bin` directory. Increasing the window width revealed both the root directory contents and the selected directory contents.
- **Actual impact:** Potential confusion regarding which directory contents are currently displayed.
- **Status:** Potential usability issue; intended behaviour not established.
- **Follow-up:** Investigate column-view behaviour across different window dimensions and verify the intended design.

### Summary

Two observations were recorded during exploratory navigation testing. None has been classified as a confirmed software defect. Further investigation may be required before external reporting.