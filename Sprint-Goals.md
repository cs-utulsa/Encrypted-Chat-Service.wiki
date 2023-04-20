# Sprint 1
Our sprint goals consisted of researching encryption methods, creating the product branding, and creating a basic, unencrypted, terminal-based chat service to build upon in future sprints. <br />
This includes the following tasks:
* Create and review product architecture
* Create personas
* Coding Chat, Server, and Client Classes
* Create product and feature Backlog 
* Create branding and templates
* Research encryption methods
* Research GUI implementations
* Create Sprint 1 report
* MVP sign-off

### Backlog
The user story and tasks we worked on for this sprint are focused on building a basic terminal-based chat application. In this sprint, we were able to complete all our goals. <br />
**User story:** “As a user, I want to be able to send messages in a direct method that does not involve cloud storage.” <br />

| Estimated Total Effort  | Actual Total Effort | Total Combined Work Time |
| ------------- | ------------- | ------------- |
| Large | Large  | 32 hours  |

### Completed Tasks:
- **Document Architecture:** A written architecture that details the foundational chat service functionality.
- **Personas:** Written user stories for users with backgrounds ranging from technical to non-technical.
- **Branding:** Branding that is clearly recognizable and easy to use in templates for reports, presentations, and future GUI implementations.
- **Chat class:** A functional chat class that supports unencrypted messages being sent over TCP.
- **Server class:** A functional server class that supports unencrypted messages being sent over TCP.
- **Client class:** A functional client class that supports unencrypted messages being sent over TCP.
- **Encryption Options research:** An encryption architecture that can be implemented with the existing chat application.
- **GUI options research:** A GUI design language that will integrate well with the existing chat application.

### Efforts and Priorities
Our main priorities for this sprint were to establish a stable foundation and framework to expand in future sprints. With this in mind, we prioritized research, branding, and creating a basic working chat.
The research we did in this phase significantly contributes to the future security and functionality of Encrypted Chat. Our research consisted of interviewing Professors that specialize in encryption and networking and could give us valuable information regarding how to continue with our chat framework. Additionally, we conducted research on how we could implement a UI that would interface with the python-based program in a clean and simple manner. 
Branding was also a priority during this sprint. We wanted to finalize what the Encrypted Chat branding colors, fonts, and logo would be for the sake of future documents, reports, and presentations. From this, we were also able to create report and presentation templates that will make future content creation more streamlined. Consistency and cohesion are key when creating a brand, which was our main reason for making this a priority.
Lastly, we wanted to create a basic application that could serve as a foundation for the fully implemented encrypted chat. Our developers began working on the three foundational classes for the application: Server, Chat, and Client.       

### Team Assignments
- Product Owner: Conner Tucker
- Project Manager: Kate Sharp
- Developer: Dawson Jones
- Developer: Joel Roth
- Developer: Eliga Franks
- Developer: Declan Oberzan
- Developer: Sian Tuang 

#### Create Product Architecture
_Conner Tucker | Total Time: 5 hrs_ <br />
Created the Architecture for basic functionality. Included a DFD and description of 3 classes. Covers basic chat functionality only, other features will be added later.

#### Create Personas
_Conner Tucker | Kate Sharp | Total Time: 1 hr_ <br />
We created 3 personas. The first covers a non-technical user in a corporate environment. Second, we have a very technical user working in cyber security. Finally, we had a customer who has some technical experience. We used these personas to further solidify our project goals and vision.

#### Coding Chat Class
_Eliga Franks | Declan Oberzan | Dawson Jones | Total Time: 5 hrs_ <br />
Created the program entry point, argument parsing, and messaging protocol. The chat class decides which mode the application is in and implements multithreading to handle external user input and sending/receiving messages simultaneously.

#### Create Server Class
_Joel Roth | Total Time: 3 hrs_ <br />
I wrote the server class for our application along with a small test script for basic server debugging. The server class, named ChatServer, listens for a connection on a given port, and establishes the connection upon attempt to connect from another host. If no connection is made in a desired timeframe, the server will time out.

#### Coding Client Class
_Sian Tuang | Total Time: Around 3 hrs_ <br />
I wrote the Client class that will attempt to connect with the server. The client class should receive the IP and port numbers to connect to with the help of getters and setters. The Connect method will try to connect with the server five times before it declares failure.

#### Create Product/Feature Backlog
_Conner Tucker | Kate Sharp | Total Time: 3 hrs_ <br />
Conner and Kate worked together to develop the Product and Feature backlog. Conner did much of the feature layout and planning while Kate worked on editing and revisions.

#### Create Branding and Report
_Kate Sharp | Total Time: 8 hrs_ <br />
I worked on creating the branding for the application. This involved designing the logo, choosing the color palette, and creating PowerPoint and report templates. I also worked primarily on creating this document and writing/organizing documentation.

