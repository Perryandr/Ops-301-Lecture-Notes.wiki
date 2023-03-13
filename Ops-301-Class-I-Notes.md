# OSI model
Stands for Open Systems Interconnection.
- Was developed in 1984 by the International Organization for Standardization. 
- Consists of 7 layers and all layers work together to transmit data from one person to another.

### The Seven Layers
They are broken up into two groups, software and hardware layers. There is one layer which is considerd the heart of OSI
Software Layers
- Application
- Presentation Layer
- Session Layer
Heart of OSI
- Transport Layer
Hardware layers
- Network 
- Data Link
- Physical

## Details of Each Layer
1. The physical layer is the lowest of the OSI model. It is responsible for the actual physical connection between devices. It contains information in the form of bits. It is also responsible for transmitting individual bits from one node to the next. When receiving data, this layer will get a signal received and covert it into 1's and 0's. 
Functions of this layer are Bit synchronization, bit rate control, physical topologies, and transmission mode.

2. Data Link Layer
This layer is responsible for the node-to-node delivery of the message. The main function of this layer is to make sure data transfer is error-free from one node to another.  This is divided into two sub layers- The logical link control and media access control (LLC) and (MAC). 
Functions include Framing, physical addressing, error control, flow control and access control.

3. Network Layer
This layer works for the transmission of data from one host to another located in different networks. It takes care of packet routing. The senders and &receivers IP addresses are played in the header by the network layer.
Functions include Routing and Logical addressing.

4. Transport Layer
Provides services to the application layer and takes services from the network layer. The data in transport layer is referred to as segments. IT is responsible for the end to end delivery of the complete message. 
It also provides the acknowledgement of the successful data transmission and re-transmission if errors are found. 
Functions are Segmentation reassembly and service point addressing. 
Services provided are Connection-oriented service and connection-less service.

5. Session Layer
This layer is responsible for the establishment of connection, maintenance of sessions, authentication, and also ensures security. The functions of the session layer are 
- Session establishment, maintenance, and termination
- Synchronization
- Dialog controller

6. Presentation Layer
This layer is also known as the translation layer. The data from the application layer is extracted here and manipulated as per the required format to transmit over the network. Functions here are Translation, encryption/decryption, and compression.

7. Application layer
At the top of the OSI model is the application layer. This layer is implemented by the network applications. These produce the data, which has to be transferred over the network. The layer also services as a window for the application services to access the network and for displaying the information received to the user.
Functions are Network virtual terminal, FTAM-file transfer access and management, mail services, and directory services. 



# Wireshark
### What is it?
Wireshark is a tool used to analyze a network and its traffic. 
It is the most often-used packet sniffer in the world. Three functions it provides are
- Packet capture
- Filtering
- Visualization 


### How is it used?
It has many uses, such as troubleshooting networks that have performance issues. Cybersecurity professionals use it to trace connections, view the contents of suspect network transactions and identify bursts of network traffic. 

### Wireshark's downside 
Wireshark is limited by ones knowledge of networks. It is hard for a user to understand what he or she is looking at. Wireshark cannot grab traffic from all of the other systems on the network under normal circumstances. While Wireshark can show malformed packets and apply color coding, it does not have actual alerts. Wireshark is not an intrusion detection system (IDS). 
Wireshark cannot help with decryption and lastly, it is easy to spoof IPv4 packets. Wireshark cannot tell you if the IP address it finds in a captured packet is real or not. 





