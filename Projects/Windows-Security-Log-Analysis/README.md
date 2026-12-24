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

## Key Learnings
- Difference between successful and failed logons.
- Understanding Windows Logon Types.
- Logon Type 2 – Interactive.
- Logon Type 5 – Service.
- Importance of investigating authentication events.

## Upcoming Tasks
- Investigate repeated failed login attempts.
- Understand Event ID 4740 (Account Lockout).
- Investigate Event ID 4672 (Special Privileges Assigned).
- Learn basic suspicious login detection.

## Project Status
In Progress
