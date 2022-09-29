## Goal
For our MVP, we need to get basic chat functionality up and running. It will be unencrypted at first and done via the console. For this we will use three classes. First is the chat class. This class will do the actual running of our service and use the methods from the other two. Second is the client class. Here, we will have the functionality to attempt a connection. It should try a few times, then we switch to the server class. Finally is the server class. For this class, we will have a active listen on the designated port. When a connection comes in, the server class must complete the connection before handing back to the chat class. 
## Data Flow Diagram
![MVP DFD](https://user-images.githubusercontent.com/56270807/192655317-b5915f85-00fa-4c28-b5a5-4fc8271a4dce.png)
## Design
### Server Class
As talked about above, this class performs an active listen. It should get the port to listen on from the chat class. It listens until there is a timeout (1 minute) or a connection can be made. When a connection comes in, this class needs to complete the connection and pass it back to the chat class. This class' constructor should take the port as an int for arguments. When there is a timeout, it should be passed back to the chat class.
### Client Class
This class' role is to attempt to make the connection. It's constructor should include arguments for the IP address and port it will be connecting to. When it's connect method is called, it should attempt to make the connection. It should try 5 times before giving up and passing back to the chat class. If a connection is made, this class should establish it and pass it back to the chat class.
### Chat Class
Here, we need a class to utilize the two above. This class must contain a main method. When run, this class first must gather from the user two things. The IP address and port to connect to. For now, we will use that port as the one we look for and the one we open. Once it has these, first it should try to the client class. If the client class returns null, we move onto the server class. If it is not null, the socket which is connected is passed back.  
  
When we want to move onto the server class, we should call it's connect method (see below) and pass the port. Should this return null, we need to prompt the user to inform them. From here, they should be able to chose to re-try or exit. If the option to re-try is selected, the class should effectively restart. When we get a connected socket back from the client or server class, we need to begin sending messages. It should be done in the console. Messages should continue to be sent back and fourth until the user inputs "EXIT". When one user inputs EXIT, it should be transmitted and cause both to users to exit.
## Methods & Headers
### Server Class
Constructor: Needs parameter for port to listen on.  
Methods:  
* public socket connect() - Returns the socket if a connection is made. Returns null if no connection is made.  
* public int getPort() - Returns port.  
* public null setPort(int port) - Sets the port value to the one in the parameter. 
### Client Class
Constructor: Needs parameter for port and IP address to connect to.  
Methods:  
* public socket connect() - Returns the socket if a connection is made. Returns null if no connection is made.  
* public int getPort() - Returns port.  
* public null setPort(int port) - Sets the port value to the one in the parameter. 
* public String getIP() - Returns IP address.  
* public null setIP(String IP) - Sets the IP value to the one in the parameter. 
### Chat Class
See [above description](https://github.com/cs-utulsa/Encrypted-Chat-Service/wiki/Minimum-Viable-Product-Architecture#chat-class). Needs to have a runnable main method and utilize the other two classes. When messages are being sent back and fourth, need names in front to tell who said what. Messages sent by local user should have "Local:" before them when printing. Messages sent by remote user should have "Remote:" before them when printing. Message should be put in the format of a JSON object for sending back and fourth.