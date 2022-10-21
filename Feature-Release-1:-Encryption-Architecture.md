This document covers the architecture for adding encryption. We will be using Elliptic Curve Cryptography for this. In order for all classes below to work, modifications will need to be made to all existing classes.   
  
Please see more information about ECC in python [here.](https://pycryptodome.readthedocs.io/en/latest/src/public_key/ecc.html) 

## Data Flow Diagram
![Feature Release 1_ Handshake DFD (1)](https://user-images.githubusercontent.com/56270807/197268849-b5b5fc7d-d430-461e-96e5-f599a7327a4a.png)
![Feature Release 1_ Encrypt DFD](https://user-images.githubusercontent.com/56270807/197268856-2b55f29e-f88c-43c6-a924-bf95441c235f.png)
  
## Modification of Existing Classes
The chat class will need to be modified to encrypt all messages before they are sent and decrypt all messages as they are received. This will involve calling a method from the encrypt class detailed below. After the server or client classes establish a connection, the chat class must get these values from those classes. This class should also ask the user before the connection is made what ECC curve they would like to use. Should note to the user they can input default to use the default curve. When this value comes it, it must be checked against the table of acceptable values, found in the link above. It should also have a ECC key object as a field.   
  
Next, the client and server classes. These classes will both be modified the same way. When the chat class calls on them to attempt a connection, it should take an additional argument. This should be a string to hold the encryption curve the user selected. Once a socket connects, they should call a method of the Handshake class. They also must store a ECC key object. this key can be gotten from the Handshake class, which deletes it after the server or client has gotten them. Once the chat class gets this key, they need to be deleted from the client and server classes. They should be stored as private/protected variables in each class. 
## Handshake Class
The job of this class is to establish the handshake after a socket has connected. It will be called by the server or client class whenever they establish a connection. This classes constructor should the curve being used. If this value is default, it should go to 'NIST P-256'. For the purposes of this sprint, it should be hardcoded to the default value
### Carrying Out the Handshake
When called by either the server class, it should pick a random integer which is a prime number. This prime number should be up to 32 bits long, but at least 16 bits. It should then find the primitive root of our number. The root will be our generator. It should then transmit these two numbers to the connected client. Once the handshake class called by client receives these numbers, it should store them. 
  
Now we have our function. It should be g^x mod p. Next, the server and client ends should both select a private number. This should be an int which will fill in for x in our function. The class called by the server should fill it's randomly generated x in the function and send the client the result. The client end then does the same. 
  
Next, the server-side takes the result from the client and fills it in for g in the equation. The result of this equation is our shared secret. The client-side does the same for their end. Finally, we have our shared secret number. Please see this [video](https://drive.google.com/file/d/1SDwjdjeUFsphBmNhb0eDddxqM36aBbl3/view?usp=sharing) for a more visual explanation. 
### Generating the Key. 
In order to ensure the security of our messages, we will use our shared secret number to generate a private key on both ends. In ECC in python, the method generate, which is for generating a private key, takes several parameters. In our case, we want to use our secret number from before as the generator. The result of this being done is both ends of the handshake will have the same key. 
  
Now that both ends have the same key, the class returns the socket. When the client/server gets the key from the class, it should then be deleted. After this, the handshake object should also be stopped.

### Fields, Constructors, and Methods
```  
class handshake:  
   key = None  
   encryptCurve = 'NIST P-256'  
   gen = None  
   prime = None  
   x = None  
   #Constructor. Takes curve string as argument.  
   def __init__(self, curve):  
             if curve != 'default':  
                       encryptCurve = curve  
   #handshake method. Takes a socket which is connected and a boolean. True = sever calling,  
   #false = client calling. returns the socket after finishing the handshake.  
   def handshake(self, socket, boolean):  
             #TBD  
   #ecc method. Takes a socket which is connected, the ecc curve to be used and the secret int that was generated in handshake.   
   #Should use this to create the ECC key and return it once it is done. Only called by the handshake method.
   def ecc(self, socket, secret, curve):  
             #TBD
   #getkey, returns key. Should delete the key once it has been passed. 
   def getKey(self):  
             return key  
 ``` 
## Encrypt Class
This class should be called by chat to encrypt a payload before sending it or decrypt upon receiving it. The constructor should take the ECC key as an argument. It should have a method that takes in the message payload and returns it encrypted. The other method should take a encrypted payload and return it decrypted. These are called by the chat class when sending or receiving messages. Please see [this page](https://www.pycryptodome.org/src/cipher/cipher) for more details.
  
### Fields, Constructors and Methods
```
class encrypt:  
 key = None  
 #Constructor. Takes ECC key.  
 def __init__(self, ekey):  
              key = ekey  
 #encrypt method. Takes a string message payload and encrypts it using the key provided. Then, returns the payload  
 def encrypt(self, payload):  
              #TBD    
 #decrypt method. Takes a string message payload and decrypts it using the key provided. Then, returns the payload  
 def decrypt(self, payload):  
              #TBD     
 #getkey, returns key.    
 def getKey(self):    
             return key  
```
