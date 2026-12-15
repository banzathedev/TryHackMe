## Active Directory Enumeration

In this room, we are going to try to enumerate an Active Directory environment having only an IP mask.

Starting with `fping`, we found 4 alive hosts:

* `10.211.11.1`
* `10.211.11.10`
* `10.211.11.20`
* `10.211.11.250`

The first being the gateway and the last the VPN, only the middle ones are relevant for us.

Then, we are going to use `nmap` to gain deeper information on these two hosts.

In `nmap_port_specific_scan.txt`, you can see the output, but the relevant information is:

* **Domain name:** `tryhackme.loc`
* **`smb-os-discovery`:** `OS: Windows Server 2019 Datacenter 17763 (Windows Server 2019 Datacenter 6.3)`
* **Open ports:** `88, 135, 139, 389, 445, 636`

---

## Task 03
### Practical Exercises

We are going to enumerate using SMB.

The main tools that will be used are `Nmap`, `SMBClient`, and `SMBMap`.

Let's start.

We are mainly interested in Microsoft systems and AD-related ports, so our scan will be limited to relevant ports; however, in a real scenario, probing all ports could generate more leads, clues, and relevant information.

![SMB ENUM](smb_enum_nmap.png)
As shown in the picture, the open ports tell us this is a Microsoft AD environment the Kerberos and LDAP ports indicate that the host is potentially part of an Active Directory domain or even a Domain Controller.

Since we don't have credentials yet, let's check the exposed SMB service and see if anonymous connection is allowed (also known as a null session).

For this, THM indicates that on Linux-based systems there are two good tools available: `SMBClient` and `SMBMap`. Let's use them!

We used the `-L` flag to list all shares and `-N` to try connecting anonymously. As we can see above, we received a list of interesting shares.
![smbclient anonymous](listing_shares_with_smbclient.png)

Now let's use `SMBMap`. On the THM AttackBox, it is a `.py` script located at `/Desktop/Tools/Miscellaneous/smbmap#` and is executed with `./smbmap.py`. In my case, I opted to install it from the Ubuntu repository and run it directly from the CLI.
![smbclient anonymous](listing_shares_with_smbmap.png)

`SMBMap` is a great tool to quickly check for misconfigured SMB shares and verify read and write permissions without fully connecting.

As shown in the image above, we can see some shares that we can read or write to, and this is a potential way to gain access to a workstation or user account.

Using `nmap` to discover SMB shares is also possible by running the following script: `nmap -p445 --script smb-enum-shares`.

It is important to mention that `nmap` includes a ton of scripts (NSE Scripts) that are used for multiple cases, including, but not limited to, discovering potential vulnerabilities and shares.

Using `SMBClient`, let's start looking into the shares that are readable via a null session using the following command: `smbclient //TARGET_IP/SHARE_NAME -N`.

We are doing it this way because we don't have any credentials; if we did, they could be used and potentially give us access to other shares.

In `SharedFiles`, we found an `archive.txt` file, as shown in the image above.

Then, in `UserBackups`, as shown in the image, we found a flag.
![smbclient anonymous](userbackups_share_files.png)

---

## Task 04
### Practical Exercises

Now we are going to try to enumerate a user.

First, we will try LDAP Enumeration (Anonymous Bind).

Since some LDAP servers can be configured, or rather misconfigured, to allow anonymous queries (read-only), this can be a way to search for usernames to target.

Using the `ldapsearch` tool, we are going to verify if our host's LDAP service allows anonymous queries.

**Command:**
`bash ldapsearch -x -H ldap://10.211.11.10 -s base`

**Breakdown:**
* `-x`: Simple authentication, in our case, anonymous authentication.
* `-H`: Specifies the LDAP server.
* `-s`: Limits the query only to the base object and does not search subtrees or children.

The first result is available in `ldapsearch_result_all.txt` since it is too big to display here.

Then, using the following command, we can search for users: `bash ldapsearch -x -H ldap://10.211.11.10 -b "dc=tryhackme,dc=loc" "(objectClass=person)"`

Note that within the Domain Controller (DC), we query for `objectClass=person`, as this is how Active Directory classifies people/users.

