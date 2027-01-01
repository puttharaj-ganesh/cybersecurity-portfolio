# Windows Security Log Analysis

## Project Overview

This project focuses on analysing Windows Security Logs using Windows Event Viewer as part of practical SOC Analyst training.

The objective is to understand Windows authentication events, investigate login activity, identify privileged logons, monitor account management activities, investigate process creation, and correlate security events.

## Tools Used

- Windows 11
- Windows Event Viewer
- Windows PowerShell
- Windows Security Audit Policy
- GitHub

## Practical Investigations Completed

### 1. Accessing Windows Security Logs

- Opened Windows Event Viewer.
- Navigated to Windows Logs → Security.
- Viewed recorded security events.
- Identified important Windows Security Event IDs.

**Screenshot:** `event-viewer-security.png`

### 2. Successful Logon Investigation — Event ID 4624

- Filtered Windows Security logs using Event ID 4624.
- Examined successful authentication events.
- Identified Logon Type 5 (Service Logon).
- Understood how Windows services authenticate.

**Screenshots:**
- `event-id-4624.png`
- `event-4624-logon-type-5.png`

### 3. Failed Logon Investigation — Event ID 4625

- Filtered Windows Security logs using Event ID 4625.
- Examined failed authentication events.
- Identified Logon Type 2 (Interactive Logon).
- Performed a controlled test by entering an incorrect password.
- Observed the resulting authentication failure event.
- Examined failure information in the General and Details tabs.

**Screenshots:**
- `event-id-4625.png`
- `event-4625-filtered-list.png`
- `event-4625-general-details.png`
- `event-4625-details-tab.png`
- `event-4625-logon-type-2.png`

### 4. Repeated Failed Login Investigation

- Examined multiple Event ID 4625 entries.
- Investigated repeated authentication failures.
- Learned that repeated failed logins may indicate password guessing or brute-force activity.
- Understood that further investigation is required before confirming an attack.

### 5. Account Lockout Investigation — Event ID 4740

- Filtered Windows Security logs using Event ID 4740.
- Checked for account lockout events.
- No account lockout events were found in the available Security logs.
- Understood the difference between a workstation lock (Win + L) and an account lockout.

### 6. Privileged Logon Investigation — Event ID 4672

- Investigated Event ID 4672 (Special Privileges Assigned to a New Logon).
- Examined account and privilege information.
- Understood why Windows assigns special privileges to certain logon sessions.
- Learned that this event is not automatically suspicious.

**Screenshot:** `Add Event ID 4672 privilege correlation screenshot.png`

### 7. Windows Security Event Correlation — Event IDs 4624 and 4672

- Examined Event ID 4624 to identify a successful logon session.
- Examined Event ID 4672 to identify special privileges assigned to a logon session.
- Compared the New Logon ID from Event ID 4624 with the Subject Logon ID from Event ID 4672.
- Observed matching Logon IDs.
- Confirmed that both events were associated with the same logon session.
- Learned how SOC analysts correlate Windows Security events using Logon IDs.

**Screenshots:**
- `event-4624-logon-correlation.png`

### 8. Process Creation Investigation — Event ID 4688

- Learned that Event ID 4688 records process creation activity.
- Enabled successful Process Creation auditing using Windows PowerShell.
- Used the Audit Policy command to enable process creation auditing.
- Started Notepad to generate a test process creation event.
- Investigated the resulting process creation event in Windows Event Viewer.
- Learned how SOC analysts monitor program execution.

**Screenshot:** `event-id-4688-process-creation.png`

### 9. User Account Creation Investigation — Event ID 4720

- Investigated Event ID 4720 (A User Account Was Created).
- Created a temporary local Windows test account using PowerShell.
- Examined the account creation event.
- Learned how to identify who created a Windows user account.

**Screenshot:** `event-id-4720-account-creation.png`

### 10. User Account Disabled Investigation — Event ID 4725

- Investigated Event ID 4725 (A User Account Was Disabled).
- Disabled the temporary test account using PowerShell.
- Examined the account disablement event.
- Learned how SOC analysts monitor account status changes.

**Screenshot:** `event-id-4725-account-disabled.png`

### 11. User Account Deleted Investigation — Event ID 4726

- Investigated Event ID 4726 (A User Account Was Deleted).
- Deleted the temporary test account using PowerShell.
- Examined the account deletion event.
- Learned how to investigate user account deletion activity.

**Screenshot:** `event-id-4726-account-deleted.png`

### 12. Security Log Clearing Investigation — Event ID 1102

- Searched Windows Security logs for Event ID 1102.
- No Event ID 1102 events were found in the available Security logs.
- Learned that this event records when the Windows Security audit log is cleared.
- Understood why unexpected security log clearing can be an important investigation indicator.

**Investigation Result:** No matching events found.

## Important Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4624 | Successful Logon |
| 4625 | Failed Logon |
| 4634 | Logoff |
| 4648 | Logon Using Explicit Credentials |
| 4672 | Special Privileges Assigned |
| 4688 | Process Creation |
| 4720 | User Account Created |
| 4725 | User Account Disabled |
| 4726 | User Account Deleted |
| 4740 | User Account Locked Out |
| 1102 | Security Audit Log Cleared |

## Key Learnings

- Understanding Windows Security Logs.
- Filtering events using Event IDs.
- Investigating successful and failed authentication.
- Understanding Windows Logon Types.
- Identifying repeated failed login attempts.
- Understanding account lockout events.
- Investigating privileged logon activity.
- Correlating Windows Security events using Logon IDs.
- Monitoring process creation activity.
- Investigating user account creation, disablement, and deletion.
- Understanding security log clearing events.
- Using PowerShell to perform basic Windows security administration.
- Collecting and documenting evidence for SOC investigations.

## Upcoming Tasks

- Investigate explicit credential usage (Event ID 4648).
- Investigate additional Windows authentication events.
- Perform more advanced event correlation.
- Begin SIEM-based log analysis using Splunk.
- Develop practical detection and investigation skills.

## Project Status

**In Progress**

This project is part of my hands-on preparation for an entry-level SOC Analyst role.
