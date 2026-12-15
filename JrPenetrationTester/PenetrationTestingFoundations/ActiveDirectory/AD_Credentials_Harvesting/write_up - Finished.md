| Store | What It Holds | Why It Exists | Access Method | Tools & Commands |
| :--- | :--- | :--- | :--- | :--- |
| **LSASS Memory** | NTLM hashes, Kerberos tickets, cleartext (sometimes) | Enables seamless logon across services | Dump live memory of `lsass.exe` | `mimikatz`<br>`sekurlsa::logonpasswords`<br>`sekurlsa::minidump` |
| **SAM + SYSTEM Hives** | Local account hashes | Authentication for local logons (e.g., local admin) | Export registry hives, extract with boot key | `mimikatz`<br>`lsadump::sam`<br>`vssadmin` to extract |
| **LSA Secrets** | Cached domain creds, plaintext service creds | Enables offline logon, stores scheduled task passwords, and RDP secrets | RPC via LSARPC named pipe | `secretsdump.py` with local admin creds |
| **DPAPI Vault** | Saved passwords from apps (RDP, browsers, Wi-Fi) | User-level secure storage for creds | Access via user token or decrypted master key | `mimikatz`<br>`vault::list`<br>`vault::cred /export` to extract |
| **NTDS.dit (DC only)** | Full domain DB: usernames, NTLM & Kerberos keys | Domain authentication and replication | Replicate over MS-DRSR or parse an offline file | `secretsdump.py -just-dc`<br>`lsadump::dcsync` |

The table above shows the locations, what they store, and how to access them—all regarding AD credential harvesting.

---

## Task 03
### Practical Exercises

**Objective:** Use Mimikatz to extract credentials to allow lateral movement or privilege escalation; the main objective is to land a shell with administrator privileges on the Domain Controller.

We are given a local administrator account, so we can suppose that in a normal attack chain, we have already established first contact, gathered information or credentials, and were lucky enough to find a local admin account, as well as being able to install Mimikatz on the workstation.

We start by opening the Mimikatz tool. Remembering that DPAPI uses the user's password to encrypt information, in the user context we can decrypt information stored there, such as Wi-Fi, RDP, and application passwords.

Looking at the image below, we see there are two vaults: one for Web Credentials and one for Windows Credentials. The second one contains one item that we can export—let's try it.
![DPAPI VAULTS](DPAPI_VAULT.png)

As we can see in the image, we successfully extracted some credentials.
![DPAPI VAULTS](DPAPI_VAULT_CREDENTIALS.png)

With the SAM + SYSTEM hives, we can extract the registry from SAM where all users' NTLM hashes are stored; then, we need the boot key stored in the SYSTEM hive, which is also possible to get since we have local admin privileges.



Then we can use Mimikatz to extract the NTLM hashes, which opens the possibility to crack them offline or use them in pass-the-hash attacks.

There are three commands that we are going to use:

* **Retrieve SAM:** `reg save HKLM\SAM C:\Users\Administrator\Desktop\SAM`
* **Retrieve SYSTEM hive:** `reg save HKLM\SYSTEM C:\Users\Administrator\Desktop\SYSTEM`

> **Note:** These two commands above should be run in a normal CMD/terminal.

We successfully extracted the registry hives that are needed, as the images shows.
![DPAPI VAULTS](extracted_res.png)


Now we are going to use Mimikatz to decrypt them.

Simple enough we got the stored hashes.
![Hashes](hashes.png)

The next part is a bit more difficult.

To access LSA memory (`lsass.exe`), we need admin powers, often SYSTEM-level privileges, to access it, along with special tools to decrypt it.

Using:

* `privilege::debug`: Enables `SeDebugPrivilege` for Mimikatz to read and manipulate process memory (required for LSASS dumps).
* `sekurlsa::logonpasswords`: Reads credential structures from LSASS memory. Expected output: A dump of all current user sessions, including usernames, domains, NTLM/SHA1 hashes, and any plaintext passwords found in memory.

Let's see.

Yeah, it got some credentials, service account creds and user creds.
![Lsass passwords](lsass_passwords.png)

