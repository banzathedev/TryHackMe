## Task 02
### Practical Exercises

#### AS-REP Roasting

This technique consists of two phases:
1. Find users that have the pre-authentication flag disabled (`UF_DONT_REQUIRE_PREAUTH`).
2. Use the `GetUserNP.py` script from Impacket to get the hashes, then crack them offline with Hashcat and a wordlist.

THM provided us with a users list, so our job starts at the beginning of phase two.

![Geting users hashes](./geting_users_hashes.png)

As the image shows, we ran the Python script to get the hashes and redirected the output to `hashes.txt` so we can crack it.

Then we crack it with Hashcat.

![Crack Password](./crack_password.png)

As the image shows, the password was cracked.

---

## Task 03
### Practical Exercises

This exercise is based on manual enumeration.

We are going to depend on native tools and resources to discover hosts and see what we can do while avoiding triggering defense systems. This tactic is known as Living off the Land (LOTL).

We start by connecting via SSH with the user and password discovered in the previous task.

This command will output the current user’s username and domain, if applicable. In other words, if you see a domain name before the slash, you know that you are on a domain account /for example, `ThatFamousBank\TheCeoName`. On the other hand, if you see a computer name, this would indicate a local user account, such as `JohnPc\DoeUser`.

To learn about the account’s groups and privileges, we can use `whoami /all`. This command will output a detailed page containing the account’s Security Identifier (SID), group memberships, and account privileges.

Using `whoami /all`, we can see the privileges that our user has.

Privileges like:

* **SeImpersonatePrivilege:** As mentioned already, this privilege allows a process to impersonate the security context of another user after authentication. The “potato” attack revolves around abusing this privilege.
* **SeAssignPrimaryTokenPrivilege:** This privilege permits a process to assign the primary token of another user to a new process. It is used in conjunction with the `SeImpersonatePrivilege` privilege.
* **SeBackupPrivilege:** This privilege lets users read any file on the system, ignoring file permissions. Consequently, attackers can use it to dump sensitive files like the SAM or SYSTEM hive.
* **SeRestorePrivilege:** This privilege grants the ability to write to any file or registry key without adhering to the set file permissions. Hence, it can be abused to overwrite critical system files or registry settings.
* **SeDebugPrivilege:** This privilege allows the account to attach a debugger to any process. As a result, the attacker can use this privilege to dump memory from LSASS and extract credentials or even inject malicious code into privileged processes.

**Could be vital to planning the next**

Let’s start with some basic commands. The following will help us learn about where we have “landed”:

* `hostname`
* `systeminfo` (requires administrator privileges)
* `set`

As the name implies, `hostname` prints the computer’s hostname. In many cases, the hostname can give you a hint about the role of the pc. For instance, in many companies, it is not uncommon to see terms such as `dc` in the names of domain controllers and `pc` followed by digits as the names of computers joined to the domain.

On the other hand, `systeminfo` displays a wealth of computer information, from the OS version to the installed hotfixes, and passes through the domain or workgroup information. This information can be pretty valuable for penetration testers. Hint: You can filter the output using `systeminfo | findstr /B "OS"` to learn the name and version, while `systeminfo | findstr /B "Domain"` will return the name of the domain if it is part of an Active Directory.

Finally, we should not forget the information that can be discovered in environment variables. Just run `set`, and you will be presented with a non-trivial list of variables showing various information from the user’s home directory to the user's domain. You should note that `USERDOMAIN` is set to the computer name unless the computer is joined to a domain. If you are on a PowerShell prompt, use `Get-ChildItem Env:` or simply `dir env:` instead of `set`.

Using the native tool `net` can spare you from setting up a tool to gather info about the domain; moreover, it can blend into normal activities, disguising our intentions.

We are going to use `net user /domain` to list all the users bound to the domain, while `net user` only lists local accounts.

**net user /domain**
![Net user domain](all_users_domain.png)

These listings can take some time, especially if the company size is big, but they can lead to discovering good targets such as `BackupAdmin`.

Using the command `net user <username> /domain` can give us more information about an account, whether it is being used or not, password info, group membership, and more.

The image below shows an example of this.
**net user UserName /domain**
![User info](user_info_example.png)

Now we know the users and can get more information on them as we please, so it may be a good idea to list all domain groups: `net group /domain`.

The image below shows us the groups.
**net group /domain**
![Domain Groups](domain_groups.png)

