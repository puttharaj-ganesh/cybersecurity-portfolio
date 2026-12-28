# Windows Security Log Analysis

## Project Overview

This project focuses on analysing Windows Security Logs using Windows Event Viewer as part of practical SOC Analyst training.

## Tools Used

- Windows 11
- Windows Event Viewer

## Practical Tasks Completed

### 1. Accessing Windows Security Logs

- Opened Windows Event Viewer.
- Navigated to Windows Logs → Security.
- Viewed recorded security events.
- Identified important Windows Event IDs.

### 2. Successful Logon Investigation – Event ID 4624

- Filtered Windows Security logs using Event ID 4624.
- Examined successful authentication events.
- Identified Logon Type 5 (Service Logon).
- Understood how Windows services authenticate.

**Screenshot:**

![Event ID 4624 Logon Type 5](event-4624-logon-type-5.png)

### 3. Failed Logon Investigation – Event ID 4625

- Filtered Windows Security logs using Event ID 4625.
- Examined failed authentication events.
- Identified Logon Type 2 (Interactive Logon).
- Performed a controlled test by entering an incorrect password.
- Observed the resulting authentication failure event.

**Screenshot:**

![Event ID 4625 Logon Type 2](event-4625-logon-type-2.png)

### 4. Brute Force Login Investigation – Event ID 4625

- Filtered Windows Security logs to identify failed login events.
- Captured the filtered list of Event ID 4625 entries.
- Examined the General tab for authentication failure information.
- Inspected the Details tab for additional event fields.
- Collected evidence for further investigation of repeated failed logins.

**Screenshots:**

**Filtered Event ID 4625 List**

![Filtered Event ID 4625](event-4625-filtered-list.png)

**Event ID 4625 General Details**

![Event ID 4625 General Details](event-4625-general-details.png)

**Event ID 4625 Details Tab**

![Event ID 4625 Details Tab](event-4625-details-tab.png)

### 5. Account Lockout Investigation – Event ID 4740

- Filtered Windows Security logs using Event ID 4740.
- Checked for account lockout events.
- No account lockout events were found in the available Security logs.
- Understood the difference between a workstation lock (Win + L) and an account lockout.
- Learned that Event ID 4740 records account lockout activity.

### 6. Privileged Logon Investigation – Event ID 4672

- Investigated Event ID 4672 (Special Privileges Assigned to a New Logon).
- Learned why Windows records special privileges assigned to logon sessions.
- Examined account and privilege information.
- Understood that this event is not automatically suspicious.
- Learned how SOC analysts investigate privileged logon activity.

**Screenshot:**

![Event ID 4672 Privilege Correlation](Add%20Event%20ID%204672%20privilege%20correlation%20screenshot.png)

### 7. Windows Security Event Correlation – Event IDs 4624 and 4672

- Examined Event ID 4624 to identify a successful logon session.
- Examined Event ID 4672 to identify special privileges assigned to a logon session.
- Compared the New Logon ID from Event ID 4624 with the Subject Logon ID from Event ID 4672.
- Observed matching Logon IDs.
- Confirmed that both events were associated with the same logon session.
- Learned how SOC analysts correlate Windows Security events using Logon IDs.

**Screenshots:**

**Event ID 4624 – Logon Correlation**

![Event ID 4624 Correlation](event-4624-logon-correlation.png)

**Event ID 4672 – Privilege Correlation**

![Event ID 4672 Correlation](Add%20Event%20ID%204672%20privilege%20correlation%20screenshot.png)

## Key Learnings

- Difference between successful and failed logons.
- Windows Logon Types 2 and 5.
- How to filter Windows Security logs.
- How to investigate authentication failure events.
- How to identify account lockout events.
- Understanding privileged logon activity.
- How to correlate Windows Security events using Logon IDs.
- How to collect evidence for security investigations.

## Upcoming Tasks

- Detect suspicious login activity.
- Investigate unusual authentication patterns.
- Correlate multiple Windows Security events.
- Develop practical SOC investigation skills.

## Project Status

In Progress
