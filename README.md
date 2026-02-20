# Windows-Security-Manual-Audit-Lab
A comprehensive security audit of a legacy Windows Server 2008 R2 machine, identifying vulnerabilities, misconfigurations, and potential privilege escalation vectors. Designed for cybersecurity beginners to understand enumeration techniques.

## **Lab Overview**

This repository documents a **hands-on security audit** of a legacy Windows Server 2008 R2 machine. The goal was to perform a **non-intrusive assessment** (no exploitation) to identify potential security issues and privilege escalation vectors.

> **Important**: This was a learning exercise in a controlled lab environment. The machine was intentionally vulnerable for educational purposes.

---

##  **Audit Objectives**

| Phase | Description | Commands Used |
|-------|-------------|---------------|
| **1. OS Information** | Identify system version, patches, architecture | `systeminfo`, `ver`, `hostname` |
| **2. User & Group Enumeration** | Find users, privileges, group memberships | `net user`, `net localgroup`, `whoami` |
| **3. Service Enumeration** | Discover running services and processes | `net start`, `tasklist` |
| **4. Network Configuration** | Map open ports, connections, routes | `ipconfig`, `netstat`, `route` |

---

##  **Detailed Findings**

### **1. System Information**
```powershell
# Command used: systeminfo

Output Summary:

- OS Name: Microsoft Windows Server 2008 R2 Standard

- OS Version: 6.1.7601 Service Pack 1 Build 7601

- System Type: x64-based PC

- Hotfixes: Only 2 installed (KB3134760, KB976902)

- Domain: WORKGROUP (standalone server)

## Security Issue:
Windows Server 2008 R2 ended support in 2020. This means:

No more security patches from Microsoft

All vulnerabilities discovered after 2020 remain unpatched

Critical exploits like EternalBlue and BlueKeep may be present

## 2. Users and Groups

```
# Command used: net user
```
Users Found:
```
User accounts for \\VAGRANT-2008R2

-------------------------------------------------------------------------------
Administrator            Guest                    Jeremie
The command completed successfully.
```
```
# Command used: net localgroup administrators
```
Administrators:
```
Alias name     administrators
Comment        Administrators have complete and unrestricted access to the computer/domain

Members:

-------------------------------------------------------------------------------
Administrator
Jeremie
The command completed successfully.
```
```
# Command used: whoami /priv
```

Current User (Jeremie) Privileges:
```
PRIVILEGES INFORMATION
----------------------

Privilege Name                Description                          State
============================= ==================================== ========
SeShutdownPrivilege           Shut down the system                 Disabled
SeChangeNotifyPrivilege       Bypass traverse checking             Enabled
SeUndockPrivilege             Remove computer from docking station Disabled
SeIncreaseWorkingSetPrivilege Increase a process working set       Disabled
SeTimeZonePrivilege           Change the time zone                 Disabled
```
Security Issues:

-Jeremie is a member of the Administrators group → This means the user already has full control over the system. Any compromise of this account would lead to complete system takeover.

-Guest account is present but likely disabled (should be verified and disabled if not needed).

## 3. Running Services
```
# Command used: net start
```
Critical Services Identified:

Service Name	Risk Level	Why It Matters
Apache Tomcat 8.0	     High	Old version (Tomcat 8.0), multiple CVEs
Elasticsearch 1.1.1	   High	Released in 2014, many known vulnerabilities
Jenkins	               High	Often misconfigured, Remote Code Execution risks
OpenSSH Server	       Medium	Remote access vector, check for weak config
wampapache / wampmysqld	 High	Development stack (WAMP) in production environment
Remote Desktop Services	 Medium	RDP attack surface, BlueKeep potentially present
domain1 GlassFish Server High	Another web server increasing attack surface

Security Issues:

-Multiple outdated services running (Elasticsearch 1.1.1, Tomcat 8.0)

-Development tools (WAMP) present in what appears to be a production-like machine

-Jenkins without proper hardening is a common entry point

-Each additional service increases the attack surface

## 4. Network Exposure
```
# Command used: netstat -ano
```
Open Ports (Listening):

Port	Service	Risk
22	  SSH	Remote access
135,  445	RPC, SMB	Known exploits (EternalBlue - MS17-010)
3306	MySQL	Database exposed
3389	RDP	Remote desktop, potential BlueKeep
8080, 8443	Tomcat/GlassFish	Web interfaces, possible admin panels
9200, 9300	Elasticsearch	Old version, public access with no auth likely
3000, 3700, 4848	Various	Additional unidentified services

Security Issues:

Too many ports exposed externally

Database port (3306) should not be publicly accessible

Elasticsearch ports (9200, 9300) exposed with no authentication (very dangerous)

SMB port 445 open → Likely vulnerable to EternalBlue

## 5. Potential Privilege Escalation Vectors
Although Jeremie is already an administrator, in a real scenario where a user has limited privileges, these vectors would be worth investigating:

Vector	Description
Unpatched OS	MS17-010 (EternalBlue) likely present
Service Permissions	Weak service ACLs could allow binary replacement
Writable Paths	Check C:\Program Files for weak permissions
Scheduled Tasks	Tasks running with high privileges
Stored Credentials	Look for passwords in config files (e.g., Jenkins, MySQL)
Unquoted Service Paths	Common misconfiguration leading to privilege escalation















