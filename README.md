# Active Directory Lab: STARK.local Domain

## Project Overview
This project is a hands-on Active Directory (AD) lab environment built using virtual machines (VMs) to simulate a corporate domain setup. The domain is named `STARK.local` and includes organizational units (OUs) for different departments, user accounts, and administrative configurations. It's designed for learning and testing AD concepts, such as user management, group policies, and domain administration.

The lab uses:
- **Windows Server** (configured as the domain controller).
- **Windows 10 Pro VMs** as client machines joined to the domain.

This setup helps in understanding real-world Active Directory deployments, security best practices, and troubleshooting.

## Features
- **Domain Configuration**: Custom domain `STARK.local` with a primary domain controller.
- **Organizational Units (OUs)**:
  - **Engineering**: For engineering team users.
  - **Management**: For management-level users.
  - **IT**: Contains administrator users with elevated privileges.
- **User Management**: Multiple user accounts distributed across OUs, including standard users and admins.
- **Group Policies**: Basic policies applied to OUs for access control and settings (expandable for further experimentation).
- **VM-Based Lab**: Fully virtualized for easy setup, teardown, and portability.

## Prerequisites
- Virtualization software (e.g., VMware Workstation, VirtualBox, or Hyper-V).
- ISO files for Windows Server and Windows 10 Pro.
- Basic knowledge of networking and Windows administration.

## Setup Instructions
1. **Create VMs**:
   - Set up a Windows Server VM (e.g., 4GB RAM, 2 CPUs, 60GB HDD).
   - Set up one or more Windows 10 Pro VMs (e.g., 2GB RAM, 1 CPU, 40GB HDD).

2. **Install and Configure Domain Controller**:
   - Install Windows Server on the server VM.
   - Promote it to a domain controller via Server Manager: Add Roles > Active Directory Domain Services.
   - Create a new forest with domain name `STARK.local`.
   - Configure DNS and DHCP as needed.

3. **Create Organizational Units**:
   - Open Active Directory Users and Computers (dsa.msc).
   - Create OUs: Right-click domain > New > Organizational Unit.
     - Engineering
     - Management
     - IT

4. **Add Users**:
   - In each OU, create user accounts (e.g., admin in IT OU with Domain Admin privileges).
   - Assign passwords and enable accounts.

5. **Join Client VMs to Domain**:
   - On Windows 10 VMs, go to System Properties > Change Settings > Join domain `STARK.local`.
   - Use domain credentials to log in.

6. **Testing**:
   - Verify user logins, apply sample Group Policy Objects (GPOs) to OUs.
   - Test access controls, shares, and permissions.

## Learning Outcomes
- Hands-on experience with AD deployment.
- Understanding of OUs, users, groups, and policies.
- Skills in VM management and network configuration.

## Future Enhancements
- Implement Group Policy for password policies or software deployment.
- Add PowerShell scripts for automation.
- Integrate with Azure AD for hybrid setup.

## Contributing
Feel free to fork this repo and submit pull requests for improvements or additional scripts.

## Contact
Created by BALAJI. Connect on LinkedIn:www.linkedin.com/in/bodicharla-balaji.
