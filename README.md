# Basic-Employee-Onboarding-AD-RBAC-
Active Directory infrastructure rebuild for a fictional company called “Northstar Medical Group”. Includes domain setup, organizational structure, user provisioning, RBAC implementation, and incident resolution
# Basic Employee Onboarding (AD)(RBAC)

## Problem Statement
The Active Directory environment was disorganized. Users got added manually, randomly, with zero structure. Access was inconsistent, some people had more permissions than they should have, some had less than they needed. Departments weren't properly organized. If someone left the company, the MSP sometimes would forget to disable their account for months. If a new hire needed access, it would take days because nobody knows the process. 
## Solution Overview
I created a new Active Directory domain for the organization. I designed a simple OU structure to organize users, computers, and security groups. I created security groups for departments such as Finance, HR, IT, and Operations. I used a flat role-based access control (RBAC) model, with permissions assigned directly to groups rather than nested groups. User provisioning was secured by removing users from incorrect OUs & security groups and then moving them to their correct places.
## Video Walkthrough
[Add your video walkthrough link placeholder here. You will record this tomorrow and update this link so visitors can see a live demonstration of your lab environment.]

## Tools Used
* Windows Server
* Active Directory Domain Services
* VirtualBox
* UTM
* RBAC
* GitHub

## Project Timeline
* Day 1: Domain creation and domain controller promotion
* Day 2: Organizational unit and security group design
* Day 3: User provisioning and RBAC implementation
* Day 4: Incident response and resolution (NMG-0047)
* Day 5: Documentation and case study packaging

## Key Accomplishments
* Built NMG.com domain from scratch
* Designed department-based OU structure (Finance, HR, IT, Operations)
* Implemented RBAC with security groups mapped to each department
* Provisioned 15 user accounts with consistent naming conventions and attribute standards
* Diagnosed and resolved a multi-cause access issue (wrong OU + missing group membership)
* Documented full incident resolution with root cause analysis
