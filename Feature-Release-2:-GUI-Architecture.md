This document covers the architecture for our GUI. In building this GUI, we will be using the Tkinter package, which comes bundled with Python. We chose it for its simplicity and ease of use. Our GUI will be based off of the mockups found in this wiki. Please see [this link](https://docs.python.org/3/library/tkinter.html) for more information on Tkinter and it's use.
  
## Data Flow Diagram 
![Senior Software GUI Flow](https://user-images.githubusercontent.com/56270807/200981466-11d319f8-128a-47e8-8bc5-ee2251a533aa.png)


## Prerequisites
Before we can add a GUI onto the chat class, a few things need to be done first. The chat class will have to be multi-threaded. One thread has to run the GUI, and one has to run the backend. In addition to this, the chat class will need to be changed so that the arguments it normally takes at startup are requested from the user right after startup. Will also need all mockups done.
  
## Screens to Implement
For our GUI to cover all current functionality at the end of sprint 2, it will need several screens. The first comes right after start up. From the user, it needs to accept a IP address, port and curve for encryption. There should also be two buttons, one to enter the values and one to exit. Each of these fields will require a check for invalid input values and needs to be able to recover from it. The first screen, when a invalid value is put in, should prompt the user which value was invalid and to try again. Once the user inputs all values, a box with a message about attempting to connect should appear. 
  
If a connection is not made, the user should be notified via a error message and returned to the first screen. If a connection is made, the user should be taken to the chat screen. This is a simple chat window. All messages are displayed, there is a box to type messages in and a button to send them. There should also be a end chat button. When that button is pressed, the program should send the "EXIT" message to the other host. The other host prompts it's user the other host closed the connection, giving a option to exit or return to the first screen. For our first host, they should then be given a choice to exit or return to the first screen. 
  
For any error that occurs during chatting, such as a dropped connection, there should be a notification box and a prompt to exit or return to the first screen. All of these screens need to be fully functionally, cover all functionality currently in the classes and be able to recover from any error. 