The Domain Controllers and Domain Computers contain machine accounts. We can discover the names of the computers on the domain by using `net group "<Group Name>" /domain`. For example, `net group "Domain Computers" /domain` will return all the computer accounts that exist in the domain. Note that machine accounts end with `$`, for example `DESKTOP-ACCT05$`.

we can use the same syntax to list the members of any user group as well. For example, `net group "Domain Admins" /domain` will show you all the accounts that belong to the Domain Admins group.

If you want to check the local groups, you can list all the local groups using `net localgroup`.

Furthermore, if you want to know the members of a specific local group, such as Administrators, you need to issue `net localgroup Administrators`.

To discover other users logged on to the machine: `query user` or `quser`.

Noticing an account with administrator privileges logged on to a machine is a big find. Generally speaking, there is a high chance that we can find their credentials or tokens in memory. Consequently, an attacker would aim to dump LSASS to get their password hash or Kerberos ticket, for instance. Furthermore, the attacker can impersonate their session token provided their account has `SeImpersonatePrivilege`. In brief, a logged-on admin is a clue that attempting to steal a token or launch Mimikatz can lead to a great reward.

There are other useful commands to gather information about what’s happening on the system, system activity, and who is using it. Note that the following two example commands require elevated privileges to run:

* `tasklist` displays a list of currently running processes. You can use `tasklist /V` for verbose task information.
* `net session` lists the SMB sessions between the computer and other computers on the network. It requires administrator privileges to run.

### Search Using WMIC

We can use WMIC to gather information about Windows services, including the account for each service. If you run `wmic service get`, you will get plenty of information about each service; each service’s information is shown in one very long row. You might want to display specific rows, such as the service name and the associated account, using `wmic service get Name,StartName`. Please note that we need administrator privileges to run it.

After booting, servers and systems are locked until a user manually enters the login credentials. In the case of a misconfigured or testing system, the credentials for auto-logon might be saved. If this is the case, they can be found under `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon`. You might want to check `DefaultPassword` if saved and `AutoAdminLogon` if set to `1`. You can search for the value you want using `reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon" /v <keyword>`.

Another interesting Registry location is `HKLM\Security\Cache`; however, this one requires administrator access; moreover, the credentials will be hashed and require cracking.

You can run `reg query HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Uninstall` to quickly get a list of installed applications. This list can be handy, especially if you find a server with known default credentials. In this approach, we assume that you have command-line access and don’t have access to the Control Panel.

There are many other things that you might discover from the registry. We end the registry section with the following command to search the registry for a specific keyword. For example, to search the registry for `password`, you can use:

`reg query HKLM /f "password" /t REG_SZ /s`

One more thing to consider before finishing this part is the scheduled tasks. You can list all scheduled tasks using schtasks /query. On a side note, you can use schtasks to create a new scheduled task using /create or run an existing scheduled task with /run.

## Remediation

* **AS-REP Roasting (`UF_DONT_REQUIRE_PREAUTH`) & Password Strength:**
  * Require Kerberos pre-authentication (`UF_DONT_REQUIRE_PREAUTH` disabled) on accounts wherever possible, or strictly limit any exceptions to tightly controlled accounts with long, random, non-reusable passwords and regular rotation.
  * Enforce strong password length/complexity policies and monitor for Kerberos AS-REP requests (`Event ID 4768` with pre-authentication type `0`) and offline cracking indicators.
* **Privilege Management & Token Impersonation Defenses:**
  * Audit and restrict powerful user privileges (`SeImpersonatePrivilege`, `SeAssignPrimaryTokenPrivilege`, `SeBackupPrivilege`, `SeRestorePrivilege`, `SeDebugPrivilege`) so they are granted only to legitimate administrative or service accounts that strictly require them.
  * Apply least privilege and tiered access controls so privileged/admin accounts do not leave active sessions or tokens exposed on lower-trust or standard systems.
* **Registry & Scheduled Task Credential Hygiene:**
  * Do not store plaintext or recoverable credentials in the Registry (such as `Winlogon` `DefaultPassword` with `AutoAdminLogon` enabled or custom keys/scripts) or in scheduled task definitions; use managed identities/service accounts or secure secret stores instead.
  * Restrict access to sensitive registry hives and audit unauthorized registry queries, scheduled task creation/modification (`schtasks`), and service inspection (`wmic`) alongside native enumeration commands (`net`, `whoami`, `quser`, `tasklist`).
