# Virtual Private Cloud (VPC)

## What is a Virtual private cloud?
      A virtual private cloud (VPC) is a secure, isolated private cloud hosted within a public cloud VPC customers can run code, store data, host websites, and do anything else they could do in an ordinary private cloud, but the private cloud is hosted remotely by a public cloud provider.  VPCs combine the scalability and convenience of public cloud computing with the data isolation of private cloud computing.
 
      A public cloud is shared cloud infrastructure. Multiple customers of the cloud vendor access that same infrastructure, although their data is not shared – just like every person in a restaurant orders from the same kitchen, but they get different dishes. Public cloud service providers include AWS, Google Cloud Platform, and Microsoft Azure, among others.
The technical term for multiple separate customers accessing the same cloud infrastructure is "multitenancy" 
A private cloud, however, is single-tenant. A private cloud is a cloud service that is exclusively offered to one organization. A virtual private cloud (VPC) is a private cloud within a public cloud; no one else shares the VPC with the VPC customer.

### How is the VPC isolated from public clouds?
    It isolates computing resources from public computing resources available. The key technologies that allow this are subnets, VLAN and VPN.

Subnets: A subnet is a range of IP addresses within a network that are reserved so that they're not available to everyone within the network, essentially dividing part of the network for private use. In a VPC these are private IP addresses that are not accessible via the public Internet, unlike typical IP addresses, which are publicly visible.
A VPC has a dedicated subnet and VLAN that are only accessible by the VPC customer assigned to it.

VLAN: A LAN is a local area network, or a group of computing devices that are all connected to each other without the use of the Internet. A VLAN is a virtual LAN. Like a subnet, a VLAN is a way of partitioning a network, but the partitioning takes place at a different layer within the OSI model (layer 2 instead of layer 3).

VPN: A virtual private network (VPN) uses encryption to create a private network over the top of a public network. VPN traffic passes through publicly shared Internet infrastructure – routers, switches, etc. – but the traffic is scrambled and not visible to anyone.


### VPC advantages over a public cloud

Scalability: Because a VPC is hosted by a public cloud provider, customers can add more computing resources on demand.

Easy hybrid cloud deployment: It's relatively simple to connect a VPC to a public cloud or to on-premises infrastructure via the VPN. Learn about hybrid cloudsand their advantages.

Better performance: Cloud-hosted websites and applications typically perform better than those hosted on local on-premises servers.

Better security: The public cloud providers that offer VPCs often have more resources for updating and maintaining the infrastructure, especially for small and mid-market businesses. For large enterprises or any companies that face extremely tight data security regulations, this is less of an advantage.


### Class Questions
1. How can one host within a VPC any services that need to be public?
You can set up an internet gateway or a NAT gateway. The NAT gateway would probably be better as it would allow resoruces within the VPC to access the internet while appearing to use a public IP.

2. What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?
Web servers, load balancers, and API gateways.

3. What are the trade-offs of using a VPC vs traditional infrastructure?
Flexibility, scalability, security, and complexity.




