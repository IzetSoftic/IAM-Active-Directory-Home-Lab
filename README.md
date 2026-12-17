# IAM-Active-Directory-Home-Lab
Hands-on Identity and Access Management (IAM) home lab showing Active Directory administration, role-based access control (RBAC), account provisioning, employee offboarding, account lockout troubleshooting, and ServiceNow ticket management.
## Home Lab: Identity & Access Management (IAM)

**Author:** Izet Softic
**Project Status:** Ongoing

## Project description

This project mimics an enterprise Identity and Access Management (IAM) system utilizing Windows Server 2025, Active Directory, Oracle VirtualBox and ServiceNow.

The goal is to gain practical expertise in managing the identity lifecycle, user authentication, role-based access control (RBAC), provisioning of accounts, offboarding of employees, troubleshooting account lockouts, and IT service management.

## Tools and Technologies

- Windows Server 2025 Edition
- Active Directory Domain Service (AD DS)
- Oracle VirtualBox
- ServiceNow
- Management of Group Policy
- Active Directory Module for Windows PowerShell
- Command Prompt
- DNS

### Lab Environment

- Virtualization > Oracle VirtualBox
- Virtual Machine > IAM-DC01
- Windows Server 2025 Standard Evaluation Operating System
- Installation Type > Desktop Experience
- RAM > 4 GB
- Processors > 2 vCPU
- Storage > 80 GB
- Network > NAT
- Ticketing System > ServiceNow
- Directory Service > Active Directory
- Domain > iamlab.test

## 1.  Deploying a Virtual Machine

Set up one virtual machine in Oracle VirtualBox to include the enterprise identity management environment.

**Config Path:**

Oracle VirtualBox > New > Create Virtual Machine > Assign Hardware > Choose Windows Server ISO > Finish

The virtual machine was given 4 GB of RAM, two virtual processors and 80 GB of storage.

## 2.  Incident Creation in ServiceNow

Create a ServiceNow Personal Developer Instance to emulate enterprise IAM support ops.

Created incident for simulated Active Directory account lock out

**Path to configuration:**

ServiceNow > All > Incidents > New > Enter Incident Details > Submit

## Incident Details

- Incident Number > INC0010001
- Short Description > User Unable to Login - Account Locked Out in AD
- Urgency > 2 - Medium
- Impact > 3 - Low
- Priority > 4 - Low
- New > Initial State

### Incident Scenario

A simulated employee was unable to log into their Windows workstation after several unsuccessful login attempts. It was suspected of an AD account lockout and required inquiry.

Testing of account lockouts and incident resolution is outstanding.

## 3.  Install Windows Server

Installed Windows Server 2025 Standard Evaluation (Desktop Experience) with Oracle VirtualBox.

Renamed the server to IAM-DC01 in anticipation of it being the principal domain controller.

**Path of Configuration:**

Server Manager > Local Server > Computer Name > Change > IAM-DC01 > Restart

## 4.  Installing Active Directory Domain Services

Use Server Manager to deploy Active Directory Domain Services to provide centralized identity management, authentication, and access control.

Path to Configuration:

Server Manager > Manage > Add Roles and Features > Role Based Installation > Select Server > Active Directory Domain Services > Add Features > Install

### Components installed

- Active Directory Domain Services (AD DS)
- Group Policy Management Console
- RSAT (Remote Server Administration Tools)
- Active Directory PowerShell Module
- Active Directory Admin Center

## 5.  Configure Domain Controllers

I created a new Active Directory forest and promoted IAM-DC01 to a Domain Controller.

**Configuration Path:**

Server Manager > Notifications > Promote This Server to a Domain Controller > Add a New Forest > Configure Domain Options > Review Options > Install > Restart the Server

### Configuring the Domain

- Server Name > IAM-DC01
- Deployment Type > New Forest
- iamlab.test > Root Domain
- NetBIOS Domain Name > IAMLAB
- Windows Server 2025 > Forest Functional Level
- Domain Functional Level > Windows Server 2025
- DNS Server > Enabled
- Global Catalog > Is enabled
- DNS Delegation > Off
- Deployment Status > Done

## 6.  Security Groups and Organizational Units

Created organizational units to replicate an enterprise department structure and organize employee identities.

Path to configuration:

Server Manager > Tools > Active Directory Users and Computers > iamlab.test > Right Click > New > Org. Unit

### Organization Unit

- Workers > IT
- Employees > H.R.
- Finance > Employees
- Employees > Sales
- Disabled Accounts > Employees
- Groups of security

### Make a Security Group

Formed departmental security groups as the foundation for role-based access control.

**Configuration Path:**

Active Directory users and computers > Security Groups > Right Click > New > Group > Configure Security group > OK

### Security Groups

