# Windows Domain
### What is it?
A domain controller is a device used to control the flow of devices on its domain. They are not intended for home users. Domains differ from networks in one way, normal networks aren't controlled from one device. They are joined as equals
They provide network administrators with a way to manage a large number of Pcs and control them from a centralized place. One or more servers, AKA domain controllers, have control over the domain and the computers on it. Network admins can change group policy settings on the domain controller. Each computer on the domain will receive the settings from the domain controller. These settings will override any local settings the users may have set on their desktops.


Domains are generally made up of computers on the same local network. However, computers joined to a domain can continue communicating with their domain controller over VPN or Internet connection. This allows businesses and schools to remotely manage laptops they provide to their employees and students. When a computer is joined to a domain, it doesn’t use its own local user accounts. User accounts and passwords are managed on the domain controller. When you log into a computer on that domain, the computer authenticates your user account name and password with the domain controller. This means you can log in with the same username and password on any computer joined to the domain.


Domains limit what you can do on your PC. When your computer is part of a domain, the domain controller is in charge of what you can do. This is why they’re used on large corporate and educational networks — they provide a way for the institution that provides the computers to lock them down and centrally administer them.







### Class Questions


1. Explain the role of a Domain Controller?
To set and control how the devices operate on its domain. It is the heart and brain of that specific network. 


2. What is the benefit of being able to login with the same username and password on any computer joined to the domain? What are the security risks?
It makes it easier to work from different stations. The security risks are much greater. A person can infect a device one at a time, ensuring its infection is spread without triggering IDS or having to attack a firewall. 


3. Describe how group policies are used in domains?
Group policies are set up on the domain controller. These are in turn, pushed out to the network. These policies will override any set on each individual device.


4. In what other ways can you think of that domains could be used beyond what was presented in the reading?
They can be used to push updates, probably pick what software is installed on a device. For criminals, it can be used to create bot nets for attacks or DDos, for sniffing and capturing packets, maybe even spreading viruses and other malware. 