#### Research Encryption Methods
_Conner Tucker | Kate Sharp | Declan Oberzan | Total Time: 2 hrs_ <br />
We worked on finding an encryption method we could use in the next stage of application development. Declan researched and proposed a method implementing an asymmetric handshake/key exchange with the public key algorithm ED25519 Elliptic-curve Digital Signature Algorithm. This method then would use symmetric data encryption with AES-CBC for the message payload with HMAC-SHA256 as the message integrity verification. Conner and Kate interviewed Professor Papa and Professor Pei (respectively) regarding their thoughts on this implementation. The consensus was to move forward with the proposed methods.

#### Research GUI Implementations
_Dawson Jones | Sian Tuang | Total Time: 1 hr_ <br />
We researched different options for the Graphical User Interface, focusing on well-documented Python modules that are commonly used in the industry. We created a pros and cons list for three different options: Tkinter, PyGUI, and Kivy. We believe that all three of these options could integrate seamlessly with our backend classes and would be a viable option for constructing the GUI.

#### Floater
_Eliga Franks | Total time: 1 hr_ <br />
I nomadically bounced around the project helping with whatever anyone needed any assistance with. Provided an outside knowledge of the client class and reviewed other materials.


### Burndown
![image](https://user-images.githubusercontent.com/56270807/195470374-5a769407-c070-4230-8e8a-cc210505a6a6.png)

# Sprint 2
Our sprint goals consist of testing our existing code, adding encryption functionality, creating the framework and mockups for the GUI, and researching support for file transfers.

This includes the following tasks:
* modification of existing classes
* Creating the handshake and encryption classes
* GUI mockups/framework
* Testing functionality in the chat, client, and server classes
* documenting the architecture for the encryption
* researching the file transfer options
* plans for the kickstarter video

### Backlog
The tasks we worked on for this sprint focused on implementing the encryption method and a basic GUI.
 
| Estimated Total Effort  | Actual Total Effort | Total Combined Work Time |
| ------------- | ------------- | ------------- |
| Extra Large | Extra Large  | 47.5 hrs  |

### Completed Tasks:

| Task  | Category | Priority | Effort | User Story | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Document Architecture  | Documentation  | High  | Medium | As a developer I want clear documentation for the chat application functionality | A written architecture that details the addition of encryption to the chat service.  |
| Chat Testing  | QA  | Medium  | Small | As a developer, I want a chat class that won't allow bad inputs and can handle connection issues | A fully functional chat class that can handle situations such as invalid inputs, connection drops, and more.   |
| Server Testing  | QA  | Medium  | Small | As a developer, I want a server that can gracefully handle invalid inputs  | A fully functional server class that can handle invalid inputs and still behave as expected.  |
| Client Testing  | QA  | Medium  | Small | As a developer, I want a client that can handle invalid input and other errors | A fully functional chat class that can handle invalid inputs, failed connections, and other unexpected behavior.  |
| Handshake Class  | Coding  | High  | Large | As a user, I want the app to send encrypted messages securely | An encryption class that can take in a connected socket and carries out a handshake.  |
| GUI Options  | Research  | Medium  | Small | As a developer, I want a GUI design language that is compatible with python and easy to use | A GUI design language that will integrate well with the existing chat application.  |
| File Transfer Options  | Research  | Low  | Medium | As a developer, I want a file transfer architecture that is compatible with python and easy to implement | A File Transfer architecture that can support all file formats, sizes, and payload encryption.  |
| Message Encryption  | Coding  | High  | Small | As a user, I want the app to send encrypted messages securely | Added functionality on chat class. It can encrypt/decrypt a message payload.  |
| Product Backlog and Project Creation  | Documentation  | High  | Medium | As a developer I want clear documentation for the chat application functionality for the next sprint. | Includes starting architecture and issues for the next sprint. Also, create all needed projects in Github.  |

### Efforts and Priorities
Our main priorities for this sprint were to continue development and testing for the existing classes and to implement the encryption method. With this in mind, we prioritized QA testing and encryption development. Our testing focused on finding connection errors and error handling for the client, server, and chat classes. Encryption development consisted of implementing our handshake and encryption method. <br />

This sprint also focused on GUI implementation, researching file transfer methods for a future release, and finalizing our branding. For this sprint, we wanted to implement a basic GUI that could interface with our existing backend code. We kept the GUI simple for this sprint, but we have plans to expand upon it in future releases based on existing mockups. Research for this sprint consisted mostly of internet searching for file transfer methods that would work with Python and could be encrypted. Lastly, we finalized our product name to be Hermes and modified the existing branding to fit this name better. 
    
### Team Assignments
- Product Owner: Conner Tucker
- Project Manager: Kate Sharp
- Developer: Dawson Jones
- Developer: Joel Roth
- Developer: Eliga Franks
- Developer: Declan Oberzan
- Developer: Sian Tuang 

#### Create Product Architecture
_Conner Tucker | Total Time: 8 hrs_ <br />
Created the Architecture for basic functionality. Included a DFD and description of 3 classes. It adds the chat encryption feature.

#### Create Product Backlog
_Conner Tucker | Total Time: 6 hrs_ <br />
Began writing stories and architecture for the next sprint. Included planning and prep for the next sprint. 

#### Create Github Projects and Setup
_Conner Tucker | Total Time: 2 hrs_ <br />
Created all needed GitHub projects for sprint 2 and 3 individually and all sprints combined. Included mapping issues, setting up views, and creating workflows.

#### Chat Testing
_Eliga Franks | Sian Tuang | Total Time: 5 hr_ <br />
Test the functionality of the class. Focused too much on errors that should be taken care of by mapping between GUI and back end.

#### Server Testing
_Eliga Franks | Total Time: 3 hrs_ <br />
I designed a class that mimics a client that connects to our server to test it. This includes sending values as a message and will confirm that the server actually receives it as well.

#### Client Testing
_Joel Roth | Total Time: 1.5 hrs_ <br />
Fully commented on client class functionality and added error handling with try/except blocks.

#### Handshake Class Main Method
_Declan Oberzan | Total Time: 5 hrs_ <br />
Implemented the client-server handshake. The handshake transfers secret AES 16-byte keys for both the client and server.

#### Modification of Existing Classes to Support Encryption
_Declan Oberzan | Total Time: 1 hrs_ <br />
Encryption is integrated with both the chat.py and app.py classes for generic and control messages.

#### Handshake Class Framework
_Kate Sharp | Total Time: 1 hrs_ <br />
I created the basic framework of the Handshake class including a functional getKey method that deletes the key. 

#### Handshake Class Key Generation Method
_Sian Tuang | Total Time: 1 hrs_ <br />
The method will generate keys with the given curve and secret(generator by python)

#### GUI Options/Implementation
_Dawson Jones | Total Time: 6 hrs_ <br />
Created the simplest version of our GUI and connected it with our backend classes.

#### Message Encryption
_Dawson Jones | Total Time: 1 hr_ <br />
Created the encryption class. Then found another class that already does what we needed.

#### File Transfer Research
_Eliga Franks | Total Time: 1 hrs_ <br />
I research the basic understanding of methods for reading in a file and recreating this in the other side. While being able to be simple and encrypted at the same time.

#### Branding/Mockups
_Kate Sharp | Total Time: 4 hrs_ <br />
After the team decided on the name "Hermes" I slightly modified the branding to include a shoe with wings. I also spent time creating some mockups for the login page, loading screen, and chat page. 

#### Documentation
_Kate Sharp | Total Time: 2 hr_ <br />
I updated the sprint documentation to include all new information from sprint 2 and added individual user stories to all backlog items. 

### Burndown
![image](https://user-images.githubusercontent.com/56270807/199635504-9d153a62-4f13-4b88-a8a2-ab16e5824486.png)

# Sprint 4
Our sprint goals consist of code documentation and clean up, GUI mockups, GUI final mockups, preparation for file transfer and embedded image transfer.

This includes the following tasks:
* New chat screen GUI
* Final researching and documentation for file transfer
* Final GUI mockups
* Code restructuring
* Image transfer
* Readme updates
* General GUI enahncements
* Ability to switch between GUI or console modes
* Testing our encryption and handshake

### Backlog
The tasks we worked on for this sprint focused on implementing the encryption method and a basic GUI.
 
| Estimated Total Effort  | Actual Total Effort | Total Combined Work Time |
| ------------- | ------------- | ------------- |
| Medium | Large  | 33 hrs  |

### Completed Tasks:

| Task  | Category | Priority | Effort | User Story | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Document Architecture for File Transfer | Documentation  | High  | Medium | As a developer I want clear documentation for the chat application functionality | A written architecture that details the addition of file transfer to the chat service.  |
| Encryption Testing  | QA  | Medium  | Small | As a developer, I want our encryption to be robust, properly encrypt and decrypt messages | Fully functional and reliable encryption method which secures messages.  |
| Handshake Testing  | QA  | Medium  | Small | As a developer, I want a handshake process that is functional and reliable  | A fully functional handshake class that can establish connections consistently and properly handle encryption setup.  |
| Chat Screen GUI  | Coding  | High  | Large | As a user, I want the app to have a clean and easy to use GUI | A fully functional GUI, with space for future functionality, that can display messages in a easy to use format.  |
| Code Restructuring | Coding  | Medium  | Medium | As a developer, I want backend code that is easy to understand and build functionality based off | Fully commented and lightweight backend code which makes adding functionality easy.  |
| Image Transfer  | Coding  | Medium  | High | As a developer, I want images to be able to be sent, with encryption, and displayed in the chat. | Images can be sent in a encrypted format efficiently and displayed properly.  |
| Update Readme  | Documentation  | Medium  | Small | As a user, I want a readme included with the application that provides useful information | Readme should include information on how the application works and how to use it.  |
| GUI Enhancement  | Coding  | High  | High | As a developer I want a clean UI which includes space for future functionality. | GUI should have a clear format, be easy to use, easy to add functionality to and be fully functional.  |
| Final Mockups  | Documentation  | High  | High | As a developer I want a clean mockups to base the GUI off. | Mockups should cover all main parts of GUI and give direction for what the GUI should look like.  |
| GUI Working with Chat  | Coding  | High  | Low | As a developer I want to ensure that all functionality working in command line mode, also functions for GUI mode. | GUI mode should have all the same functionality that command line mode does.  |

### Efforts and Priorities
Our main priorities for this sprint were to make improvements to our GUI. After the open house, the feedback we got pointed us towards needing a better user experience. We hope to achieve that in this sprint, along with improvements to our backend code and preparations for file transfer. In our GUI, we mainly wanted to get the chat screen in a better state. This would include a cleaner look, profile pictures and usernames. Along with this, we want to finish testing our work from last sprint and improve the readme that comes with our application <br />

    
### Team Assignments
- Product Owner: Conner Tucker
- Project Manager: Kate Sharp
- Developer: Dawson Jones
- Developer: Joel Roth
- Developer: Eliga Franks
- Developer: Declan Oberzan
- Developer: Sian Tuang 

#### Create File Transfer Architecture
_Conner Tucker | Total Time: 6 hrs_ <br />
Created the Architecture for file transfer functionality. Included a full description and flow. DFD to be added before work begins.

#### Encryption Testing
_Sian Tuang | Total Time: 2 hr_ <br />
Add some comments to the codes and check all the text are properly encrypted

#### Handshake Testing
_Joel Roth | Total Time: 3 hrs_ <br />
We did extensive testing on the handshake process on a local host. The goal was to make sure that throughout the entire connection process between two clients, everything was encrypted and no keys were leaked.

#### Chat Screen GUI
_Dawson Jones | Total Time: 1 hrs_ <br />
We added a button to attach images so we can send embedded images. We also changed some minor theming and padding.

#### Code Restructuring
_Declan Oberzan | Total Time: 4 hrs_ <br />
Reoriented code structure and implemented a networked message handling class.

#### Image Transfer
_Declan Oberzan | Total Time: 4 hrs_ <br />
Developed a method for networked message fragmentation and binary data encoding/packaging for transfer over a peer to peer network.

#### Readme Update
_Eliga Franks | Total Time: 1 hr_ <br />
Instructions were updated to detail how the user can use the application in both GUI and command line modes. This includes in detail on how to access each mode.

#### GUI Enhancements
_Dawson Jones | Joel Roth | Total Time: 6 hrs_ <br />
We replaced the chat bubbles with a more discord-style UI. It now shows a list of messages with custom profile pictures and usernames. It is cleaner, easier to use, and adds more customization.

#### Final Mockups
_Kate Sharp | Total Time: 4 hrs_ <br />
I took feedback from the Open House and feedback from the team to create a new set of mockups for the application. These will be how we base the GUI of Hermes from this point forward. 

#### GUI Working with Chat
_Eliga Franks | Total Time: 2 hr_ <br />
I went through and added some functionality to tell if the user is in GUI or Console mode in terms of Boolean values.

### Burndown
![SeniorSoftwareBurndown4](https://user-images.githubusercontent.com/56270807/215558009-532ec6ce-31ba-49da-b510-0a987c270058.png)

# Sprint 5
In this sprint, we worked to implement file transfer and continue adding onto the GUI. This included a lot of debugging and backend improvements.

This includes the following tasks:
* Fragmentation for files
* File intake and output
* File Encryption
* Main Screen GUI
* GUI improvements
* Unit testing
* GUI for file transmission 

### Backlog
The tasks we worked on for this sprint focused on implementing the encryption method and a basic GUI.
 
| Estimated Total Effort  | Actual Total Effort | Total Combined Work Time |
| ------------- | ------------- | ------------- |
| Large | Extra Large  | TBD hrs  |

### Completed Tasks:

| Task  | Category | Priority | Effort | User Story | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| fInput Class | Coding  | High  | Large | As a developer I a class for reading in files. | Fully functional class that can accept any file type.  |
| GUI for File Transfer  | Coding  | Medium  | High | As a developer, I need our GUI to fully support the backend for file transfer | Transfering files is support in the GUI and easy to use.  |
| Modification of Encrypt Class  | Coding  | Medium  | Medium | As a developer, I want a our encryption class to support encrypting and decrypting files  | Encrypt class can fully support encrypting files.  |
| Encryption Enhancements  | Coding  | Medium  | Medium | As a developer, I want our encrypt class to be clean and optimized. | Encrypt class is fully functional and supports all other features.  |
| Full Review and Enhancement | Coding  | Medium  | Large | As a developer, I want all of our backend code to be well written and fully commented | Fully commented and lightweight backend code which makes adding functionality easy.  |
| Unit Testing  | Testing  | Medium  | Medium | As a developer, I want all code to be tested. | Each group member has completed 3 unit test and as a whole 2 integration tests have been completed.  |
| Architecture for Emojis  | Documentation  | Medium  | Large | As a developer, I want fully written architecture to give direction next sprint. | Fully written architecture and stories for the coming sprint.  |

### Efforts and Priorities
Our main priorities for this sprint were to make improvements to our GUI and improve file transfer. We had planned for file transfer to be a large feature, however it turned out to be far more than we thought. Finishing file transfer will have to be done next sprint due to the amount of work required. At the same time, the GUI needs to be modified to support it and is still missing several screens. <br />

    
### Team Assignments
- Product Owner: Conner Tucker
- Project Manager: Kate Sharp
- Developer: Dawson Jones
- Developer: Joel Roth
- Developer: Eliga Franks
- Developer: Declan Oberzan
- Developer: Sian Tuang 

#### Create Emoji Architecture
_Conner Tucker | Total Time: 6 hrs_ <br />
Created the Architecture for file transfer functionality. Will be completed and uploaded to wiki when DFD is complete

#### Modification of Encrypt Class
_Declan Oberzan | Total Time: 2_ <br />
Modified encrypt class to allow for advanced message fragmentation.  

#### GUI for File Transfer
_Kate Sharp | Dawson Jones | Total Time: 3 hrs_ <br />
We created the buttons to attach and download a file. We also had to create a custom widget to show when a file has been received - and allow you to download it.

#### fInput Class
_Eliga Franks | Total Time: 3 hrs_ <br />
Designed a fInput class that reads in a file and then proceeds to save it as a string and return the exact copy of the file. This will utilize encryption.
   
#### Encryption Enhancements
_Declan Oberzan | Total Time: 3_ <br />
Message encryption now fits a fixed block so packets are no longer confused.

#### Full Review and Enhancement
_Joel Roth | Total Time: 6 hrs_ <br />
Cleaned and enhanced code throughout main application classes. Researched and started on custom application window/title bar to replace white top bar.

### Unit Testing

Conner Tucker
* Test 1 - The read input function is used to intake chat messages from the user. This is one of the most basic and important parts of our application and therefore must function correctly. Inputs included all letters of the alphabet and numbers. Result was all inputs where accepted. 
* Test 2 - The parseMessage function is used to prepare raw data to be encrypted. This could either be file, image or message data. Without this method, our encryption and transmission would be unable to function. Inputs included a .txt file, a image and several messages. All where correctly parsed. 
* Test 3 - the sendMessage function is used to interact with the socket to transmit a message that has been parsed and encrypted. Even though this method is small, it is very important and must be functional. Inputs included standard messages and all where correctly sent.

Kate Sharp
* Test 1 - The encrypt() function in the ENEncrypt class is being unit tested to verify that the messages are being encrypted before they are sent. This function is a core component of our application, so it is important to verify that it functions as intended. The test inputs a sample of text and a randomly generated key to the ENEncrypt class to be encrypted and verifies that the output is not the same as the input. This test covers that the message is not being sent in plain text. It does not verify the integrity or strength of the encryption.

* Test 2 - The decrypt() function in the ENEncrypt class is being unit tested to verify that the messages are being encrypted before they are sent. This function is a core component of Hermes, so it is important to verify that it functions as intended. The test encrypts a sample of text with a randomly generated key and then decrypts the encrypted output. It takes the decrypted text and compares it to the original to verify that it decrypted properly. This test covers that the message is being decrypted properly, it does not verify the strength of the encryption. 

* Test 3 - The unpad() function in the ENEcrypt class is being unit tested to verify that the padding added to the messages before in encryption is properly removed after. Verification of this function is important because the padding could negatively affect the integrity of the message and could modify it. This test pads a sample of text and then calls the unpad() function to remove the padding. The test verifies that the resulting text is the same as the original. This test covers the removal of padding, it does not verify the integrity of the encryption. 

Joel Roth
* Test 1 - connect() in hserver.py. This is being tested because it is a core part of Hermes. If there is no connection between a server or client, there is no chat service to be had.
     * Inputs: given IP address and port when a server is created
     * This test covers all cases that could happen with connect(). The server binds itself to the given address and waits for a connection which it then adds to an array list. If no connection is made, error message is printed and returns none.
* Test 2 - sendMsg() in hserver.py. SendMsg() is also core functionality of Hermes. This function is critical because it allows for the server host to send messages to clients.
     * Inputs: an ASCII string, and a socket to exclude. 
     * This test accounts for all sockets stored in the socket array. It does not account for malformed messages.
* Test 3 - parseMessage() in app.py. This method is crucial in being able to send and receive messages so that the GUI knows how to handle the message that is coming in.
     * Input: an ASCII message
     * This test covers all message types that can be sent, and assumes each message is formatted correctly. It breaks the message into pieces and passes it to its own message handler where additional checks are made. 
* Integration Test - hclient.py and hserver.py. This is the core of our application. These classes allow for the connection of between two hosts and allows for all other functionality that we have implemented.
     * This test will focus on the connection that happens when both classes are run.
     * The test completes successfully when server is running, and client attempts a connection. It fails when: client is run before the server, if given the wrong IP, or if the shared encryption key fails to be sent or received properly.
     * This test did not focus on encryption between the hosts. However, it was noted that it has not failed once since its full release into the product. 

Declan Oberzan
* Test 1 - Tested  AES key generation pair. Both the client and server keys should be randomized 16 bytes. One key should be used for encrypting data so send to client. One should be used for decrypting data from the client. This test helped reduce errors that could occur from bad key values.
* Test 2 - Tested handshake() asymmetric key generation for initial client-server handshake. Both the client and the server generate an asymmetric key pair and send the corresponding public key to the other party successfully.
* Test 3 - Tested getData() in the message class. This function is used for preparing message data for transmit over raw TCP sockets. This test encompassed building packet payloads of different sizes and encodings.

Eliga Franks
* Test 1 - tested reading in the file multiple times and all successfully printed the contents of each file to the console.
* The purpose is to make sure the file can be read in.
* The code was automated to read in an array of files to list in.
* Test 2 - tested getFileName from a designated list of files and all returned the correct file name.
* The purpose is to get the files name from the file that is imported in.
* The code was automated to list the names of the files read in.
* Test 3 - Tested fCreateFile and was able create the file with the correct content in a designated location and returned error if wrong.
Integration test ran within the chat class.
* The purpose was to be able to make sure the files were making a 1 to 1 in the designated location. 
* The code was automated to return each selected files in a specified location and Manually check to see if they are a 1 to 1.

* Integration Test - Successfully read in a file and returned its name. Then in the same instance successfully copied those contents to a specific designated path within the project.
*purpose is to make sure the fInput Class all works in accord to issue 66.
*was manually test with several different file types.

Dawson Jones
* Test 1 - Tested the three custom message-type widgets to make sure they stayed formatted in different-sized windows and messages
* Test 2 - Tested the main screen frames on different sizes and settings to make sure they rendered properly
* Test 3 - Tested the message box frame to make sure overloading the text box wouldn't result in an error

James Piangno
* Test 1: connect() method on the App class. It should prompt a message box to decide for client and server. Everything work as expected, there are more implementations needed in the method which should be done in the future sprint.
* Test 2: connect() method from the client side. The client attempts to connect with the server 5 times. Tested with correct and incorrect inputs(ip and port). It work as expected so far.
* Test 3: on_closing() method on the App class. The program should with all the connections. It closed as expected.

### Burndown
![Burndown5](https://user-images.githubusercontent.com/56270807/219246297-6edd80e0-a028-4493-ba24-6084e6d4085e.png)

# Sprint 6
In this sprint, we worked to finish up file transfer, implement backend emoji handling and front end menus for using emojis.

This includes the following tasks:
* Emoji menu
* Emoji chat display
* GUI Improvements
* Menu bar improvements
* Settings menu improvements
* Avatar photo support
* Unit Testing
### Backlog
The tasks we worked on for this sprint focused on implementing the encryption method and a basic GUI.
 
| Estimated Total Effort  | Actual Total Effort | Total Combined Work Time |
| ------------- | ------------- | ------------- |
| Large | Large  | 56.5 hrs  |

### Completed Tasks:

(list closed issues, will need time put in for each issue that was closed from the person that worked on it)

| Task  | Category | Priority | Effort | User Story | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Architecture for Emojis  | Documentation  | Medium  | Large | As a developer, I want fully written architecture to give direction next sprint. | Fully written architecture and stories for the coming sprint.  |

### Efforts and Priorities
Our main priorities for this sprint were to implement support for in chat emojis, personalization settings, and general GUI improvements. We planned for the emoji feature to be a large effort to implement and it turned out as expected. We largely finished implementation of emojis and updating the settings panel and plan to continue polishing these features in the next sprint. <br />

    
### Team Assignments
- Product Owner: Conner Tucker
- Project Manager: Kate Sharp
- Developer: Dawson Jones
- Developer: Joel Roth
- Developer: Eliga Franks
- Developer: Declan Oberzan
- Developer: Sian Tuang 

#### Architecture for Emojis
_Conner Tucker | Total Time: 7 hrs_ <br />
Created the architecture, wrote stories for and gathered the list for emojis. This included deciding which emojis to include and what was needed to get them working.

#### Sprint Goals Documentation
_Conner Tucker, Kate Sharp | Total Time: 3 hrs_ <br />
Templated and wrote the documentation for sprint 6 goals.

#### Mockup for Emoji menu
_Kate Sharp | Total Time: 1 hr_ <br />
Created the Architecture for file transfer functionality. Will be completed and uploaded to wiki when DFD is complete.

#### GUI Flow Testing
_Kate Sharp | Total Time: 2 hrs_ <br />
Tested various areas of the application from the perspective of a normal user and noting or making changes to the application GUI. 

#### GUI Top Bar Replacement
_Joel Roth | Total Time: 8 hrs_ <br />
Created a custom top bar to close the application that fits and changes with the theme.

#### GUI Settings Menu
_Dawson Jones | Total Time: 6 hrs_ <br />
Created the settings menu that allows a user to store their name, profile picture, and theme throughout multiple uses.

#### Menu for Emojis
_James Piangno | Total Time: 7 hrs_ <br />
Created the menu for the emojis that displays when the "add emoji" button is pressed by the user. This issue took two sprints to complete.

#### Modification of Existing Classes to Support Sending a File
_James Piangno and Eliga Franks | Total Time: 3 hrs_ <br />
Ensured that files are properly formatted and sent, including passing the name of the file and the file type as it is sent. 

#### Displaying Emojis in the Chat Bar
_James Piangno | Total Time: 2 hrs_ <br />
Modified existing code to properly display the emoji image instead of the associated image code in the chat bar. 

#### Network Enhancements
_Declan Oberzan | Total Time: 10 hrs_ <br />
Modified existing files to increase stability of the application when sending a large number of packets. 

#### Message Scanning & Displaying Emojis
_Joel Roth and Eliga Franks | Total Time 7.5 hrs_ <br />
Added support for scanning and displaying emojis. Currently still working on getting text form to convert to emoji.

### Unit Testing

Conner Tucker
* Test 1 -  Tested the encrypt method to ensure it could encrypt any text input, including numbers, letters and some symbols. This is central to our application and must work properly. I found no issue with any of the inputs I came up with.
* Test 2 - Tested the decrypt method, making sure all outputs from the encrypt method were properly decrypted. Found no issues with it. 
* Test 3 - Tested the handshake method, want to ensure a connection would be established normally. Ran many tests, including on local and over the internet. Found no issues. 
* Integration Test - Wanted to ensure the new emoji menu would update it's color scheme when the theme is changed. The new emoji menu still needs the same top bar as the main, but this worked without issue.

Kate Sharp
* Test 1 - The change_theme() function is being unit tested to verify that the theme is properly changing across the application. This is a core effect of our personalization feature, so it is important to verify it functions as intended. The test inserts a precoded theme from the application and displays it for visual check. 
* Test 2 - The get_prof_pic() function is being unit tested to verify the application is properly grabbing the set profile photo. This is a core effect of our personalization feature, so it is important to verify its functionality. The test calls get_profile_pic() to ensure it returns the correct photo.
* Test 3 - The sendImageMessage() function is being unit tested to verify the application sends a message containing an image properly. The test feeds an image path and verifies it adds it to the text list after sending the message. 

Joel Roth
* Test 1 - regular expression for finding emoji codes. The purpose of this test is to ensure that the RegEx detects all of the emoji codes it needs to. Script tested the expression for all forms of the codes defined in the architecture, similar but wrong codes, and strings with other words along with the codes.
* Test 2 - getPos() method & utilization in GUI. The purpose of this test was to ensure that the getPos() method was returning correct and usable coordinates of the cursor while on the GUI window, and if the move() method was receiving these coordinates along with the event coordinates of where the cursor clicked the title bar. This test ensured the solving of the behavior of the cursor moving to the top left corner of the window every time the GUI window was moved around the screen.
* Test 3 - move() method & it's event values. The purpose of this test was to ensure that it was using the event values correctly, and that it was getting values from getPos() method. Inputs for this test were given values of rough areas of the GUI, like left corner, center, or right corner.

Declan Oberzan
* Test 1 - Tested the functionality and flexibility for the new network patch. This was done on the getNextMessage(), sendMessage() and connectToRoom() functions. This includes payload size testing, jitter, and delay changes.
* Test 2 - Tested profile syncing with the new settings menu. To do this I had a client connect at random times during a conversation to see if the profiles would still sync. 
* Test 3 - Tested the new message type "profile" for the client/server protocol parsing functions. The test attempts to validate that the message is always parsed correctly even with unexpected data inserted. 

Eliga Franks
* Test 1 - Stress tested connecting to the server. Set up a script to connect and disconnect multiple users at once.
The purpose was to see that multiple user can connect to the server.
The code was automated to take in a mass amount of clients and see that they would successfully connect to a server. This was done locally.
* Test 2 - Stress tested connecting to the client. Set up a script to connect and disconnect multiple users at once.
The purpose of stress testing the client is to make sure that errors arise in starting the client up that would inherently cause later problems.
The code was automated to start us a mass amount of clients and individually went in and made sure these started without problems.
* Test 3 - Stress test starting up in GUI mode. Set up a script to run GUI mode in simultaneously having a preset string being entered.
The purpose was to see if multiple users typing on the GUI at once would break it in mass amounts.
The code was automated to have multiple user connect via the GUI.

* Integration Test - Stress tested switch from Console and GUI mode and the other way.
The purpose of this was to just make sure that we can seamlessly go back in forth between console and GUI for testing.
The code was automated to start a server and switch between console and GUI mode on a large number scale of servers.

Dawson Jones
* Test 1 - Tested the set_config() function to make sure the config.txt file was being read and applied properly to the app.
* Test 2 - Tested the save_config() function to make sure the settings window inputs could properly save configurations to the config.txt file.
* Test 3 - Tested the get_prof_pic() function to make sure the profile pictures were correctly being saved to the config file and used in future executions of the app

James Piangno
* Test 1 - Tested putInTextBox() method to make sure the emoji is shown in the text box before the user send the emoji
* Test 2 - Tested how difficult it is to add an emoji to the current list of emojis in the menu. It is a matter of finding out the emoji's Unicode and add that Unicode to an array of string called allEmoji. It is just as simple as finding out the emoji name and add it to the emoji list.
* Test 3 -Tested addEmoji() this method handled all the functionality of emojis. From creating the display for the emoji menu to displaying the emoji in the text bar. Tested if an emoji can be selected, they are displayed correctly in the menu and sent across users.

### Burndown
![image](https://user-images.githubusercontent.com/56270807/228725477-71e18628-be2d-4a76-a245-7abfe0de5cef.png)


# Sprint 7
In this sprint, we worked to clean and polish our app. This includes finishing the GUI, testing all relevant components and completing documentation. 
  
This includes the following tasks:
* Video Editing
* Video Filming 
* GUI Testing
* Encryption Testing
* Connection Testing
* Github Cleanup and Final Documentation
* Finalizing Emojis
* GUI Error Handling
* GUI Flow Testing

### Backlog
The tasks we worked on for this sprint focused on polish, cleanup and finalizing of features and documentation.
 
| Estimated Total Effort  | Actual Total Effort | Total Combined Work Time |
| ------------- | ------------- | ------------- |
| Medium | Medium  | TBD hrs  |

### Completed Tasks:

| Task  | Category | Priority | Effort | User Story | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Video Editing | Documentation  | High  | Large | As a stakeholder, I want a well put together video | Polished and complete video included all needed elements.  |
| GUI Usability and Consistency  | Testing  | High  | Large | As a developer, I want a fully functional and usable GUI | All parts of GUI are functional and have consistent formatting  |
| Encryption Consistency and Versatility  | Testing  | High  | Large | As a developer, I want a our encryption class to be fully functional and account of all reasonable use cases  | Encrypt class is fully functional for all types of inputs  |
| Basic Connection Stability  | Testing  | High  | Medium | As a developer, I want our basic connection to be consistent and stable | Server and client are able to reliably make a connection, which is stable  |
| Final Github Cleanup | Documentation  | High  | Large | As a developer, I want proper documentation and a well setup github | Github has all projects, issues and milestones in order. Wiki must include all needed elements  |
| Final Video  | Documentation  | High  | Large | As a developer, I want our video to include a showcase of the entire application | Video contains all require portions and shows off full functionality of the app  |
| GUI Error Handling  | Coding  | High  | Large | As a developer, I want our GUI to be able to handle and recover from errors | GUI includes handling for errors and recovery if possible  |
| GUI Flow  | Testing  | Medium  | Medium | As a developer, I want our GUI to have a smooth flow and be intuitive | GUI is easy to use and straightforward  |


### Efforts and Priorities
Our main priorities for this sprint were to clean and polish our app. We need to ensure all major components function as expected, including connection, encryption and GUI. In addition, we will focus on preparing the final video and documentation.

    
### Team Assignments
- Product Owner: Conner Tucker
- Project Manager: Kate Sharp
- Developer: Dawson Jones
- Developer: Joel Roth
- Developer: Eliga Franks
- Developer: Declan Oberzan
- Developer: Sian Tuang 

#### Video Editing
_Kate Sharp | Total Time: TBD hrs_ <br />
TBD

#### GUI Error Handling
_Dawson Jones | Total Time: TBD hrs_ <br />
TBD  

#### Prep for Final Sprint
_Conner Tucker | Total Time: 4 hrs_ <br />
Included creating issues and documentation for this sprint.   

#### Overall File Transfer Handling
_TBD | Total Time: TBD hrs_ <br />
TBD  
   
#### GUI Flow
_TBD | Total Time: TBD hrs_ <br />
TBD  

#### Received Message Scanning for Emojis
_TBD | Total Time: TBD hrs_ <br />
TBD  

#### Final Video
_All | Total Time: TBD hrs_ <br />
TBD  

#### Final Github Clean Up
_Conner Tucker | Total Time: TBD hrs_ <br />
TBD  

#### Basic Connection Stability
_TBD | Total Time: TBD hrs_ <br />
TBD  

#### Encryption Consistency and Versatility
_TBD | Total Time: TBD hrs_ <br />
TBD  

#### GUI Usability and Consistency
_TBD | Total Time: TBD hrs_ <br />
TBD  

### Final Video

Link: TBD

### Burndown
TBD