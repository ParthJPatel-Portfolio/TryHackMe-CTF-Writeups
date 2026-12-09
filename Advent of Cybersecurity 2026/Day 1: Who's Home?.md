# 🎄 TryHackMe Advent of Cyber 2026 – Day 1: Who's Home?

![Platform](https://img.shields.io/badge/Platform-TryHackMe-212C42?logo=tryhackme&logoColor=white)
![Event](https://img.shields.io/badge/Event-Advent%20of%20Cyber%202026-C11111)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen)
![Category](https://img.shields.io/badge/Category-Windows%20Security-0078D6?logo=windows&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

| | |
|---|---|
| **Platform** | TryHackMe |
| **Event** | Advent of Cyber 2026 |
| **Room** | [Who's Home?](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91) |
| **Difficulty** | Easy |
| **Category** | Windows Security / User Account Investigation |
| **Status** | Completed ✅ |

## Table of Contents

1. [Overview](#1-overview)
2. [Investigation Environment](#2-investigation-environment)
3. [Investigation Walkthrough](#3-investigation-walkthrough)
4. [Key Findings](#4-key-findings)
5. [Key Concepts Learned](#5-key-concepts-learned)
6. [Security Takeaways](#6-security-takeaways)
7. [Conclusion](#7-conclusion)

---

## 1. Overview

The first day of TryHackMe's Advent of Cyber 2026 focuses on Windows user account management and identifying unauthorized access to a workstation.

In this scenario, McSkidy detects unexpected activity on a workstation in Wareville after most of the town's employees have left. The objective is to investigate local user accounts, review administrator privileges, analyze Windows Security Event Logs, and correlate the findings with available workstation records to identify an unauthorized user.

The investigation concludes by disabling the suspicious account to prevent further access.

### Learning Objectives

- Understand the role of operating systems in managing hardware, software, and user access.
- Differentiate between standard user and administrator accounts.
- Enumerate local Windows user accounts and groups.
- Investigate account creation and successful logon events.
- Analyze Windows Security Event Logs using Event Viewer.
- Correlate authentication activity with supporting evidence.
- Identify and disable an unauthorized user account.

---

## 2. Investigation Environment

The challenge provides a simulated Windows workstation running the ElfOS environment.

| Tool | Purpose |
|---|---|
| Local Users and Groups | Enumerate accounts and review group membership |
| Event Viewer | Investigate Windows Security logs |
| Windows Security Logs | Analyze account creation and authentication activity |
| Notice Board and Mail | Verify legitimate user activity and supporting evidence |

---

## 3. Investigation Walkthrough

### Step 1: Understanding Windows User Accounts

An operating system acts as an intermediary between computer hardware, applications, and users. It manages system resources and provides mechanisms for authentication and access control.

Windows uses different types of accounts to manage access:

- **Standard Users:** Have limited permissions and can perform routine activities.
- **Administrators:** Have elevated privileges to make system-wide changes.
- **Guest Accounts:** Provide limited access to users who do not require a regular account.
- **Service Accounts:** Used by applications and background services to perform automated tasks.

Understanding these account types is important when investigating unauthorized access and privilege misuse.

### Step 2: Enumerating Local User Accounts

I opened **Local Users and Groups** and navigated to the Users directory to review the accounts configured on the workstation.

Accounts identified:

- `Administrator`
- `betti_user`
- `buzz`
- `Guest`
- `holly`
- `McSkidy_Admin`
- `svc_backup`
- `vihari`

The next step was to determine which accounts had elevated privileges and whether any required further investigation.

### Step 3: Reviewing Administrator Group Membership

Navigated to:

```text
Local Users and Groups → Groups → Administrators
```

The Administrators group contained:

- `Administrator`
- `betti_user`
- `McSkidy_Admin`
- `vihari`

> **Finding:** The `betti_user` account had administrative privileges.

An unfamiliar account with elevated permissions deserves further investigation because unauthorized administrative access can allow an attacker to make significant system changes. However, group membership alone does not establish malicious activity, so additional evidence is required.

### Step 4: Investigating Account Creation Events

Opened **Event Viewer** and navigated to:

```text
Windows Logs → Security
```

To identify newly created accounts, I filtered the Security log using **Event ID 4720 – A user account was created**. This event shows the newly created account and the account responsible for creating it.

The `betti_user` account was identified as newly created, giving an important lead on when and how it was introduced to the workstation.

### Step 5: Investigating Successful Logons

Next, I investigated successful authentication activity using **Event ID 4624 – An account was successfully logged on**, filtering for the period when the workstation was expected to be unattended.

Accounts highlighted:

- `betti_user`
- `svc_backup`
- `vihari`

I compared their login activity with the available workstation records.

**Observations:**

- `svc_backup`: activity consistent with its scheduled backup responsibilities.
- `vihari`: had a legitimate explanation for accessing the workstation.
- `betti_user`: suspicious remote login activity requiring further investigation.

This showed why authentication events should be correlated with other evidence rather than treated as suspicious in isolation.

### Step 6: Correlating Evidence with Notice Board and Mail

To distinguish legitimate users from unauthorized accounts, I reviewed the Notice Board and Mail applications on the workstation.

- **Employee of the Month:** Vihari
- **New Intern:** Buzz

These details established legitimate reasons for certain accounts to exist and access the workstation.

After comparing the account list, administrator group membership, account creation records, successful logons, and supporting information, `betti_user` was identified as the unauthorized account.

### Step 7: Disabling the Unauthorized Account

Returned to:

```text
Local Users and Groups → Users
```

Then:

1. Double-clicked the `betti_user` account.
2. Opened the **General** tab.
3. Selected **Account is disabled**.
4. Clicked **Apply**.

The account was disabled, preventing future logins.

**Result:** The challenge confirmed the unauthorized account had been locked out and provided the completion flag.

---

## 4. Key Findings

| Investigation Area | Finding |
|---|---|
| Suspicious account | `betti_user` |
| Associated name | Betti Dangs |
| Account privileges | Administrator |
| Account creation event | Event ID 4720 |
| Successful logon event | Event ID 4624 |
| Legitimate service activity | `svc_backup` |
| Remediation | Disabled `betti_user` |


## 5. Key Concepts Learned

| Concept | Description |
|---|---|
| User Enumeration | Identifying accounts configured on a Windows system |
| Privilege Management | Reviewing administrative group membership and elevated permissions |
| Event ID 4720 | Identifying newly created user accounts |
| Event ID 4624 | Investigating successful authentication events |
| Event Log Analysis | Filtering and correlating security events to identify suspicious activity |
| Account Investigation | Comparing account activity with legitimate user behaviour |
| Incident Response | Disabling an unauthorized account to prevent further access |

### Important Windows Event IDs

| Event ID | Description |
|---|---|
| 4720 | A user account was created |
| 4624 | An account was successfully logged on |

---

## 6. Security Takeaways

1. **Monitor account creation:** Review newly created accounts to ensure they were authorized.
2. **Audit administrative privileges:** Unexpected Administrators group membership can indicate privilege misuse.
3. **Monitor authentication activity:** Unusual login times and remote logons are valuable investigative leads.
4. **Correlate multiple sources:** Event logs, account information, and supporting records give a more complete picture than individual events.
5. **Disable suspicious accounts:** Disabling an account prevents further authentication while preserving the record for additional investigation.

---

## 7. Conclusion

This challenge provided practical exposure to Windows user account management and basic security event investigation.

The most valuable takeaway was learning to connect account creation events, administrator privileges, and successful login activity to identify suspicious behaviour. It also reinforced the importance of validating security alerts against legitimate business activity before taking action.

These fundamentals apply directly to Security Operations Centre (SOC) workflows, particularly user activity monitoring, alert triage, and incident investigation.

**Room Status: Completed ✅**

[View the TryHackMe Room](https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91)
