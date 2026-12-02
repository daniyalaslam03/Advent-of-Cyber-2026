# Day 1 – Who's Home?

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Room date:** 1 December 2026  
**Documented:** 2 December 2026  
**Difficulty:** Beginner  
**Room duration:** Approximately 30 minutes  
**Status:** Completed

## 1. Room Overview

Day 1 focused on Windows user accounts, account privileges, Windows Event Viewer, and identifying suspicious users.

In the scenario, McSkidy investigates the Wareville Workstation after noticing possible activity while the town is supposed to be empty. The task is to identify an account that should not be present and disable it.

The investigation uses Local Users and Groups and Event Viewer to review accounts, administrator membership, account creation, and successful logins.

## 2. Learning Objectives

The room introduced or reinforced how to:

- Understand why operating systems manage user accounts.
- Distinguish standard users from administrators.
- Review local accounts and group membership.
- Use Event Viewer to investigate account creation and logon activity.
- Identify a suspicious account and disable it.

## 3. What I Already Knew

### Windows user accounts

I was already familiar with Windows user accounts because I regularly manage multiple accounts across my laptop and PC. I currently use three accounts across these devices.

I already understood that different user accounts provide separate user environments and can have different permissions.

### Administrator and standard-user privileges

I was also familiar with the difference between administrator and standard-user accounts:

- **Administrator:** Has elevated permissions and can make system-wide changes, manage accounts, install software, and change system settings.
- **Standard user:** Has more limited permissions and generally needs authorization to make administrative changes.

The room reinforced why it is useful to avoid using an administrator account for everyday activity.

## 4. Real-World Connection: Infostealer Incident and Account Isolation

This room connected with a security incident I experienced recently: my Gmail accounts were compromised by an infostealer.

After discovering the compromise, I took several steps to secure the accounts:

- Changed the account passwords.
- Logged out of active sessions on other devices.
- Isolated the accounts.
- Continued using the accounts I still needed through a separate Windows standard-user account without administrator privileges.

My intention was to reduce the potential impact if another compromise happened.

Using a standard Windows account can limit the privileges available to malware running under that account. However, it does **not** prevent malware from accessing information available to that user. For example, malware may still be able to access browser data, session cookies, or credentials available within that account.

This made the room's discussion of account separation and least privilege more meaningful to me.

**My takeaway:** Protecting an account is not only about changing its password. It is also important to limit access and privileges, secure active sessions, and reduce the damage that could happen if an account or device is compromised.

## 5. What Was New to Me: Windows Event Viewer

The biggest new thing I learned in this room was **Windows Event Viewer**.

I had used Windows for a long time, but I had not previously focused on Event Viewer or explored its security logs in depth.

I learned that Windows records significant system and security activities as events. These logs can help an investigator understand what happened and when it happened.

Event Viewer does not necessarily record every action on a computer. The events available depend on Windows logging and auditing configuration.

### Important Event IDs from the room

| Event ID | Meaning | Why it matters |
|---|---|---|
| `4720` | A user account was created | Helps identify newly created accounts |
| `4624` | An account successfully logged in | Helps identify successful logon activity |

These two event IDs were central to the practical investigation.

## 6. Investigation Methodology

### Step 1 – Identify existing accounts

Opened **Local Users and Groups** and inspected the **Users** folder to see which accounts existed on the workstation.

### Step 2 – Identify administrators

Opened **Groups**, then **Administrators**, to inspect which accounts had elevated privileges.

### Step 3 – Investigate account creation

Opened **Event Viewer**, selected the **Security** log, and filtered the log for Event ID `4720`.

The account-creation events helped identify accounts that had been created. The event details also showed information about who created the account.

### Step 4 – Investigate successful logins

Filtered the Security log for Event ID `4624`.

The room specified that Wareville emptied at **18:00 on 30 November 2026**, and McSkidy logged in at **08:00 on 1 December 2026**. Successful logins during that interval needed investigation.

The lab displayed dates in day/month format, so `01/12/2026` meant 1 December 2026.

### Step 5 – Check the suspects' alibis

Compared the accounts identified in the creation and logon events with information on the workstation's **Notice Board** and **Mail**.

The aim was to find a legitimate explanation for each account's activity. The account without an explanation was the unwanted guest.

### Step 6 – Disable the suspicious account

Returned to **Local Users and Groups**, opened the suspicious account's properties, selected **Account is disabled** on the General tab, and applied the change.

Disabling an account prevents it from being used to sign in while preserving the account, unlike deleting it.

## 7. Room Answers

| Question | Answer |
|---|---|
| Who is the Employee of the Month? | **Vihari** |
| Who is the new intern? | **Buzz** |
| What flag appeared after disabling the imposter's account? | **Not recorded yet — add the exact flag from the lab** |

> I have intentionally left the flag as a placeholder rather than guessing it. Add the exact value shown by the TryHackMe workstation after the correct account is disabled.

## 8. Key Takeaways

1. Windows user accounts and groups determine who can access a system and what they can do.
2. Administrator privileges should be limited to accounts and tasks that genuinely need them.
3. A standard-user account can reduce the impact of some compromises, but it is not a complete malware defence.
4. Event Viewer provides useful historical information for investigating system and security activity.
5. Event ID `4720` records user account creation.
6. Event ID `4624` records successful logons.
7. Investigators should correlate log evidence with other available information before deciding that an account is malicious.
8. Disabling a suspicious account is one way to contain unauthorized access.

## 9. Personal Reflection

Some parts of this room were familiar to me. I already knew how Windows user accounts work, how administrator and standard-user privileges differ, and why using separate accounts can be useful.

The biggest new discovery for me was Windows Event Viewer. I had never paid much attention to it before this room. I now understand that its logs can provide evidence about important security events, including account creation and successful logins.

My recent experience with an infostealer also helped me connect the room to real-world security. The ideas of account isolation and limiting privileges are more meaningful when I consider how a compromise can affect accounts and devices.

**My biggest lesson from Day 1:**

> A cybersecurity analyst should not only look at the current state of a system. They should investigate its history to understand what happened, when it happened, and which account was involved.

## 10. What I Want to Explore Further

- Explore Windows Event Viewer in more depth.
- Learn how to filter and interpret additional Windows Security Event IDs.
- Understand which Windows auditing settings control the events recorded.
- Practise correlating account activity with other security evidence.

---

**Next:** Advent of Cyber 2026 – Day 2.
