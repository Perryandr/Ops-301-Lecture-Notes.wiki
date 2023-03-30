# Group Policy

### What is it? How does it affect cyber security?
Group Policy is a feature of Windows that facilitates a wide variety of advanced settings that network administrators can use to control the working environment of users and computer accounts in Active Directory. It essentially provides a centralized place for administrators to manage and configure operating systems, applications, and users’ settings.

Group Policies, when used correctly, can enable you to increase the security of user’s computers and help defend against both insider threats and external attacks. Everyone should use group policies on their networks.



### Group Policy Object (GPO)

A Group Policy Object (GPO) is a group of settings that are created using the Microsoft Management Console (MMC) Group Policy Editor. GPOs can be associated with single or numerous Active Directory containers, including sites, domains, or organizational units (OUs). The MMC allows users to create GPOs that define registry-based policies, security options, software installation, and much more.

Examples are
- A group policy object could be used to determine the home page a user sees when they open a web browser.
- Admins can use GPO to define which network-connected printers appear on a list as available. This can be edited per group of users via OU.
- Admins can use GPO to change security protocols and practices, limiting what sites a user visits to how much screen time they get.
- In essence, Admins act like deities to their network via GPOs.


### How Group Policies are Processed
The order in which GPOs are processed affects what settings are applied to the computer and user. The order that GPOs are processed is known as LSDOU, which stands for local, site, domain, and organizational unit. The local computer policy is the first to be processed, followed by the site level to domain AD policies, then finally into organization units. If there happen to be conflicting policies in LSDOU, the last applied policies win out.



### Benefits of Group Policy for Data security
The benefits of Group Policy are not limited solely to security, there are a number of other advantages that are worth mentioning.

- Password Policy: Many organizations are operating with relaxed password policies, with many users often having passwords set to never expire. Passwords that aren’t regularly rotated, are too simple or use common passphrases are at risk of being hacked through brute force. GPOs can be used to establish password length, complexity and other requirements.
- Systems Management: GPOs can be used to simplify tasks that are at best mundane and at worst critically time-consuming. You can save yourself hours and hours of time configuring the environment of new users and computers joining your domain by using GPOs to apply a standardized, universal one.
- Health Checking: GPOs can be used to deploy software updates and system patches to ensure your environment is healthy and up to date against the latest security threats.



### Class questions



- 1. What role does Group Policy play in Windows Active Directory?

It allows admins to play god 

- 2. Name and describe different ways GPOs can benefit security.
It can enforce strong password policies and practices, forcing users to have strong passwords and change them every so often. Admins can also deploy software updates and system patches to fix vulnerabilities.


- 3. How can the acronym “LSDOU” help you figure out which policies are in effect?

The acronym LSDOU is the order of which policies will take affect. It stands for local, site, domain, and organizational unit.

