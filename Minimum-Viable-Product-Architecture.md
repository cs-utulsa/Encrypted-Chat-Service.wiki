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
TBD
## Methods & Headers
TBD