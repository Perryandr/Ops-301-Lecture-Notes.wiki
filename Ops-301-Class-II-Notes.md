# Port Scanning

### What is port scanning?
A port scanner is a computer program that checks network ports for one of three possibilities. 
- Open
- Closed
- Filtered
Port scanner sends a network request to connect to a specific TCP or UDP port and records the response. In essence, it sends a packet to check a port status. 


### Why do we scan ports?
- check for open ports and vulnerabilities
- Helps engineers diagnose a network issue or application connectivity issue, or helps attackers find possible ports that they can use to infiltrate your network. 




1. What is a port? 
A port is a virtual location where networking communication starts and ends. 
2. What does a port scanner send to a port to check the current status?
A packet.
3. When a port scanner sends a request to connect, what are the three possible responses?
Open/closed/filtered
4. What is the difference between TCP and UDP?
TCP is Transmission Control Protocol and UDP is User Datagram Protocol. They both operate on the transport layer. TCP guarantees reliable delivery of data in the correct order. UDP is a connection-less protocol that doesn't guarantee delivery or order of data. 
TCP is more reliable but has more overhead, UDP is faster and just less reliable. The choice between the two depends on specific needs of the application.


List and describe the ports used for the following:
- Telnet - port 23. Telnet uses TCP to establish remove access and control over devices on a network. Data is sent in plain text and is not secure.
- SSH - TCP 22 used to securely remote into other VM's. 
- DNS - port 53. it is UDP and TCP traffic port. DNS is used to attach names to ip addresses when searching on the internet. 
- SMTP - port 25. Used to send and receive email on the internet. Operates on the TCP. 
- HTTP - port 80. Used to establish a connection between client and server, transferring data over the internet. It is not secure
- HTTPS - port 443. It is used for securely transmitting data over the internet. Port 8443 is also used for HTTPS and acts as a back up if 443 is unavailable. Port 9443 acts as a HTTPS as well, but is mainly used for administrative purposes, such as managing a web server.
- RDP - port 3389. Is used to connect to a different device and access its desktop. Developed by MS and is not encrypted by default. Information can be intercepted and read. 
- Ping - Does not use a port as it operates on the network layer. It does use a type and code field within packet header to identify the type of message that is being sent. Ping can work on any port that allows ICMP traffic. Some firewalls have this disabled by default and it must be activated. 
 