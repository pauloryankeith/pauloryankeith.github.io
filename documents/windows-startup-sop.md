# SOP-IT-001: Preliminary Checks for a Windows Startup Problem

**Document type:** Portfolio sample / beginner-friendly technical procedure  
**Intended audience:** A computer owner or beginner support learner  
**Scope:** Initial, non-destructive checks for a personal Windows computer that does not start normally  
**Important:** This procedure is not a substitute for an organization's approved IT process or a qualified technician's assessment.

## 1. Purpose

Provide a cautious and repeatable way to gather information and perform basic, non-destructive checks when a Windows computer has a startup problem.

## 2. Safety and data-protection warnings

- **Protect data first.** Do not reset Windows, reinstall the operating system, format a drive, delete partitions, or use disk-management commands until important files are backed up and the owner understands the data-loss risk.
- **Do not guess BIOS settings.** Record the current settings before considering a change. Do not randomly change Secure Boot, TPM, UEFI/Legacy mode, storage mode, or boot order.
- **Respect encryption.** If Windows asks for a BitLocker recovery key, stop and ask the device owner or authorized IT administrator for the key. Never attempt to bypass encryption.
- **Avoid repeated forced shutdowns.** Do not interrupt a firmware update, Windows update, or disk operation in progress.
- **Escalate when appropriate.** Stop if there are unusual noises, burning smells, liquid damage, signs of physical drive failure, business-critical data, or uncertainty about the next step.
- **Protect private information.** Do not share passwords, recovery keys, personal documents, or sensitive screenshots with online services or AI tools.

## 3. Information to record

Before changing anything, record:

- Device make/model, if known.
- Windows version, if known.
- Exact error message or displayed code.
- What happens when the computer is powered on.
- Recent changes, such as updates, new hardware, driver changes, or power interruption.
- Whether important data is backed up.

## 4. Preliminary checks

1. Confirm that the power source, power cable, monitor, and display cable are connected properly.
2. If it is a desktop, check that external cables are secure. Do not open the power supply unit.
3. Disconnect non-essential external accessories such as USB storage devices, docks, or printers. Keep only the peripherals needed to operate the computer.
4. Power on the computer and observe the exact behavior. Note whether the manufacturer logo, Windows logo, recovery screen, or an error message appears.
5. If Windows is actively installing an update or performing a firmware operation, do not interrupt it. Wait and follow the displayed instructions.

## 5. Use Windows recovery options only when available

If Windows Recovery Environment (WinRE) appears:

1. Record the displayed recovery message.
2. If a BitLocker recovery prompt appears, stop and obtain the recovery key from the authorized owner or administrator.
3. If the owner has confirmed important files are backed up, and the device is not managed by an organization, consider the built-in **Startup Repair** option from the recovery menu.
4. Follow the on-screen instructions. Do not select Reset this PC, reinstall Windows, or remove files as a first response.
5. If Startup Repair does not resolve the problem, record the result and escalate rather than repeatedly trying unrelated changes.

## 6. BIOS / UEFI observations

If the computer opens BIOS / UEFI setup:

1. Record the current date/time, detected storage devices, and boot-related settings that are visible.
2. Do not change multiple settings at once.
3. Do not change security, storage-controller, or boot-mode settings unless the correct configuration is known and the owner has authorized the change.
4. If the drive is not detected, or settings are unfamiliar, stop and seek qualified assistance.

## 7. Validation

If Windows starts normally after an authorized, non-destructive action:

- Confirm that the desktop loads and the computer remains responsive.
- Check whether the original symptom is still present.
- Record the action taken and the observed result.
- Ask the owner to confirm that expected files and applications remain available.

Do not claim the issue is permanently resolved based on a single successful boot if the symptom has not been monitored or verified.

## 8. Escalation criteria

Escalate to qualified support if:

- The storage device is not detected.
- Windows repeatedly returns to recovery or startup repair.
- There are signs of physical hardware failure.
- A BitLocker recovery key is required and unavailable.
- Data is important and no verified backup exists.
- The next suggested action could erase data or materially change firmware/storage configuration.

## 9. Service record template

| Field | Record |
|---|---|
| Date / time | |
| Device / model | |
| User-reported symptom | |
| Error message / code | |
| Recent changes | |
| Backup status confirmed? | |
| Checks performed | |
| Actions taken | |
| Result observed | |
| Escalated to / reason | |

---

**Portfolio note:** This SOP is a learning document prepared for the portfolio. It does not claim to be an official procedure used by an employer or an IT department.
