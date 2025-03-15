# Tools

* **nmap**
  * Scan open ports, services, etc
* **smbclient**
  * Enum shared folders
  * Access to shared folder
* **crackmapexec**
  * Password spray if you have users and passwords lists.
* **impacket**
  * (-secretsdump) Attempt to dump NTLM hashes, LSA passwords, etc
  * (-GetUserSPNs) Attempt to get TGS from SPNs accounts.
    * Enum users accounts
    * Obtain hashes to crack
  * (-psexec) Obtain remote shell using SMB. Must have user account with administrative rights.
  * (-owneredit) To change AD object owner. Commonly used if you have an account with "_WriteOwner_" right and you want to do privilege escalate.
  * (-dacledit) To change AD object ACL. Commonly used in combination with (-owneredit) to give FullControl to user.
  * (-mssqlclient) Establish connection to MSSQL server using Windows or SQL auth. Commonly used to try xp_cmdshell or obtain information in databases.
* **evil-winrm**
  * Access through WinRM to target Windows machine and obtain a shell. Must have valid credentials.
* **certipy-ad**
  * Interact with AD CS. Commonly used to exploit ADCS and obtain a privileged certificate (i.e Administrator) from vulnerable templates using an account with "_certificates request_" right.

# Hack the Box basic machine overview
## Information
## Step by step