- IT_Users > IT
- HR_Users > Human Resources
- Finance > Finance_Users
- Sales_Users > Sales

#### New User Registration

Created four employee accounts simulated from various departments.

**Path to configuration:**

Active Directory Users and Computers > Employees > Select Department > Right Click > New > User > Set User Information > Set Password > Finish

### Accounts for Employees

- John Smith > jsmith > IT_Users
- Sarah Johnson > sjohnson > HR_Users
- Michael Brown > mbrown > Finance_Users
- Emily Davis > edavis > Sales_Users

### Set up security group

**Path of Configuration:**

Active Directory Users and Computers > Select User > Properties > Member Of > Add > Select Security Group > Verify Names > Apply > OK

Assigned personnel to departmental security groups based on organizational functions.

## 7.  Account Lockout Policies

Establish an Active Directory account lockout policy to guard against repeated failed authentication attempts.

**Where to configure:**

Server Manager > Tools > Group Policy Management > Forest > Domains > iamlab.test > Default Domain Policy > Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy

### Policy settings

- Account lockout threshold > 5 unsuccessful attempts
- Account Lockout Time > 10 minutes
- Reset Account Lockout Counter > 10 mins

### Application of policy

Start > Command Prompt > Run as Admin

The command is :

gpupdate /force

#### Considering the Policy

Command:

net accounts /domain

Validated and implemented the domain account lockout policy successfully.

## 8.  Configuring password policy

Configure domain password policies to enhance authentication security in the simulated business environment.

**Path to Configuration:**

Server Manager > Tools > Group Policy Management > Domains > iamlab.test > Default Domain Policy > Edit > Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Password Policy

#### Password policy configuration

- Require Password History > 24 Passwords
- Maximum Password Age > Not Configured
- Minimum password age > 1 days
- Password length minimum > 14 characters
- Password Complexity > On
- Reversible Encryption > Off

### Application and verification of the Policy

Open Command Prompt as an administrator.

Commands:

gpupdate /force
net accounts /domain

Implemented password policy and checked password length, age and history settings.

## 9.  Employee Lifecycle Management (JML)

Implemented a simulated Joiner, Mover, Leaver (JML) lifecycle to showcase enterprise identity administration and access control.

### 9.1 Joiner (Employee Hiring)

Created a new employee account for Michael Davis. Simulated new hire onboarding.

### Employee Data

- Employee Name > Michael Davis
- Username > mdavis
- Department > IT Department
- IT_Users > Security Group
- Change Password at Next Logon > Enabled

**How to make an account:**

Active Directory Users and Computers > Employees > IT > Right-Click > New > User > Fill in Employee Information > Set Password to Temporary > User Must Change Password at Next Logon > Finish

**Assign Security Group:**

Michael Davis > Properties > Member Of > Add > IT_Users > Check Names > Apply > OK

### Results of onboarding

- Created Employee Account > Done
- Completed OU Assignment by Department
- Temporary Password Configuration > Done
- Enable Password Change Requirement > Yes
- Assigned Security Group > Completed

Provisioned a new employee account successfully and added to departmental group membership.

### 9.2 Employee Transfer (Transferee)

Simulated Michael Davis moving from IT department to Finance department.

**Organizational Unit Change:**

Active Directory Users and Computers > Employees > IT > Michael Davis > Right Click > Move > Finance > OK

**Changes to Access:**

Michael Davis > Properties > Member Of > IT_Users > Remove > Add > Finance_Users > Check Names > Apply > OK

### Changes in Access

- Department > IT - Previous
- New Department > Finance
- IT_Users Membership > Removed
- Finance_Users Membership > Added
- Domain Users Membership > Kept

Followed the concept of least privilege and removed the superfluous departmental group membership before assigning the new position to the individual.

### 9.3 Leaver (Employee Offboarding)

Simulated Michael Davis departing the organization and deactivated the Active Directory account and revoked access.

### Creation of Disabled Accounts OU

Active Directory Users and Computers > Employees > Right-Click > New > Organizational Unit > Disabled Accounts > OK

### Deactivating Your Account

AD Users and Computers > Employees > Finance > Michael Davis > Right-Click > Disable Account > OK

### Canceling Access

Michael Davis > Properties > Member Of > Finance_Users > Remove > Apply > OK

### Relocating Accounts

Michael Davis > Right Click > Move > Disabled Accounts > OK

### Confirming your account

Disabled Accounts > Michael Davis > Properties > Account > Check Disabled Status

Michael Davis > Properties > Member Of > Confirm Removal from Departmental Group

### Offboarding Outcomes

- Active Directory Account > Disabled (account)
- Finance_Users Memberships > Deleted
- Maintained > Domain Users Membership
- Location of Accounts OU > Disabled
- Status of Account > Verified
- Group Membership > Verified

