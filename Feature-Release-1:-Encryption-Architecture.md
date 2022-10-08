# _**Work in progress**_
This document covers the architecture for adding encryption. We will be using Elliptic Curve Cryptography for this. In order for all classes below to work, modifications will need to be made to all existing classes.   
  
Please see more information about ECC in python [here.](https://pycryptodome.readthedocs.io/en/latest/src/public_key/ecc.html) 

## Data Flow Diagram
  
## Modification of Existing Classes
The chat class will need to be modified to encrypt all messages before they are sent and decrypt all messages as they are received. This will involve calling a method from the encrypt class detailed below. After the server or client classes establish a connection, the chat class must get these values from those classes. This class should also ask the user before the connection is made what ECC curve they would like to use. Should note to the user they can input default to use the default curve. When this value comes it, it must be checked against the table of acceptable values, found in the link above.  
  
Next, the client and server classes. These classes will both be modified the same way. When the chat class calls on them to attempt a connection, it should take an additional argument. This should be a string to hold the encryption key. Once a socket connects, they should call a method of the Handshake class. They also must store a private and public key. These keys can be gotten from the Handshake class, which deletes them after the server or client has gotten them. Once the chat class gets these keys, they need to be deleted from the client and server classes. They should be stored as private/protected variables in each class. 
## Handshake Class
The job of this class is to establish the handshake after a socket has connected. It will be called by the server or client class whenever they establish a connection. This classes constructor should the curve being used. If this value is default, it should go to 'NIST P-256'. 
### Carrying Out the Handshake
When called by either the server class, it should pick a random integer which is a prime number. This prime number should be up to 32 bits long, but at least 16 bits. It should then find the primitive root of our number. The root will be our generator. It should then transmit these two numbers to the connected client. Once the handshake class called by client receives these numbers, it should store them. 
  
Now we have our function. It should be g^x mod p. Next, the server and client ends should both select a private number. This should be an int which will fill in for x in our function. The class called by the server should fill it's randomly generated x in the function and send the client the result. The client end then does the same. 
  
Next, the server side takes the result from the client and fills it in for g in the equation. This number is our shared secret. The client side does the same for their end. Finally, we have our shared secret number. Please see this [video](https://drive.google.com/file/d/1SDwjdjeUFsphBmNhb0eDddxqM36aBbl3/view?usp=sharing) for a more visual explanation. 
### Generating the Key. 
In order to ensure the security of our messages, we will use our shared secret number to generate a private and public key on both ends. In ECC in python, the method for generating a public/private key takes several parameters. For our private key, we can use a generator. However, it must be in the range between 1 and -1. So, we need to take our shared secret number and divide it by 100. This will be done on repeat until the number is <1. 