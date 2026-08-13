Project 1 – Linux Remote Administration, User Management and File Permissions

Date Completed: 3 July 2026

Skills Demonstrated
Linux command-line administration
Remote administration using SSH
User and group management
Linux file and directory management
Linux file permissions
VMware virtualization
Role-Based Access Control (RBAC)
Identity and Access Management (IAM)
Access control validation
Project Overview
Objective

The objective of this project was to demonstrate practical proficiency in Linux system administration using the Linux command-line interface (CLI).

Using a Kali Linux administration workstation, I remotely managed an Ubuntu Linux server by creating users and groups, configuring file ownership and permissions, and implementing role-based access control (RBAC).

The project demonstrates practical skills required to administer Linux environments securely and efficiently, reflecting fundamental competencies relevant to IT support, systems administration, and cybersecurity roles.

Lab Environment
Item	Description
Virtualization Platform	VMware Workstation 17
Host Operating System	Windows 11
Administration Machine	Kali Linux
Target Machine	Ubuntu Linux
Command-Line Interface	Bash Terminal
Access Method	Local Terminal / SSH
Project Focus	Linux User Administration, Group Management and Access Control
Scenario

A fictional organisation required two departments — IT and Finance — to have separate access to confidential files.

To simulate this environment, I:

Remotely accessed the organisation's server.
Created separate IT and Finance groups.
Added users to their respective departmental groups.
Created department-specific files.
Assigned appropriate group ownership.
Configured file permissions to restrict access to authorised users.
Validated the security configuration by testing access using multiple user accounts.
Evidence of Practical Work
Task 1 – Establishing SSH Remote Administration

I began by identifying the current user on each machine using the whoami command. I then used ip addr to identify the IP address of the target Ubuntu machine.

Commands Used
whoami
ip addr

The identified IP address was then used to establish an SSH connection from the Kali Linux administration machine to the Ubuntu server.

ssh <username>@<IP-address>
Evidence

Screenshot – Identifying the local user and IP address

Screenshot to be added

Screenshot – Successful SSH connection to the Ubuntu server

Screenshot to be added

Remote access was successfully established, demonstrating practical experience with Linux remote administration using SSH.

Task 2 – Creating Users and Groups

After establishing remote access, I reviewed the existing user accounts by examining the /etc/passwd file.

cat /etc/passwd

I then created two user accounts, Kola and Bimbo, together with two departmental groups, IT and Finance.

Commands Used
sudo groupadd IT
sudo groupadd Finance

sudo useradd Kola
sudo useradd Bimbo

The newly created users and groups were then verified.

Assigning Users to Groups

Each user was assigned to the appropriate departmental group using the usermod command.

sudo usermod -aG IT Kola
sudo usermod -aG Finance Bimbo
Creating Department Files

Department-specific text files were created using the touch command.

touch ITonly.txt
touch Finonly.txt

Initially, both files had permissions that allowed broader access. I tested the configuration by accessing the files using both user accounts.

Evidence

Screenshot – Existing users and newly created accounts

Screenshot to be added

Screenshot – IT and Finance groups

Screenshot to be added

Screenshot – Department-specific files and initial permissions

Screenshot to be added

I then logged in using the different user accounts to demonstrate the initial access configuration.

Task 3 – Restricting File Access by Group

To prevent users outside the IT group from accessing the ITonly.txt file, I changed the group ownership of the file using the chgrp command.

sudo chgrp IT ITonly.txt

I then configured the file permissions using:

chmod 660 ITonly.txt

This configuration allowed the file owner and members of the IT group to read and write to the file while denying access to other users.

Access Validation

I logged into the local machine as Bimbo, who was not a member of the IT group, and attempted to access ITonly.txt.

Access was denied, demonstrating that the configured group-based permissions were working as intended.

Evidence

Screenshot – IT group ownership and permissions

Screenshot to be added

Screenshot – Bimbo receiving access denied

Screenshot to be added

Task 4 – Configuring and Validating Finance File Permissions

I also modified the permissions of Finonly.txt using:

chmod 664 Finonly.txt

This configuration allowed the owner and assigned group to read and modify the file, while other users were granted read-only access.

I then logged into the local machine as Kola and attempted to edit Finonly.txt. As expected, the configured permissions prevented Kola from modifying the file.

I subsequently accessed ITonly.txt as Kola and successfully modified the file, demonstrating that Kola had the appropriate permissions through membership of the IT group.

Finally, I used the cat command from the remote machine to display the contents of both files and verify that only authorised changes had been applied.

Evidence

Screenshot – Finance file permissions

Screenshot to be added

Screenshot – Kola denied write access to Finonly.txt

Screenshot to be added

Screenshot – Kola successfully accessing ITonly.txt

Screenshot to be added

Screenshot – Final file contents and permission validation

Screenshot to be added

Security Controls Demonstrated

This project demonstrated several fundamental Linux security controls:

Security Control	Implementation
Authentication	SSH remote access
Identity Management	Linux user accounts
Group-Based Access	IT and Finance groups
Authorisation	Linux file permissions
Least Privilege	Restricted access based on group membership
Access Validation	Testing using multiple user accounts
File Ownership	chgrp and ownership configuration
Permission Management	chmod
Key Commands Used
whoami
ip addr
cat /etc/passwd
ssh
groupadd
useradd
usermod
touch
chgrp
chmod
cat
Conclusion

This project provided practical experience in performing core Linux system administration tasks through the command-line interface.

The exercises demonstrated the ability to establish remote administration using SSH, manage users and groups, configure file ownership and permissions, and validate access controls using a realistic departmental access-control scenario.

Completing these tasks strengthened my understanding of Linux security principles, user access management, least-privilege access, and system administration practices while reinforcing practical skills relevant to systems administration and cybersecurity roles.

Relevant Cybersecurity Skills

This practical exercise demonstrates skills directly applicable to cybersecurity and SOC environments, including:

Linux system administration
Identity and Access Management (IAM)
User privilege management
Group-based access control
File permission auditing
Access control validation
Least-privilege implementation
Security troubleshooting
Command-line proficiency
Remote administration using SSH
