# Windows Security Log Analysis

## Project Overview

This project focuses on analysing Windows Security Logs using Windows Event Viewer as part of practical SOC Analyst training.

The objective is to understand Windows authentication events, investigate login activity, identify privileged logons, monitor account management activities, investigate process creation, analyse security group membership changes, and correlate security events.

This project demonstrates practical Windows security monitoring and investigation techniques used by entry-level Security Operations Centre (SOC) Analysts.

## Tools Used

- Windows 11
- Windows Event Viewer
- Windows PowerShell
- Windows Security Auditing
- GitHub

## Practical Investigations Completed

### 1. Accessing Windows Security Logs

- Opened Windows Event Viewer.
- Navigated to Windows Logs → Security.
- Viewed recorded security events.
- Identified important Windows Security Event IDs.
- Understood how Windows records security-related activities.

**Screenshot:**
- `event-viewer-security.png`

### 2. Successful Logon Investigation — Event ID 4624

- Filtered Windows Security logs using Event ID 4624.
- Examined successful authentication events.
- Identified Logon Type 5 (Service Logon).
- Understood how Windows services authenticate.
- Learned how successful logon events help analysts investigate account activity.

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
- Learned how failed authentication events can help identify suspicious login activity.

**Screenshots:**
- `event-id-4625.png`
- `event-4625-filtered-list.png`
- `event-4625-general-details.png`
- `event-4625-details-tab.png`
- `event-4625-logon-type-2.png`

### 4. Repeated Failed Login Investigation — Event ID 4625

- Examined multiple Event ID 4625 entries.
- Investigated repeated authentication failures.
- Learned that repeated failed logins may indicate password guessing or brute-force activity.
- Understood that additional evidence is required before confirming an attack.
- Learned the importance of examining account names, timestamps, and source information.

### 5. Account Lockout Investigation — Event ID 4740

- Filtered Windows Security logs using Event ID 4740.
- Checked for account lockout events.
- No account lockout events were found in the available Security logs.
- Understood the difference between a workstation lock (Win + L) and an account lockout.
- Learned why account lockout events are useful during authentication investigations.

**Investigation Result:** No matching events found in the available logs.

### 6. Privileged Logon Investigation — Event ID 4672

- Investigated Event ID 4672 (Special Privileges Assigned to a New Logon).
- Examined account and privilege information.
- Understood why Windows assigns special privileges to certain logon sessions.
- Learned that this event is not automatically suspicious.
- Understood why privileged logon activity should be monitored.

**Screenshot:**
- `Add Event ID 4672 privilege correlation screenshot.png`

### 7. Windows Security Event Correlation — Event IDs 4624 and 4672

- Examined Event ID 4624 to identify a successful logon session.
- Examined Event ID 4672 to identify special privileges assigned to a logon session.
- Compared the New Logon ID from Event ID 4624 with the Subject Logon ID from Event ID 4672.
- Observed matching Logon IDs.
- Confirmed that both events were associated with the same logon session.
- Learned how SOC analysts correlate Windows Security events using Logon IDs.

**Screenshot:**
- `event-4624-logon-correlation.png`

### 8. Process Creation Investigation — Event ID 4688

- Learned that Event ID 4688 records process creation activity.
- Enabled successful Process Creation auditing using Windows PowerShell.
- Used PowerShell to configure the audit policy.
- Started Notepad to generate a test process creation event.
- Investigated the resulting event in Windows Event Viewer.
- Learned how SOC analysts monitor program execution and investigate potentially suspicious processes.

**Screenshot:**
- `event-id-4688-process-creation.png`

### 9. User Account Creation Investigation — Event ID 4720

- Investigated Event ID 4720 (A User Account Was Created).
- Created a temporary local Windows test account using PowerShell.
- Examined the account creation event.
- Learned how to identify who created a Windows user account.
- Understood why unexpected account creation should be investigated.

**Screenshot:**
- `event-id-4720-account-creation.png`

### 10. User Account Disabled Investigation — Event ID 4725

- Investigated Event ID 4725 (A User Account Was Disabled).
- Disabled the temporary test account using PowerShell.
- Examined the account disablement event.
- Learned how SOC analysts monitor account status changes.
- Understood why unauthorised account disabling can affect business operations.

**Screenshot:**
- `event-id-4725-account-disabled.png`

### 11. User Account Deleted Investigation — Event ID 4726

- Investigated Event ID 4726 (A User Account Was Deleted).
- Deleted the temporary test account using PowerShell.
- Examined the account deletion event.
- Learned how to investigate user account deletion activity.
- Understood the importance of monitoring unexpected account removal.

**Screenshot:**
- `event-id-4726-account-deleted.png`

### 12. Security Log Clearing Investigation — Event ID 1102

- Searched Windows Security logs for Event ID 1102.
- No Event ID 1102 events were found in the available Security logs.
- Learned that this event records when the Windows Security audit log is cleared.
- Understood why unexpected security log clearing can be an important investigation indicator.
- Learned that clearing audit logs may be associated with attempts to hide activity.

**Investigation Result:** No matching events found in the available logs.