Successfully completed the simulated Active Directory employee off boarding process.

## 10.  ServiceNow Employee Off-Boarding

Created custom ServiceNow catalog item to replicate corporate employee off boarding requests and to track accomplished Active Directory access revocation activities.

#### 10. Create Catalog Item

**Path for configuration:**

ServiceNow > All > Service Catalog > Catalog Definitions > Maintain Items > New > Catalog Item

#### Catalog configuration

- Name > Employee Offboarding
- Catalog > Services Catalog
- Category > How can we assist?
- Active > Yes
- Short Description > Employee Offboarding - Deactivate Active Directory Access

### 10.2 Variables in the Catalog

Create obligatory variables to gather employee information for offboarding requests.

**Location of Configuration:**

New > Employee Offboarding > Variables > Setup Variable > Submit

### Variable 1 (a)

- Question > Name of employee
- Type > SingleLine
- Name > employee_name
- Order > 100
- Required > True

### Variable 2

- Question > User name
- Type > One Line Text
- employee_username > Full Name
- Order > 200
- Required > True

### Variable 3

- Department > Question
- Type > Single Line Text
- > department_name
- Order > 300
- Mandatory > True

### Variable 4.

- Question >  Termination Date
- Date > Type
- Name > end_date
- Order > 400
- Required > Yes

Configured 4 required catalog variables successfully to capture employee off boarding information.

### 10.3 Submitting Requests

**Request URL**

Employee Offboarding > Give It A Try > Fill In Employee Details > Place Order > Checkout

### Request Info

- Name of employee > Michael Davis
- Username > mdavis
- Department > Finance
- Termination Date > 16 Dec 2026
- Request Number > REQ0010001
- Requested Item > RITM0010001

### 10.4. Processing and Documenting Requests

**Management of Requests Route:**

ServiceNow > All > Requests > REQ0010001 > Requested Items > RITM0010001

Reviewed the employee information submitted and documented the Active Directory offboarding actions already accomplished in the lab.

### Work Notes Documented

- Disable Active Directory account
- Removal of security groups for departments
- Move account to OU Disabled Accounts
- Further authentication of group membership
- Offboarding finalization

### 10.5 Item requested is closed

**Closing Path:**

RITM0010001 > Work Notes > Post > State > Closed Complete > Update

### Status of Requested Item

- Requested Item > RITM0010001
- Catalog Item > Offboarding Employee
- Final State > Closed Complete

### 10.6 Closure of Parent Request

**Closure Path:**

ServiceNow > All > Requests > REQ0010001 > Request State > Closed Complete > Update

### Final Request State

- Request No > REQ0010001
- Approval > Approved
- Request State > Closed Complete
- Requested Item > RITM0010001
- Item State Requested > Closed Complete

Simulated employee offboarding request logged and closed successfully in ServiceNow.

## 11.  Skills Showcased

- Access & Identity Management (IAM)
- Active Directory Administrator
- Identity Lifecycle Management
- Joiner, Mover, Leaver (JML) Process
- User Account Creation
- Removal of User Accounts
- Fundamentals of Role-Based Access Control (RBAC)
- Least Privilege Principle
- Security Group Management
- Organizational Unit Management
- Group Policy Management
- Password policy settings
- Configuring Account Lockout Policy
- Incident Management in ServiceNow
- Configuration of ServiceNow Catalog Item
- Service Request Management
- Revoking Access
- Tech Docs
- Administration of Windows Server
- Virtualization

## 12.  Project Progress

### Tasks Accomplished

- [x] Deploy virtual machine
- [x] Install Windows Server
- [x] install Active Directory
- [x] Configure Domain Controller
- [x] Create organizational unit
- [x] Creating a user account
- [x] Create security group
- [x] Security group memberships
- [x] Configuration of account lockout policy
- [x] Check account lockout policy
- [x] Configure password policy
- [x] Verify password policy
- [x] New employee orientation
- [x] Move employee to another department
- [x] Offboarding of employee
- [x] Log incident in ServiceNow
- [x] Catalog Item Creation in ServiceNow
- [x] ServiceNow catalog item variable setup
- [x] Submit ServiceNow offboarding request
- [x] Item closure requested by ServiceNow
- [x] Close ServiceNow Parent Request.

### Tasks Still To Do

- [ ] Simulate account lockout
- [ ] Unlock account and close incident
- [ ] Configure resource permissions
- [ ] Testing role-based access control
- [ ] Screenshot sorting
- [ ] Documentation of the final project

## 13.  Screenshots and Proof

This repository will include screenshots and supporting documentation of the project that demonstrates the configuration, implementation and verification of each IAM scenario.

## Disclaimer

This project was performed in a personal home lab environment employing fake employee identities and a non-production environment for educational and professional growth.

