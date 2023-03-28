# Active Directory (AD)

## What is it?
Active Directory is Microsoft's directory and identity management service for Windows domain networks. 

AD is made up for a number of different services.
- Active Directory Domain Services (AD DS): the core Active Directory service used to manage users and resources.
- Active Directory Lightweight Directory Services (AD LDS) – a low-overhead version of AD DS for directory-enabled applications.
- Active Directory Certificate Services (AD CS): for issuing and managing digital security certificates.
- Active Directory Federation Services (AD FS): for sharing identity and access management information across organizations and enterprises.
- Active Directory Rights Management Services (AD RMS): for information rights management (controlling access permissions to documents, workbooks, presentations, etc.)


### Fundamental AD features and capabilities include

- A schema that defines the classes of objects and attributes contained in the directory.
- A global catalog that contains detailed information about every object in the directory.
- A query and index mechanism that allows users, administrators, and applications to efficiently find directory information.
- A replication service that disseminates directory data across the network.

The Active Directory schema supports various types of objects like User, Group, Contact, Computer, Shared Folder, Printer, and Organizational Unit, along with a set of descriptive attributes for each object. For example, User Object attributes include information like the user’s name, address, and telephone number.

Active Directory makes use of other security and networking protocols including LDAP (Lightweight Directory Access Protocol), DNS (Domain Name System), and Microsoft’s version of the Kerberos authentication protocol


### AD Domain Services Overview

Active Directory Domain Services is the primary Active Directory service. It is used to authenticate users and to control access to network resources. A server running AD DS is called a domain controller. Most Windows domain networks have two or more domain controllers; a primary domain controller and one or more backup domain controllers for resiliency. During login, users authenticate to a domain controller and are granted access to particular resources based on administratively defined policies.
AD Data Structures

Active Directory stores information about network users (names, phone numbers, passwords, etc.) and resources (servers, storage volumes, printers, etc.) in a hierarchical structure consisting of domains, trees, and forests.

- A domain is a collection of objects (e.g. users, devices) that share the same Active Directory database. A domain is identified by a DNS name like company.com.
- A tree is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com).
- A forest is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.

Objects within a domain can be grouped into organizational units (OUs) to simplify administration and policy management. Administrators can create arbitrary organizational units to mirror functional, geographical, or business structures, and then apply group policies to OUs to simplify administration. OUs also make it easier to delegate control over resources to various administrators.
AD Benefits

### Active Directory provides a variety of functional and business benefits, including:

- Security – Active Directory helps businesses improve security by controlling access to network resources.
- Extensibility – companies can easily organize Active Directory data to align with their organizational structure and business needs.
- Simplicity – administrators can centrally manage user identities and access privileges across the enterprise, helping businesses simplify management and reduce operations expenses.
- Resiliency – Active Directory supports redundant components and data replication to enable high availability and business continuity.


### Class Questions


- 1. What exactly is “Active Directory” and are the key services it provides?
AD is an identity management service built by Microsoft for its Windows domain networks. It is used by a variety of MS products and has third party support features as well.


- 2. What are the differences between a domain, forest, and tree in Active Directory?
Domain is a collection of objects, a tree is a collection of domains, and a forest is one or more frees that share a common schema. In essence, the more devices that are gathered, the bigger it gets. Imagine three levels of unity with each holding more resources and assets with users to operate those.

- 3. How can objects (e.g. users, devices) within a domain be grouped?
They can be grouped into organizational units to simplify admin and policy management. Like how the military is broken unit different units, objects can be broken into groups just the same. 


- 4. Explain the benefits of Active Directory, as you would to a family member.
Active Directory allows IT personnel to provide increased security, simplicity, resiliency and the ability to support the business in all means as it carries out day to day functions. 



