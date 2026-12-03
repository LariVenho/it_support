# Honey account: detecting sign-in attempts in Active Directory

A decoy account (honey account) in the `main.local` domain that nobody uses for anything. Any sign-in attempt with it is very likely an attacker who has listed the users of the domain and is trying their passwords. Failed sign-ins are audited on the domain controller, a custom view in Event Viewer shows only the attempts against the decoy account, and a scheduled task shows an alert on the server when an attempt happens.

This builds on my [Active Directory environment](../ad-environment-plan-and-implementation/README.md).

## Environment

| Item | Value |
|---|---|
| Domain controller | `DC`, Windows Server 2022, `172.16.10.10` |
| Domain | `main.local` (NetBIOS `MAIN`) |
| Workstation | Windows 11, `172.16.10.100` |
| Honey account | `Admin` (left over from the VMware Easy Install), member of Domain Users only |

## 1. Remove the stored password from the registry

The VMware Easy Install had set up automatic sign-in for the account, so its password could be stored in plain text in the registry. A decoy account must not have a password that anyone can read.

In `regedit` on the domain controller:

`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`

- `AutoAdminLogon` set to `0`
- `DefaultPassword` deleted

## 2. Turn the account into bait

In Active Directory Users and Computers:

- **Reset Password** with a long random password that nobody knows. The goal is that every attempt fails and is logged.
- **Description:** `Admin for Backup`. The description is visible to every domain user who lists the accounts, so it makes the account look interesting.
- **Member Of:** only Domain Users, so the account gives no rights even if the password were found.
- The account stays enabled, so it looks real to an attacker.

![Description of the honey account](images/01-honey-account-description.png)

*The `Admin` account with the description `Admin for Backup`.*

## 3. Audit failed sign-ins on the domain controller

By default the domain controller logs successful sign-ins but not failed ones. The failed ones are the important part here, because an attacker does not know the password.

Group Policy Management > `Domain Controllers` > **Default Domain Controllers Policy** > Edit:

**Computer Configuration > Policies > Windows Settings > Security Settings > Advanced Audit Policy Configuration > Audit Policies > Account Logon**

| Subcategory | Setting | What it logs |
|---|---|---|
| Audit Kerberos Authentication Service | Success and Failure | Kerberos sign-ins. Wrong password = event **4771** |
| Audit Credential Validation | Success and Failure | NTLM sign-ins. Wrong password = event **4776** |

Both are needed, because an attacker's tools or a sign-in with an IP address can use NTLM instead of Kerberos.

![Audit policy in the Default Domain Controllers Policy](images/02-audit-policy-account-logon.png)

*Kerberos Authentication Service and Credential Validation: Success and Failure.*

Applied and checked on the domain controller:

```powershell
gpupdate /force
auditpol /get /category:"Account Logon"
```

![auditpol shows Success and Failure](images/03-auditpol-check.png)

*`auditpol` confirms that both subcategories are audited.*

## 4. Test: sign-in attempt with a wrong password

On the workstation, acting as an attacker:

```
runas /user:MAIN\Admin cmd
```

with a wrong password, a few times.

![runas with a wrong password](images/04-runas-wrong-password.png)

*Every attempt fails with `1326: The user name or password is incorrect.`*

On the domain controller in **Event Viewer > Windows Logs > Security** every attempt is an **Audit Failure** event 4771:

![Security log with 4771 events](images/05-security-log-4771.png)

*One 4771 event (Kerberos pre-authentication failed) per attempt.*

![Details of event 4771](images/06-event-4771-details.png)

*The details show what was tried and from where.*

| Field | Value | Meaning |
|---|---|---|
| TargetUserName | `Admin` | the attempt was against the honey account |
| Status | `0x18` | wrong password |
| IpAddress | `::ffff:172.16.10.100` | the attempt came from the workstation |

## 5. Custom view and alert

### Custom view

The Security log has thousands of events. A custom view shows only the attempts against the honey account.

Event Viewer > **Custom Views** > **Create Custom View...** > **XML** > **Edit query manually**:

```xml
<QueryList>
  <Query Id="0" Path="Security">
    <Select Path="Security">*[System[(EventID=4771 or EventID=4776)]] and *[EventData[Data[@Name='TargetUserName']='Admin']]</Select>
  </Query>
</QueryList>
```

The view is named `Honey Account - Admin`. The XML filter is needed, because the graphical filter cannot filter by the account name inside the event (the User field of a 4771 event is always N/A).

![Custom view filter](images/07-custom-view-filter.png)

*The filter: events 4771 and 4776 where the account is `Admin`.*

### Alert

Right-click the custom view > **Attach Task To This Custom View...** > Action **Start a program**:

- Program: `msg`
- Arguments: `* Alarm: Admin account!`

![Task action](images/08-alert-task-action.png)

*The task runs `msg` when a new event appears in the custom view.*

A new attempt from the workstation shows a message on the domain controller:

![Alert on the domain controller](images/09-alert-message.png)

*The alert appears on the server as soon as someone tries to sign in with the honey account.*

## Testing

| Test | Expected result | Result |
|---|---|---|
| `auditpol` on the domain controller | Kerberos Authentication Service and Credential Validation: Success and Failure | OK |
| `runas /user:MAIN\Admin` with a wrong password | 1326: user name or password is incorrect | OK |
| Security log | 4771 Audit Failure, account `Admin`, status `0x18`, IP of the workstation | OK |
| Custom view | Only the attempts against `Admin` | OK |
| New attempt | Alert message on the domain controller | OK |

## Note: account lockout

`net accounts /domain` shows `Lockout threshold: Never`, so accounts in the domain are never locked. For the honey account this is useful, because every attempt is logged and the account stays available as bait. For the other accounts an account lockout threshold (for example 5-10 attempts) in the Default Domain Policy would limit password guessing. A lockout would also log its own event (4740).

![Account lockout threshold](images/10-lockout-threshold.png)

*`net accounts /domain`: no account lockout in the domain.*

## Lessons learned

- A honey account works only if nobody uses it: a long random password, no group memberships and no password stored anywhere.
- Failed sign-ins are not audited on a domain controller by default. Auditing them on the domain controller logs attempts from every computer in one place.
- Event 4771 is a failed Kerberos sign-in and 4776 an NTLM sign-in. `0x18` means a wrong password, and the event shows the IP address of the source.
- A custom view filters a large log down to the events that matter, and a task attached to it turns the events into an alert.
- In a real environment the events would be collected into a SIEM (for example Microsoft Sentinel), and Microsoft Defender for Identity supports honeytoken accounts directly.

## Note

I built and tested this myself. I used Claude to speed up and clarify the documentation.
