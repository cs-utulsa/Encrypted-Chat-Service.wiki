# **Work in progress**
This document covers the architecture for adding encryption. We will be using Elliptic Curve Cryptography for this. In order for all classes below to work, modifications will need to be made to all existing classes.   
  
Please see more information about ECC in python [here.](https://pycryptodome.readthedocs.io/en/latest/src/public_key/ecc.html) 

## Data Flow Diagram
  
## Modification of Existing Classes
The chat class will need to be modified to encrypt all messages before they are sent and decrypt all messages as they are received. This will involve calling a method from the encrypt class detailed below. After the server or client classes establish a connection, the chat class must get these values from those classes. Next, the client and server classes. These classes will both be modified the same way. Once a socket connects, they should call a method of the Handshake class. They also must store a private and public key. These keys can be gotten from the Handshake class. Once the chat class gets these keys, they need to be deleted from the client and server classes. 
## Handshake Class
The job of this class is to establish the handshake after a socket has connected. It will be called by the server or client class whenever they establish a connection. This classes constructor should 