# 🖥️ Active Directory Lab -- Windows Server 2022 + Windows 11 Pro

## 📌 Project Overview

This lab simulates a small enterprise IT environment using:

-   Windows Server 2022 (Domain Controller)
-   Windows 11 Pro (Domain-joined client)
-   Oracle VirtualBox
-   Internal isolated virtual network

The objective was to:

-   Deploy Active Directory Domain Services (AD DS)
-   Configure DNS
-   Create Organizational Units (OUs)
-   Create and manage domain users
-   Join a Windows 11 machine to the domain
-   Implement Group Policy restrictions
-   Simulate onboarding and endpoint control in an enterprise
    environment

------------------------------------------------------------------------

# 🧱 Lab Architecture

## Host Machine

-   Windows (Physical PC)

## Virtual Machines

  VM                    Role                      IP Address
  --------------------- ------------------------- ------------
  Windows Server 2022   Domain Controller + DNS   10.0.0.10
  Windows 11 Pro        Domain-joined client      10.0.0.20

## Network Type

-   VirtualBox Internal Network
-   Fully isolated from host machine
-   No impact on physical network

------------------------------------------------------------------------

# ⚙️ Step 1 -- Install Windows Server 2022

## Resources Allocated:

-   4 GB RAM
-   2 CPUs
-   60 GB storage

After installation:

1.  Configured static IP:
    -   IP: 10.0.0.10
    -   Subnet: 255.255.255.0
    -   No default gateway (isolated network)
    -   DNS: 10.0.0.10

Verified configuration using:

    ipconfig

------------------------------------------------------------------------

# 🏢 Step 2 -- Install Active Directory Domain Services

In Server Manager:

1.  Add Roles and Features
2.  Select Role-based installation
3.  Choose Active Directory Domain Services
4.  Accept required features (DNS Server, Group Policy Management tools)

After installation:

Selected: Promote this server to a domain controller

------------------------------------------------------------------------

# 🌐 Step 3 -- Create New Domain

Created a new forest:

    lab.local

-   DNS installed automatically
-   Ignored DNS delegation warning (expected in isolated lab)
-   Set Directory Services Restore Mode (DSRM) password

Server rebooted and logged in as:

    LAB\Administrator

------------------------------------------------------------------------

# 📂 Step 4 -- Create Organizational Units (OUs)

Opened:

Active Directory Users and Computers

Created under lab.local:

-   workstations
-   EmployeeUsers

Purpose: - Logical separation of computers and users - Allow scoped
Group Policy application

------------------------------------------------------------------------

# 👤 Step 5 -- Create Domain User

Inside EmployeeUsers OU:

Created user: - Username: ralvarez - UPN: ralvarez@lab.local - Password
set (non-expiring for lab purposes)

This simulates onboarding a new employee.

------------------------------------------------------------------------

# 🖥️ Step 6 -- Install Windows 11 Pro VM

Allocated: - 4--6 GB RAM - 2 CPUs - 60 GB storage - UEFI + TPM 2.0
enabled - Same Internal Network (LabNet)

Configured static IP:

-   IP: 10.0.0.20
-   Subnet: 255.255.255.0
-   DNS: 10.0.0.10

Verified connectivity:

    ping 10.0.0.10
    nslookup lab.local

------------------------------------------------------------------------

# 🔗 Step 7 -- Join Windows 11 to Domain

On Windows 11:

1.  System → About → Advanced system settings
2.  Computer Name tab → Change
3.  Joined domain:

```{=html}
<!-- -->
```
    lab.local

Used credentials:

    LAB\Administrator

After restart:

Logged in as:

    LAB\ralvarez

Confirmed successful domain authentication.

------------------------------------------------------------------------

# 🧠 Step 8 -- Configure Group Policy (User Restrictions)

## Create GPO

1.  Open Group Policy Management
2.  Right-click EmployeeUsers OU
3.  Create new GPO: Employee Restrictions
4.  Link to OU

## Disable Control Panel

Navigate to:

User Configuration → Administrative Templates → Control Panel

Enabled: Prohibit access to Control Panel and PC settings

## Block Microsoft Edge

Navigate to:

User Configuration → Administrative Templates → System

Enabled: Don't run specified Windows applications

Added: msedge.exe

------------------------------------------------------------------------

# 🔄 Step 9 -- Apply and Test Policy

On Windows 11:

    gpupdate /force

After re-login:

Verified: - Control Panel blocked - Microsoft Edge prevented from
launching

------------------------------------------------------------------------

# 🧪 What This Lab Demonstrates

-   Active Directory deployment
-   DNS configuration
-   Domain join process
-   OU structure design
-   Centralized identity management
-   Group Policy enforcement
-   Enterprise-style endpoint restriction
-   User lifecycle simulation (onboarding)

------------------------------------------------------------------------

# 🎯 Skills Demonstrated

-   Windows Server Administration
-   Active Directory Configuration
-   DNS Setup and Validation
-   Group Policy Management
-   Domain Join Troubleshooting
-   Virtual Network Configuration
-   Enterprise IT Workflow Simulation

------------------------------------------------------------------------

# 📈 Future Improvements

-   Create security groups (Finance, HR, IT)
-   Map network drives via GPO
-   Deploy shared folders
-   Implement password policies
-   Simulate account lockout scenarios
-   Add DHCP role
-   Create secondary domain controller
