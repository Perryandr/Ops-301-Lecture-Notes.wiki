# Network Address Translation
### What is it?
The idea of NAT is to allow multiple devices to access the internet through a single public address. NAT is a process in which one or more local |IP address is translated into one or more Global IP address and vice versa in order to provide internet access to the local hosts. Also, it does the translation of port numbers in the packet that will be routed to the destination. It then makes corresponding entries of IP address and port number in the NAT table. NAT generally operates on a router or firewall. 

### What happens if NAT runs out of IP addresses?
If NAT runs out of addresses, i.e., no address is left in the pool configured then the packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent. 

### Why mask port numbers?
Suppose, in a network, two hosts A and B are connected. Now, both of them request for the same destination, on the same port number, say 1000, on the host side, at the same time. If NAT does only translation of IP addresses, then when their packets will arrive at the NAT, both of their IP addresses would be masked by the public IP address of the network and sent to the destination. Destination will send replies to the public IP address of the router. Thus, on receiving a reply, it will be unclear to NAT as to which reply belongs to which host (because source port numbers for both A and B are the same). Hence, to avoid such a problem, NAT masks the source port number as well and makes an entry in the NAT table. 

### NAT inside and Outside addresses
- Inside local address – An IP address that is assigned to a host on the Inside (local) network. The address is probably not an IP address assigned by the service provider i.e., these are private IP addresses. This is the inside host seen from the inside network. 
     
- Inside global address – IP address that represents one or more inside local IP addresses to the outside world. This is the inside host as seen from the outside network. 
     
- Outside local address – This is the actual IP address of the destination host in the local network after translation. 
     
- Outside global address – This is the outside host as seen from the outside network. It is the IP address of the outside destination host before translation. 
     
## Types of NAT 

- Static NAT - In this, a single unregistered (Private) IP address is mapped with a legally registered (Public) IP address i.e one-to-one mapping between local and global addresses. This is generally used for Web hosting. These are not used in organizations as there are many devices that will need Internet access and to provide Internet access, a public IP address is needed. 

- Dynamic NAT – In this type of NAT, an unregistered IP address is translated into a registered (Public) IP address from a pool of public IP addresses. If the IP address of the pool is not free, then the packet will be dropped as only a fixed number of private IP addresses can be translated to public addresses. 


- Port Address Translation (PAT) – This is also known as NAT overload. In this, many local (private) IP addresses can be translated to a single registered IP address. Port numbers are used to distinguish the traffic i.e., which traffic belongs to which IP address. This is most frequently used as it is cost-effective as thousands of users can be connected to the Internet by using only one real global (public) IP address. 
 

## Pros and Cons
### Pros
- NAT conserves legally registered IP addresses.
- It provides privacy as the device’s IP address, sending and receiving the traffic, will be hidden. 
- Eliminates address renumbering when a network evolves. 
 
### Cons
- Translation results in switching path delays. 
- Certain applications will not function while NAT is enabled. 
- Complicates tunneling protocols such as IPsec. 
- Also, the router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 




### Class Questions
- 1. What is the main purpose for implementing NAT on a network?
To allow multiple hosts function on a network from one IP address.
- 2. At what layer of the OSI model does NAT happen?
Layer 3 because it modifies the IP header.
- 3. What happens to packets when NAT runs out of addresses in the pool of available IPs?
The packets will be dropped and an ICMP host unreachable packet to the destination is sent.
- 4. What disadvantage does using NAT pose for routers?
Complicates tunneling protocols such as IPsec. Also, router shouldn't tamper with port numbers but it has to because of NAT.
