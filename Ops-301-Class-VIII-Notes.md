# Computer Networking and the 3 A's
### What are the 3 A's?
**Authentication:**
The process by which it can be identified that the user, which wants to access the network resources, valid or not by asking some credentials such as username and password. Common methods are to put authentication on console port, AUX port, or vty lines. 

As network administrators, we can control how a user is authenticated if someone wants to access the network. Some of these methods include using the local database of that device (router) or sending authentication requests to an external server like the ACS server. To specify the method to be used for authentication, a default or customized authentication method list is used. 
**Authorization:**
It provides capabilities to enforce policies on network resources after the user has gained access to the network resources through authentication. After the authentication is successful, authorization can be used to determine what resources is the user allowed to access and the operations that can be performed. 

For example, if a junior network engineer (who should not access all the resources) wants to access the device then the administrator can create a view that will allow particular commands only to be executed by the user (the commands that are allowed in the method list). The administrator can use the authorization method list to specify how the user is authorized to network resources i.e through a local database or ACS server. 
**Accounting: **
It provides means of monitoring and capturing the events done by the user while accessing the network resources. It even monitors how long the user has access to the network. The administrator can create an accounting method list to specify what should be accounted for and to whom the accounting records should be sent. 

AAA implementation: AAA can be implemented by using the local database of the device or by using an external ACS server. 
    local database – If we want to use the local running configuration of the router or switch to implement AAA, we should create users first for authentication and provide privilege levels to users for Authorization. 

    ACS server – This is the common method used. An external ACS server is used (can be ACS device or software installed on Vmware) for AAA on which configuration on both router and ACS is required. The configuration includes creating a user, separate customized method list for authentication, Authorization, and Accounting. 
The client or Network Access Server (NAS) sends authentication requests to the ACS server and the server takes the decision to allow the user to access the network resource or not according to the credentials provided by the user. 

Note – If the ACS server fails to authenticate, the administrator should mention using the local database of the device as a backup, in the method list, to implement AAA.


### Class Questions


1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.
Authentication, Are you who you say you are and can you prove this? Authroization - Are you allowed to be doing this? Did someone grant you permission. Accounting - Think of the government watching everything you do!
2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
The administrator should mention using the local dtatabase of the device as a backup.
3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
It sends authentication requests to the ACS server and the server takes the decision to allow the user access to the network resource or not.


# RADIUS Concepts


# How things work in RADIUS
The client sends the server a RADIUS authentication request. You don't decide what's in the request, the client does. The server doesn't decide what's in the request, the client does. The client is 100% responsible for everything in the request.

# Authentication and a user
The radius server looks at the request and says: Can i do this request?
The answer to that depends on what authentication types you have enabled in the server, what the server can look up in a database, and what is in the request.
The server will then start querying the modules in the authorize section.
At some point, one of the modules will say:
    Yes, I see something in the request I recognize. I can do something!
The module does this by looking in the request for key attributes, such as MS-CHAP-Challenge (for mschap), or CHAP-Challenge (for chap), or EAP-Message (for eap). Or it may just assume it needs to add something to every request.

If the module thinks it has a shot at authenticating the user it'll say:
    I can't authenticate this user now (I was just told to authorize them), but my pal in the Authenticate section can! Hey, set the Auth-Type to me!
If the module doesn't see anything it recognizes, or knows it doesn't need to lookup anything, it does nothing.
At the end of authorize, the server will check if anything set the Auth-Type.
If nothing did, it immediately rejects the request.

### Class Questions
1. What are the benefits of using RADIUS for authentication and authorization? 
Benefits include centralized management, improved security,  scalability, and flexibility.

2. What is RADIUS and what does it stand for?
Remove Authentication Dail-in User Service.

3. Research: What encryption algorithms does RADIUS use?
RADIUS uses various encryption algorithms to secure authentication information. A few are Message Digest 5(MD5), SHA-1, and RC4.