We don't get any domain user credentials because they currently don't have any active sessions on WRK; therefore, LSASS memory no longer retains them, even if they logged in previously.

### LSA Secrets

However, if we elevate our token to SYSTEM, we can use `lsadump::cache` to extract cached domain credentials on WRK. We will use `secretsdump.py` in the next task to achieve this.

As shown in the image below, we need to elevate our token to SYSTEM before dumping the LSA cache.
![Token elevate](token_elevate_and_dump_cache.png)

---

## Task 04
### Practical Exercises

Let's talk about `secretsdump.py`.

In Active Directory environments, secrets are often accessible remotely through native Windows services. `secretsdump.py` from the Impacket suite allows us to extract those secrets over SMB or DCE/RPC. This tool lets you pull local hashes, LSA secrets, and even full domain credentials, depending on the privileges of the account used.

This technique is valuable because it does not require uploading binaries or touching sensitive files directly. Instead, it uses built-in Windows functionality to retrieve credential material stealthily and remotely. In the previous task, we managed to get some domain user credentials, but not any domain admins.

Since it is an Impacket script and I have it installed on my machine, we can call it directly from our machine without needing to upload or install any program on the target machine.

Let's see it in action in the image below.
![Dump](dump.png)

We are interested in MS-Cache v2 (aka DCC2) password hashes. DCC2 hashes are Domain Cached Credentials stored locally on Windows machines. They allow users to log in to a domain account offline, such as on a laptop not currently connected to the domain network. As a local admin, we can dump a domain admin's hashes if they have logged into the system before.

Unlike NTLM hashes, we cannot use DCC2 hashes for pass-the-hash attacks. However, we can use them to crack passwords offline.

Everything dumped fine; then, I used Hashcat to crack the DCC2 hashes found.

Then, I dumped them again, but this time as a Domain Admin, as the image shows.
![Dump as admin](dump_dc_as_admin.png)

Then we can use `psexec` and pass the admin NTLM hash to execute commands and gain a shell, then go to the Desktop to retrieve the flag.
![Ps Exec](psexec.png)

## Remediation

* **Local Administrator Hygiene & Tiered Administration:**
  * Avoid granting domain accounts or privileged/service accounts local administrator rights on workstations, and enforce strict tiering so standard/workstation compromises cannot pivot directly to Domain Controllers.
  * Rotate local administrator passwords regularly (e.g., using LAPS) and enforce unique local credentials across endpoints.
* **LSASS Protection & Credential Dumping Defenses:**
  * Enable **Credential Guard** (where supported) and **Protected Process Light (PPL)** for `lsass.exe` (`RunAsPPL`) to block unauthorized memory reads, credential caching in LSASS, and NTLM/Kerberos credential theft.
  * Restrict `SeDebugPrivilege` and monitor access/dumps against `lsass.exe`, `SAM`, `SYSTEM`, `SECURITY`, and `NTDS.dit` via EDR/Sysmon/Windows event logging.
* **Domain Cached Credentials (DCC2 / MS-Cache v2) & LSA Secrets:**
  * Reduce or set `Cached logons count` (`MSCACHESCOUNT`) to `0` on sensitive servers and workstations where offline domain logons are not required, limiting cached Domain Admin/privileged hashes.
  * Store service and scheduled task credentials securely (e.g., via Group Managed Service Accounts / gMSA) rather than in cleartext or easily recoverable LSA secrets.
* **DPAPI Vault Hardening:**
  * Avoid storing sensitive credentials (such as RDP, Wi-Fi, or browser/app passwords) in local DPAPI vaults on shared or multi-user systems; use dedicated secret/password management solutions and enforce strong account passwords and screen-lock timeouts.
* **Lateral Movement & Remote Execution Controls (`SMB` / `DCE-RPC` / `PsExec`):**
  * Restrict administrative remote access (`SMB`, `RPC`, `PsExec`/service creation) via network segmentation, host firewalls, and explicit administrative allowlists.
  * Enforce SMB signing, monitor anomalous service creations, remote registry/SAM exports, and `secretsdump`-style replication/RPC activity, and require strong/privileged access controls around Domain Controllers.
