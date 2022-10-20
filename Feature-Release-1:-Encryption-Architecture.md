This document covers the architecture for adding encryption. We will be using Elliptic Curve Cryptography for this. In order for all classes below to work, modifications will need to be made to all existing classes.   
  
Please see more information about ECC in python [here.](https://pycryptodome.readthedocs.io/en/latest/src/public_key/ecc.html) 

## Data Flow Diagram
  
## Modification of Existing Classes
The chat class will need to be modified to encrypt all messages before they are sent and decrypt all messages as they are received. This will involve calling a method from the encrypt class detailed below. After the server or client classes establish a connection, the chat class must get these values from those classes. This class should also ask the user before the connection is made what ECC curve they would like to use. Should note to the user they can input default to use the default curve. When this value comes it, it must be checked against the table of acceptable values, found in the link above. It should also have a ECC key object as a field.   
  
Next, the client and server classes. These classes will both be modified the same way. When the chat class calls on them to attempt a connection, it should take an additional argument. This should be a string to hold the encryption curve the user selected. Once a socket connects, they should call a method of the Handshake class. They also must store a ECC key object. this key can be gotten from the Handshake class, which deletes it after the server or client has gotten them. Once the chat class gets this key, they need to be deleted from the client and server classes. They should be stored as private/protected variables in each class. 
## Handshake Class
The job of this class is to establish the handshake after a socket has connected. It will be called by the server or client class whenever they establish a connection. This classes constructor should the curve being used. If this value is default, it should go to 'NIST P-256'. Both ends should agree on using the same curve. If they do not use the same curve, the curve the server class is using will be taken. This value should be agreed on after the handshake. The payloads when agreeing on this value should be encrypted using the value from the handshake.
### Carrying Out the Handshake
When called by either the server class, it should pick a random integer which is a prime number. This prime number should be up to 32 bits long, but at least 16 bits. It should then find the primitive root of our number. The root will be our generator. It should then transmit these two numbers to the connected client. Once the handshake class called by client receives these numbers, it should store them. 
  
Now we have our function. It should be g^x mod p. Next, the server and client ends should both select a private number. This should be an int which will fill in for x in our function. The class called by the server should fill it's randomly generated x in the function and send the client the result. The client end then does the same. 
  
Next, the server side takes the result from the client and fills it in for g in the equation. The result of this equation is our shared secret. The client side does the same for their end. Finally, we have our shared secret number. Please see this [video](https://drive.google.com/file/d/1SDwjdjeUFsphBmNhb0eDddxqM36aBbl3/view?usp=sharing) for a more visual explanation. 
### Generating the Key. 
In order to ensure the security of our messages, we will use our shared secret number to generate a private and public key on both ends. In ECC in python, the method generate, which is for generating a public/private key, takes several parameters. In our case, we want to use our secret number from before as the generator. The result of this being done is both ends of the handshake will have the same key. 
  
Now that both ends have the same key, the class returns the socket. When the client/server gets the key from the class, it should then be deleted. After this, the handshake object should also be stopped.

### Fields, Constructors and Methods
  
class handshake:  
&nbsp;&nbsp;key = None  
&nbsp;&nbsp;encryptCurve = 'NIST P-256'  
&nbsp;&nbsp;gen = None  
&nbsp;&nbsp;prime = None  
&nbsp;&nbsp;x = None  
&nbsp;&nbsp;&nbsp;&nbsp;#Constructor. Takes curve string as argument.  
&nbsp;&nbsp;&nbsp;&nbsp;def __init__(self, curve):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if curve != 'default':  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;encryptCurve = curve  
&nbsp;&nbsp;&nbsp;&nbsp;#handshake method. Takes a socket which is connected and a boolean. True = sever calling,  
&nbsp;&nbsp;&nbsp;&nbsp;#false = client calling. returns the socket after finishing the handshake.  
&nbsp;&nbsp;&nbsp;&nbsp;def handshake(self, socket, boolean):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#TBD  
&nbsp;&nbsp;&nbsp;&nbsp;#curveAgree method. Takes a socket which is connected, the ecc curve passed in the constructor and the   
&nbsp;&nbsp;&nbsp;&nbsp;#Boolean used to determine if this is the client or sever calling. Should use this to decide upon what curve to use,
&nbsp;&nbsp;&nbsp;&nbsp;#see above logic on that. All messages to decide the curve must be encrypted using the shared secret. This could be
&nbsp;&nbsp;&nbsp;&nbsp;#done with a smaller RSA key or something of that sort. Should return curve used.
&nbsp;&nbsp;&nbsp;&nbsp;def curveAgree(self, socket, secret, curve):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#TBD
&nbsp;&nbsp;&nbsp;&nbsp;#ecc method. Takes a socket which is connected, the ecc curve to be used and the secret int that was generated in handshake.   
&nbsp;&nbsp;&nbsp;&nbsp;#Should use this to create the ECC key and return it once it is done. Only called by the handshake method.
&nbsp;&nbsp;&nbsp;&nbsp;def ecc(self, socket, secret, curve):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#TBD
&nbsp;&nbsp;&nbsp;&nbsp;#getkey, returns key. Should delete the key once it has been passed. 
&nbsp;&nbsp;&nbsp;&nbsp;def getKey(self):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return key  
  
## Encrypt Class
This class should be called by chat to encrypt a payload before sending it or decrypt upon receiving it. The constructor should take the ECC key as an argument. It should have a method that takes in the message payload and returns it encrypted. The other method should take a encrypted payload and return it decrypted. These are called by the chat class when sending or receiving messages. 
  
### Fields, Constructors and Methods
class encrypt:  
&nbsp;&nbsp;key = None  
&nbsp;&nbsp;&nbsp;&nbsp;#Constructor. Takes ECC key.  
&nbsp;&nbsp;&nbsp;&nbsp;def __init__(self, ekey):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;key = ekey  
&nbsp;&nbsp;&nbsp;&nbsp;#encrypt method. Takes a string message payload and encrypts it using the key provided. Then, returns the payload  
&nbsp;&nbsp;&nbsp;&nbsp;def encrypt(self, payload):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#TBD    
&nbsp;&nbsp;&nbsp;&nbsp;#decrypt method. Takes a string message payload and decrypts it using the key provided. Then, returns the payload  
&nbsp;&nbsp;&nbsp;&nbsp;def decrypt(self, payload):  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#TBD     
&nbsp;&nbsp;&nbsp;&nbsp;#getkey, returns key.    
&nbsp;&nbsp;&nbsp;&nbsp;def getKey(self):    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return key  
