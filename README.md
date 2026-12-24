## Active-Directory Understanding for Observability
---
| Term | Easy meaning | Example |
|---|---|---|
| **Forest** | The whole organisation. The outermost container and main security boundary. | An entire business group |
| **Tree** | One or more domains sharing the same family name | `abc.com`, `sales.abc.com` |
| **Domain** | A group of users and computers managed under one directory | `sales.abc.com` |
| **DC (Domain Controller)** | The server that stores the directory and checks logins. It runs the AD database and authentication engine, holds a directory copy (`NTDS.dit`, writable except on read-only DCs), issues Kerberos tickets, and usually hosts AD-integrated DNS. | The security guard with the register |
| **OU (Organizational Unit)** | A folder inside a domain for organising things | HR, IT, Finance |
| **User** | An account for a person or a service | `priya`, `rahul` |
| **Group** | A collection of accounts, used to give permissions all at once | "HR-Staff" can open HR files |
| **Policy** | A rule or setting | "Password must be 12 characters" |
| **GPO (Group Policy Object)** | A package of policies applied to a site, domain or OU | "Block USB drives" applied to Finance |

```text
+======================== FOREST: ABC Group =========================+
|                                                                    |
|   TREE 1                                  TREE 2                   |
|                                                                    |
|      /\                                      /\                    |
|     /  \   DOMAIN: abc.com   <== trust ==>  /  \  DOMAIN: xyz.com  |
|    /____\  [DC] [DC]                       /____\ [DC]             |
|       |                                                            |
|      /\                                                            |
|     /  \   CHILD DOMAIN: sales.abc.com                             |
|    /____\  [DC]                                                    |
|       |                                                            |
|       +-- OU: HR  <------------- [GPO: Lock screen after 5 min]    |
|       |     +-- User: priya                                        |
|       |     +-- User: arun                                         |
|       |     +-- Group: HR-Staff (priya, arun)                      |
|       |                                                            |
|       +-- OU: IT  <------------- [GPO: Strong security settings]   |
|             +-- User: rahul                                        |
|             +-- Group: IT-Admins (rahul)                           |
|             +-- Computer: IT-PC01                                  |
+====================================================================+
```
### _Notes:_
- a Forest holds Trees, trees hold Domains, domains hold OUs, and OUs hold Users, Groups and Computers. DCs run each domain, and GPOs enforce the rules.
- One common confusion: OUs are mainly for organising and applying GPOs, while Groups are mainly for giving permissions. Putting a user in the HR OU doesn't by itself give them access to HR files.
- A forest and a tree are logical boundaries, not extra servers you install.
- Active Directory _stores all directory objects_ (users, groups, computers, schema, and configuration) inside its own built-in database file called __ntds.dit under 'C:\Windows\NTDS\'__, powered by the Extensible Storage Engine (ESE / Jet Blue) that ships inside Windows Server. __No database license needed__ as ESE is built into the OS, so there is _no MS-SQL installation, license, or separate DB server to manage_.
- By default, _Domain Controllers (DCs) in the same Active Directory_ site __replicate changes 15 seconds after a write__, while _DCs in different sites_ __replicate every 180 minutes (3 hours)__.
- __FSMO (Flexible Single Master Operations, pronounced "fiz-mo") roles__ are __5 special AD jobs__ that __only one Domain Controller performs at a time__, to avoid conflicting changes. _2 are forest-wide_ (Schema Master, Domain Naming Master) and _3 are per domain_ (PDC Emulator, RID Master, Infrastructure Master).
---
### Scenarios for Trust :
```text
+----+-------------------------+------------------+---------------+
| No | Server A --> Server B   | AD trust         | Kerberos?     |
|    |                         |                  |               |
+----+-------------------------+------------------+---------------+
| 1  | Same domain             | Not needed       | Yes           |
+----+-------------------------+------------------+---------------+
| 2  | Different domain,       | Automatic,       | Yes           |
|    | same tree               | two-way,         |               |
|    |                         | transitive       |               |
+----+-------------------------+------------------+---------------+
| 3  | Different tree,         | Automatic,       | Yes           |
|    | same forest             | two-way,         |               |
|    |                         | transitive       |               |
+----+-------------------------+------------------+---------------+
| 4  | Different forest        | NOT automatic.   | Yes, with a   |
|    |                         | Admin must       | forest trust  |
|    |                         | create it        |               |
+----+-------------------------+------------------+---------------+
```
---
### NTDS and SYSVOL:

- **NTDS** stands for __NT Directory Services__. It is the _Active Directory database and service on a Domain Controller_. The database file, __NTDS.dit__, stores users, groups, computers, OUs and password hashes. It normally sits in _C:\Windows\NTDS\_.

- **SYSVOL** is the __System Volume__, a _shared folder on every DC_. It _holds GPO files and logon scripts_, which computers and users download from it. It normally sits in _C:\Windows\SYSVOL\_.

| | NTDS | SYSVOL |
|---|---|---|
| **What it is** | Directory database | Shared folder |
| **Stores** | Users, groups, computers, password hashes | Group Policy files, logon scripts |
| **Replicated by** | AD replication | DFSR (FRS on very old setups) |
| **If it fails** | The DC can't serve logins or directory lookups | GPOs and logon scripts may not apply |

---

### Windows services to monitor on a Domain Controller

| Service (short name) | Priority | Impact if down |
|---|---|---|
| Active Directory Domain Services (`NTDS`) | Critical | DC cannot serve directory reads/writes or replicate; clients lose auth/lookup on this DC. |
| Kerberos Key Distribution Center (`Kdc`) | Critical | The DC can't issue Kerberos tickets |
| DNS Server (`DNS`), if installed | Critical | Clients and DCs may fail to find each other |
| Netlogon (`Netlogon`) | Critical | Computer trust channels break, DC discovery fails, and NTLM/auth requests time out. |
| RPC (`RpcSs`, `RpcEptMapper`) | Critical | Replication and management calls fail |
| DFS Replication (`DFSR`) | High | SYSVOL stops replicating, so GPOs differ between DCs |
| Windows Time (`W32Time`) | High | Clock skew (greater than 5 minutes) breaks Kerberos tickets and causes auth/replication failures |
| Server (`LanmanServer`) | High | SYSVOL and NETLOGON shares become unavailable |
| Workstation (`LanmanWorkstation`) | High | Outbound SMB connections fail |
| Security Accounts Manager (`SamSs`) | High | Dependent services can't use account data |
| AD Web Services (`ADWS`) | Medium | AD PowerShell automation, identity sync/tooling integrations, and ADAC break. |
| Intersite Messaging (`IsmServ`) | Medium | Site topology calculation and SMTP replication are affected |


### Replication Event IDs

| Error ID | Log | Meaning | Resolved / recovery ID |
|---|---|---|---|
| 1311 | Directory Service | KCC can't build a complete replication topology | No dedicated ID |
| 1865, 1566 | Directory Service | Sites or DCs unreachable for replication | No dedicated ID |
| 1925 | Directory Service | Failed to create a replication link | No dedicated ID |
| 2087, 2088 | Directory Service | DNS lookup problem for a replication partner | No dedicated ID |
| 1388, 1988 | Directory Service | Lingering objects detected | No dedicated ID |
| 2042 | Directory Service | Too long since last replication | No dedicated ID |
| 2095 | Directory Service | USN rollback (serious) | No dedicated ID |
| 2213 | DFS Replication | Paused after unexpected shutdown | **2214** (recovered) |
| 4012 | DFS Replication | Stopped, offline too long | **4602** or **4604** after re-initialisation |
| 5002, 5008 | DFS Replication | Can't communicate with partner | **5004** (connection established) |
| 4614 | DFS Replication | SYSVOL waiting for initial sync (warning) | **4604** |
| 1084 | Directory Service | Replication couldn't update an object received from a source DC; check the error value | No dedicated ID; verify with `repadmin /showrepl` |
| 2108 | Directory Service | Repair steps and database error details for an earlier 1084 | No dedicated ID; verify that 1084 stops recurring |
| 1168 | Directory Service | General internal AD DS error; check the error value and Internal ID | No dedicated ID; verify with `dcdiag /v` |

### Other important Event IDs

| Error ID | Log / source | Meaning | Resolved ID |
|---|---|---|---|
| 1393 | Directory Service | Database updates failing, often disk full | **1394** |
| 2089 | Directory Service | Partition not backed up recently | No dedicated ID |
| 4013, 4015 | DNS Server | DNS waiting on AD, or AD errors | **4** (zones loaded, for 4013) |
| 5774 | System / Netlogon | DNS record registration failed | No dedicated ID |
| 5805 | System / Netlogon | Computer failed to authenticate | No dedicated ID |
| 36, 47 | System / Time-Service | Time source not syncing | **35**, **37** |
| 1058, 1030 | System / GroupPolicy | GPO processing failed (logged on clients too) | **1500-1503** |
| 7000, 7031, 7034 | System / Service Control Manager | Service failed to start or crashed | Check service state |

---