We received a list again too long to display here so it is saved in `ldapsearch_users_result.txt`.

However, we got some interesting results:

Some users from departments like HR, Sales, Consulting, and Marketing reveal a possible naming pattern for usernames:
* **Example:** `jennifer.harding`
* **Possible pattern:** `first.last`

Although there is a deviant user (`rduke`) not listed under any department, I will assume the main pattern is `first.last`.

Other tools that can be very useful are `enum4linux-ng` and `rpcclient`.

![Rpcclient enum](rpcclient_enum.png)
As shown in the image above, we can also enumerate users with `rpcclient`.

Quoting THM, since I couldn't describe it better:

> In Active Directory, RID (Relative Identifier) ranges are used to assign unique identifiers to user and group objects. These RIDs are components of the Security Identifier (SID), which uniquely identifies each object within a domain. Certain RIDs are well-known and standardized.
>
> `500` is the Administrator account, `501` is the Guest account, and `512–514` are for the following groups: Domain Admins, Domain Users, and Domain Guests. User accounts typically start from RID `1000` onwards.
>
> We can use `enum4linux-ng` to determine the RID range, or we can start with a known range—for example, `1000–1200`—and increment it if we get results.
>
> If `enumdomusers` is restricted, we can manually try querying each individual user RID with this Bash command:
> ```bash
> for i in $(seq 500 2000); do echo "queryuser $i" | rpcclient -U "" -N 10.211.11.10 2>/dev/null | grep -i "User Name"; done
> ```

This command can take up to 3 minutes to complete.

---

## Task 05
### Practical Exercises

For password spraying, before starting since we have an `rpcclient` null session we can check the password policy to optimize our spray.

Using `getdompwinfo`, we can achieve that.

THM mentions using `CrackMapExec`, but the tool is outdated; `NetExec` (`nxc`) is its successor. Since I am using my own machine, I will use `NetExec`.

![Password pattern](password_pattern.png)
As the image above shows, this is the password policy:

* **In `rpcclient`:** `password_properties: 0x00000001`
* **With `NetExec`:** `Password Complexity Flags: 000001`

This means that at least three of the following four conditions must be met for a password to be valid:

* Uppercase letters
* Lowercase letters
* Digits
* Special characters

Also, passwords cannot contain the user's account name or parts of their full name exceeding two consecutive characters. We can refer to Microsoft's documentation to understand their password complexity definitions.

Let's imagine that through OSINT, we discovered that this company was in a data breach, and some of the known passwords were variations of the string `"Password"`. We can create the following list, making sure to respect the password policy:

* `Password!`
* `Password1`
* `Password1!`
* `P@ssword`
* `Pa55word1`

Using `nxc`, we found valid credentials: `rduke:Password1!`.


## Remediation

* **SMB Null Sessions & Overly Permissive Shares:**
  * Disable unauthenticated/null session access to SMB shares and restrict share and filesystem (NTFS) permissions so only authorized users or groups have read/write access (avoiding sensitive files or backups in broadly accessible shares).
  * Enforce SMB signing and encrypt sensitive traffic where supported to mitigate relay and interception risks.
* **LDAP Anonymous Binds & Directory Enumeration:**
  * Disable anonymous LDAP binds (`ldapsearch` unauthenticated queries) and require authenticated binds, preferably over LDAPS (TLS) to prevent unauthenticated enumeration of domain users, groups, and attributes.
* **RPC / RID Enumeration Hardening:**
  * Restrict anonymous access to SAMR/RPC interfaces and review Group Policy settings governing anonymous enumeration of SAM accounts and shares (such as *Network access: Do not allow anonymous enumeration of SAM accounts* and *Do not enumerate SAM accounts and shares*).
* **Password Policy, Credential Hygiene & Spraying Defenses:**
  * Enforce strong, unique passwords and retire predictable or leaked variations (such as `"Password1!"`); rotate any potentially exposed credentials immediately.
  * Configure account lockout thresholds/observation windows and MFA where applicable, while tuning SIEM/EDR/DC logging to detect failed authentication bursts, password spraying, and anomalous enumeration patterns.