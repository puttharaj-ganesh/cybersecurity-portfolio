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

## Key Learnings

- Difference between successful and failed logons.
- Windows Logon Types 2 and 5.
- How to filter Windows Security logs.
- How to inspect authentication failure events.
- How to collect evidence for suspicious login investigations.
- Difference between workstation lock and account lockout.

## Upcoming Tasks

- Investigate Event ID 4672 (Special Privileges Assigned).
- Understand privileged account activity.
- Learn suspicious login detection and incident investigation.

## Project Status

In Progress
