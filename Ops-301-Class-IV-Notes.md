# Routing and all its Glory
### What is routing?
Routing is the process of path selection in any network. It establishes basic inter-network communications, implements an addressing structure that uniquely identifies each device. 


### VirtualBox Network Modes
- Not Attached: This mode is useful for testing. You can enable this mode for a short time to emulate unplugging the cable. You can also check whether a DHCP client obtains the IP addresses correctly, whether the appropriate application can resume downloading after link interruption or packet loss, ect. 
- NAT: This mode is enabled for Virtual network adapter by default. A guest OS can access hosts in a physical LAN. The IP address of the VM network adapter is obtained from DHCP and the IP addresses of the network used. 
- NAT Network: This mode is similar to the NAT mode you use for configuring a router. If you use the NAT network for multiple VMs, they can communicate with each other via the network. 
- Bridged Adapter: This mode is used for connecting virtual network adapter to a physical network. A VM network adapter uses the host network interface for network connection. This mode can be used to run servers on VMs that must be fully accessible from a physical LAN. 
- Internal Network: The VMs on this mode are connected to an isolated virtual network.
- Host-only Adapter: This adapter is used for communicating between a host and guests. A VM can communicate with other VMs connected to the host-only network and with the host machine. 
- Generic Driver: This allows you to share the generic network interface. A user can select the appropriate driver to be distributed. 

Each VM has the ability to add 4 network adapters for network and internet connection via the GUI. Most can have a total of 8 network adapters.  




### Class Reading Questions
- 1. Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
Not Attached
- 2. Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
Bridged adapter
- 3. What are the three options of promiscuous mode and what does each do?
Deny: Any traffic not intended for the virtual network is hidden from the VM This is the default.
Allow VMs: All traffic is hidden from the VM network except traffic transmitted to and from other VMs/
Allow All: There are no restrictions on this mode. All traffic is seen.
- 4. What is Port Forwarding?
Is the process of intercepting traffic addressed to the appropriate IP address and port in addition to redirecting that traffic to a different IP address or port. 