### 13. Explicit Credential Logon Investigation — Event ID 4648

- Investigated Event ID 4648 (A Logon Was Attempted Using Explicit Credentials).
- Examined the Windows Security event details.
- Learned how Windows records authentication attempts using explicitly supplied credentials.
- Understood why SOC analysts investigate unusual credential usage.
- Learned that explicit credential usage is not automatically malicious and requires context.

**Screenshot:**
- `event-id-4648-explicit-credentials.png`

### 14. Logoff Investigation — Event ID 4634

- Investigated Event ID 4634 (An Account Was Logged Off).
- Examined logon session information.
- Identified account and Logon ID details.
- Learned how logoff events can be correlated with successful logon events using Logon IDs.
- Understood how logoff records help reconstruct account activity.

**Screenshot:**
- `event-id-4634-logoff-investigation.png`

### 15. User Account Enabled Investigation — Event ID 4722

- Investigated Event ID 4722 (A User Account Was Enabled).
- Used a temporary local Windows test account for the practical exercise.
- Enabled the previously disabled test account using PowerShell.
- Examined the account enablement event.
- Learned how SOC analysts monitor account status changes.

**Screenshot:**
- `event-id-4722-account-enabled.png`

### 16. Global Security Group Membership Investigation — Event ID 4728

- Investigated Event ID 4728 (A Member Was Added to a Security-Enabled Global Group).
- Examined the event and its group membership information.
- Learned why unauthorised additions to privileged security groups can create security risks.
- Understood the importance of identifying the account performing the action, the added member, and the target group.

**Screenshot:**
- `event-id-4728-global-group-member-added.png`

### 17. Local Security Group Membership Investigation — Event ID 4732

- Investigated Event ID 4732 (A Member Was Added to a Security-Enabled Local Group).
- Enabled successful Security Group Management auditing.
- Created a temporary local Windows test account and a temporary local security group.
- Added the test account to the temporary group.
- Examined the resulting Event ID 4732.
- Identified the account performing the action, the added member, and the target group.
- Learned why unauthorised local group membership changes can create security risks.
- Removed the temporary test account and group after completing the investigation.

**Screenshot:**
- `event-id-4732-local-group-member-added.png`

### 18. Final Authentication Investigation — Event IDs 4625 and 4624

**Investigation Scenario:**

A failed login attempt is followed by a successful login. A SOC Analyst must examine both events to understand the authentication activity.

**Investigation Steps:**

- Generated a controlled failed login attempt by entering an incorrect password.
- Investigated the resulting Event ID 4625.
- Examined the failed authentication information.
- Successfully logged in using the correct account credentials.
- Investigated the subsequent Event ID 4624.
- Compared account information and event timestamps.
- Practised examining failed and successful authentication events together.
- Learned that a failed login followed by a successful login does not automatically indicate malicious activity.
- Understood the importance of additional context before classifying an incident as suspicious.

**Screenshots:**
- `final-investigation-event-4625-failed-login.png`
- `final-investigation-event-4624-successful-login.png`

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
| 4722 | User Account Enabled |
| 4725 | User Account Disabled |
| 4726 | User Account Deleted |
| 4728 | Member Added to Global Security Group |
| 4732 | Member Added to Local Security Group |
| 4740 | User Account Locked Out |
| 1102 | Security Audit Log Cleared |

## Key Learnings

Through this project, I gained practical understanding of:

- Navigating and analysing Windows Security Logs.
- Filtering security events using Event IDs.
- Investigating successful and failed authentication.
- Understanding Windows Logon Types.
- Identifying repeated failed login attempts.
- Understanding account lockout events.
- Investigating privileged logon activity.
- Correlating Windows Security events using Logon IDs.
- Monitoring process creation activity.
- Investigating user account creation, enablement, disablement, and deletion.
- Investigating explicit credential usage.
- Understanding local and global security group membership changes.
- Understanding security log clearing events.
- Using PowerShell for basic Windows security administration.
- Enabling Windows security auditing policies.
- Collecting and documenting investigation evidence.
- Analysing authentication activity using multiple related events.
- Understanding why security events must be interpreted in context.

## Project Outcome

- Completed 18 practical Windows Security Log investigation topics.
- Investigated important Windows Security Event IDs.
- Performed controlled authentication and account management tests.
- Practised Windows Security event correlation.
- Used Windows Event Viewer and PowerShell for practical investigations.
- Captured and documented investigation screenshots.
- Cleaned up temporary lab accounts and groups.
- Documented the investigation process in GitHub.

## Project Status

**Completed**

This project is part of my hands-on preparation for an entry-level SOC Analyst role. It demonstrates practical learning in Windows Security Log analysis, authentication monitoring, account management investigation, process monitoring, and event correlation.

## Next Learning Project

**SOC Monitoring and Threat Detection Using Splunk**

Planned topics:

- Installing and configuring Splunk.
- Importing and analysing Windows Security logs.
- Learning Splunk Search Processing Language (SPL).
- Detecting repeated failed login attempts.
- Investigating suspicious authentication activity.
- Creating security alerts.
- Building SOC monitoring dashboards.
- Preparing incident investigation reports.
