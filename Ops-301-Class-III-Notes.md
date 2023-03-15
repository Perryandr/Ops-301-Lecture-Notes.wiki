# Network Segmentation

## CIDR Block Notation

### What is it?
CIDR block is a range of IP addresses. IPv4 address is usually represented as four 8-bit decimal numbers or octets separated by dots.
- Example - 192.168.0.1. 
Networks are separated into classes A/B/C and respectively are 255.0.0.0 - 255.255.0.0 - and 255.255.255.0. You can and will see this followed by a /#. This tells you how many bits make up the mask. So a network IP that has /16 at the end will look like 255.255.0.0. Thus giving the available # of IP addresses to be 0-255.0-255. Increasing or decreasing the / will give the network more or less to work with, depending on the needs. 

This in a nutshell is CIDR notation.


### Class questions

 1- What is CIDR notation? a CIDR block?
 CIRD is a way to represent the CIRD block. CIRD is a range of available addresses to a network. 

 2- How many octets are found in an IPv4 address?
 4 divided by a (.) between them. 

 3- Setting binary aside and using the decimal system, what is the range of numbers found in an octet?
 0-255

 4- What does the final digit after the “/” represent in an IPv4 address? 
 How many bits make up the mask.

 5- How many IP addresses are in the CIDR block 10.0.0.0/24? 
256 available addresses.


## Network Segmentation
### What is it?
Network segmentation is when different parts of a computer network are separated by devices such as bridges, switches, and routers. It is a discipline and a framework that can be applied in the data center and on facility premises.

### Key benefits
- Limiting access privileges to those who truly need it.
- Protecting the network from widespread cyberattacks.
- Boosting network performance by reducing the number of users in specific zones.

### Why is Network Segmentation Important? 
Firewalls are overwhelmed with all they must do. Real-time learning behavioral analytics to cookies for user experience. Firewalls follow strict rules, but they do not have the power to do everything to protect our networks. Firewalls can also become outdated quickly. 
Dividing systems and services can help reduce the damage done if someone penetrates the firewall. This allows a small breach to remain small. 

### Types of Network Segmentation
- Users: Users are a network all by themselves. You want to ensure correct access control on the users. Privilege levels should be based on the user's role in the switching administration. The less people that have administration rights, the better. 
- Screened Subnet: This includes the sub-networks that expose externally facing systems, where handshakes take place on the network. Examples could be websites that are designed for the public to see. 
- Guest network: Guest Wi-Fi should be separate from business Wi-Fi. Guests will come and go, giving them access to company network is a free pass for hackers and criminals alike.
- IT Workstations: Dev network zone for IT. This is where IT staff do non-administrative work and should be segmented for testing. 
- Servers by Department: Do department servers need to talk to one another? Create a public drive and a private drive, and then segment access on the private drives to those within each team or department. This can limit the crawl of malware.
- VoIP/Communications: Placing communications on their own network boosts performance and enhances quality. 
- Traditional Physical Security: Cameras, guards, ID scanners, ect.


### Who needs Network Segmentation?
Everyone running internal systems need it. The bigger and more complicated the architecture, the more important the need for network segmentation. 


### Class questions
1- In your own words, describe network segmentation.
Network segmentation is a way to breakup the network into compartments. This allows performance to increase, troubleshooting can be done quicker as isolating a problem can be faster, and prevents small breaches and harm from running out of control. 

2- Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?
I disagree. Once a firewall is breached, the attacker has free range if the network isn't broken up into groups. Firewalls may have strict rules, but they can be outdated and don't guard from social engineering attacks that take place via email, phone, text, or just social chitchat in the world.

3- What is a screened subnet?
It refers to a network architecture where a single firewall is used with three network interfaces. 

4- Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?
Traditional physical security.
