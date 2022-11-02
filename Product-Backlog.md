# Product Backlog
Below is our full product backlog broken up into three main user stories and three releases.
## [Minimum Viable Product](https://github.com/cs-utulsa/Encrypted-Chat-Service/milestone/1)
**User Story:** As a user, I want to be able to send messages in a direct method that does not involve cloud storage <br /> 
**Estimated Total Effort:** Large<br />
**Completion Status:** Completed<br />


| Task  | Category | Priority | Effort | User Story | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Document Architecture  | Documentation | High | Medium  | As a developer I want clear documentation for the chat application functionality | A written architecture that details the foundational chat service functionality  |
| Personas  | Documentation  | Low  | Small  | - |Written user stories for users with backgrounds ranging from technical to non-technical.  |
| Branding  | Documentation  | Medium  | Medium  | As a marketer, I want clear and consistent branding that's easily recognizable |Branding that is clearly recognizable and easy to use in templates for reports, presentations, and future GUI implementations.  |
| Chat  | Coding | High | Large | As a user I want a functional chat that can send messages | A functional chat class that supports unencrypted messages being sent over TCP.  |
| Server  | Coding | High  | Small | As a user I want a functional chat that can send messages | A functional server class that supports unencrypted messages being sent over TCP.  |
| Client  | Codint  | High  | Small | As a user I want a functional chat that can send messages | A functional client class that supports unencrypted messages being sent over TCP.  |
| Encryption Options | Research  | Medium  | Medium  | As a developer I want an encryption method that is compatible with python and secure |An encryption architecture that can be implemented with the existing chat application.  |
| GUI Options  | Research  | Low  | Medium | As a developer, I want a GUI design language that is compatible with python and easy to use | A GUI design language that will integrate well with the existing chat application  |

## [Feature Release 1: Encryption](https://github.com/cs-utulsa/Encrypted-Chat-Service/milestone/2)
**User Story:** As a user, I want to be able to send secure messages that do not involve cloud storage. <br /> 
**Estimated Total Effort:** Medium<br />
**Completion Status:** Completed<br />


| Task  | Category | Priority | Effort | User Story | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Document Architecture  | Documentation  | High  | Medium | As a developer I want clear documentation for the chat application functionality | A written architecture that details the addition of encryption to the chat service.  |
| Chat Testing  | QA  | Medium  | Small | As a developer, I want a chat class that won't allow bad inputs and can handle connection issues | A fully functional chat class that can handle situations such as invalid inputs, connection drops, and more.   |
| Server Testing  | QA  | Medium  | Small | As a developer, I want a server that can gracefully handle invalid inputs  | A fully functional server class that can handle invalid inputs and still behave as expected.  |
| Client Testing  | QA  | Medium  | Small | As a developer, I want a client that can handle invalid input and other errors | A fully functional chat class that can handle invalid inputs, failed connections, and other unexpected behavior.  |
| Encryption Class  | Coding  | High  | Large | As a user, I want the app to send encrypted messages securely | An encryption class that can take in a connected socket and carries out a handshake. It can encrypt/decrypt a message payload.  |
| GUI Options  | Research  | Medium  | Small | As a developer, I want a GUI design language that is compatible with python and easy to use | A GUI design language that will integrate well with the existing chat application.  |
| File Transfer Options  | Research  | Low  | Medium | As a developer, I want a file transfer architecture that is compatible with python and easy to implement | A File Transfer architecture that can support all file formats, sizes, and payload encryption.  |

## [Feature Release 2: Basic GUI](https://github.com/cs-utulsa/Encrypted-Chat-Service/milestone/3)
**User Story:** As a user, I want to be able to easily send secure messages in a direct method that does not involve cloud storage. <br /> 
**Estimated Total Effort:** Large<br />
**Completion Status:** Queued<br />

| Task  | Category | Priority | Effort | User Story | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Document Architecture  | Documentation  | High  | Medium | As a developer, I want documentation on how the GUI is implemented with the application | A written architecture that outlines the implementation of a GUI to the chat service.  |
| Encryption testing  | QA  | High  | Large | As a developer, I want the encryption implementation to be secure | The encryption implementation is secure and can withstand basic attacks.  |
| Modification of Chat to include GUI  | Coding  | Medium  | Large | As a user, I want a GUI that's nice to look at and use | The GUI is implemented and operational with the chat service.   |
| File Transfer Options  | Research  | Medium  | Small | As a developer, I want a solid understanding of the previously chosen file transfer method | A solidified understanding of the chosen file transfer implementation method.  |
| File Transfer Encryption  | Research  | Low  | Medium | As a developer, I want a file transfer encryption that can be implemented with the method | A file transfer encryption scheme that can be implemented with the existing application and file transfer method.  |
| Windows Testing  | OS Testing  | Medium  | Small | As a user, I want the application to work on windows machines | The application is compatible with Windows operating systems.   |
| Linux Testing  | OS Testing  | Low  | Medium | As a user, I want the application to work on linux machines | The application is compatible with Linux operating systems.  |
| Mac Testing  | OS Testing  | Low  | Medium | As a user, I want the application to work on mac machines | The application is compatible with the Mac operating system.  |

## Feature Release 3: File Transfer
**User Story:** As a user, I want to be able to easily send secure files in a direct method that does not involve cloud storage. <br /> 
**Estimated Total Effort:** Large<br />
**Completion Status:** Queued<br />

| Task  | Category | Priority | Effort | User Story | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Document Architecture  | Documentation  | High  | Medium | As a developer, I want documentation covering the implementation of the file transfer method in the application | A written architecture that outlines the implementation of file transfers to the application. |
| GUI testing  | QA  | Medium  | Medium | As a user, I want a GUI that is nice and easy to use | The GUI is fully functional and user-friendly. It can handle invalid inputs and errors.  |
| File Encoder/ Decoder  | Coding  | Low  | Medium | As a user, I want files to be properly encoded and decoded | The file encoder/decoder class can properly encode and decode files.   |
| File Receiver  | Coding  | High  | Medium | As a user, I want files to be decoded in a safe manner | The file receiver class can receive and decode a file using the decoder.  |
| File Sender  | Coding  | High  | Medium | As a user, I want files to be sent and received in a secure manner | The file sender class can encode and send a file using the encoder.  |
| Encrypted File Storage  | Research  | Medium  | Medium | As a developer, I want a method of encrypted file storage that is compatible with the current application | A method that is compatible with current application implementations and can store a name, IP address, and port in an encrypted file.   |

