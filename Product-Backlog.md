# Product Backlog
Below is our full product backlog broken up into three main user stories and three releases.
## [Minimum Viable Product](https://github.com/cs-utulsa/Encrypted-Chat-Service/milestone/1)
**User Story:** As a user, I want to be able to send messages in a direct method that does not involve cloud storage <br /> 
**Estimated Total Effort:** Large<br />
**Completion Status:** Completed<br />


| Task  | Category | Priority | Effort | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Document Architecture  | Documentation | High | Medium  | A written architecture that details the foundational chat service functionality  |
| Personas  | Documentation  | Low  | Small  | Written user stories for users with backgrounds ranging from technical to non-technical.  |
| Branding  | Documentation  | Medium  | Medium  | Branding that is clearly recognizable and easy to use in templates for reports, presentations, and future GUI implementations.  |
| Chat  | Coding | High | Large | A functional chat class that supports unencrypted messages being sent over TCP.  |
| Server  | Coding | High  | Small  | A functional server class that supports unencrypted messages being sent over TCP.  |
| Client  | Codint  | High  | Small  | A functional client class that supports unencrypted messages being sent over TCP.  |
| Encryption Options | Research  | Medium  | Medium  | An encryption architecture that can be implemented with the existing chat application.  |
| GUI Options  | Research  | Low  | Medium  | A GUI design language that will integrate well with the existing chat application  |

## [Feature Release 1: Encryption](https://github.com/cs-utulsa/Encrypted-Chat-Service/milestone/2)
**User Story:** As a user, I want to be able to send secure messages that do not involve cloud storage. <br /> 
**Estimated Total Effort:** Medium<br />
**Completion Status:** Queued<br />


| Task  | Category | Priority | Effort | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Document Architecture  | Documentation  | High  | Medium  | A written architecture that details the addition of encryption to the chat service.  |
| Chat Testing  | QA  | Medium  | Small  | A fully functional chat class that can handle situations such as invalid inputs, connection drops, and more.   |
| Server Testing  | QA  | Medium  | Small  | A fully functional server class that can handle invalid inputs and still behave as expected.  |
| Client Testing  | QA  | Medium  | Small  | A fully functional chat class that can handle invalid inputs, failed connections, and other unexpected behavior.  |
| Encryption Class  | Coding  | High  | Large  | An encryption class that can take in a connected socket and carries out a handshake. It can encrypt/decrypt a message payload.  |
| GUI Options  | Research  | Medium  | Small  | A GUI design language that will integrate well with the existing chat application.  |
| File Transfer Options  | Research  | Low  | Medium  | A File Transfer architecture that can support all file formats, sizes, and payload encryption.  |

## [Feature Release 2: Basic GUI](https://github.com/cs-utulsa/Encrypted-Chat-Service/milestone/3)

* Documentation - Priority 1
  * Document Architecture - Medium
    * Need to create the architecture to add a GUI onto our chat service. Will cover all parts that need to be coded and modify the Chat class. 
  * Create Sprint Document - Small
    * Update sprint document will all information for this sprint.
* Coding Stories - Priority 2
  * Encryption Testing - Large
    * Test encryption fully. May include pen testing. Want to ensure messages are secure.
  * Modification of Chat to Include GUI - Large
    * Create GUI in chat class. Should have full functionality. 
* Research - Priority 3
  * File Transfer Options - Small
    * Finish gathering options for file transfer. Need to pick a method and begin learning how to use it.
  * File Transfer Encryption - Medium
    * Find a way to encrypt file. Can it be done the same way as the messages were?
* Testing - Priority 4
  * Windows Testing
    * Ensure application can run on low and high power machines.
  * Linux Testing (Wine)
    * Test wine compatibility. Does this work? Does anything need to be done for this to work?
  * Mac Testing (x86)
    * Can this application run on Mac? x86 or M1?
## Feature Release 3: File Transfer
Estimated Effort: Large
Estimated Stories with Priority:

| Task  | Category | Priority | Effort | Acceptance Criteria |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
* Documentation - Priority 1
  * Document Architecture - Medium
    * Need to create the architecture to add a GUI onto our chat service. Will cover all parts that need to be coded and modify the Chat class. 
  * Create Sprint Document - Small
    * Update sprint document will all information for this sprint.
* Coding Stories - Priority 2
  * GUI Testing - Medium
    * Ensure GUI has full functionality along side keeping it user friendly. Can handle invalid inputs, errors and is easy to use.
  * File Encoder/Decoder - Medium
    * Class to encode/decode files before sending. Used to go from a file object to something that can be sent as a message payload.
  * File Receiver - Medium
    * Class to receive a file.
  * File Sender - Medium
    * Class used to send a file.
* Research - Priority 3
  * File Transfer Encryption - Small
    * Finish gathering information on how a file can encrypted. Need a decision here on what will be used.
  * Encrypted Contact Book - Medium
    * Need to find a way to have a contact book. This should store name, IP address and port. Stored in a file and encrypted. Key for this encryption should be only known by the user.