### Product Vision

Most modern-day chat services, such as Google Chat or Whatsapp, claim that their messaging systems use end-to-end encryption. While it is not uncommon to see some type of encryption used while messages are in transmission, many times vulnerabilities still exist because of message storage in the cloud. 

Cloud storage comes with several benefits for messaging services because it allows them to implement features that make finding contacts, searching message history, and general usability convenient for the customer. However, central cloud servers that store this data present an inherent risk to customers because of frequent data breaches. A breached server could lead to the compromise of customer message history, contacts, and other information.

The risk associated with cloud storage messaging apps makes them unsuitable for sensitive messaging. Our goal with Encrypted Chat is to create a secure line of communication that is resistant to large data breaches and reduces the risk of data exposure. In addition to direct communications, Encrypted Chat will include features such as file transfers, group chats, and more. 

The Encrypted Chat application will use a communications standard called Transmission Control Protocol (TCP) for its messaging feature. This internet protocol features reliable delivery of messages and error detection and is widely considered a “gold standard” in modern protocols. To avoid the risk of cloud servers, this chat service will use a peer-to-peer connection scheme. We plan to use elliptic curve encryption to establish secure connections and to protect all messages being sent and received.

In a corporate environment, this service could be used for sending sensitive files and messages, including certificates, documents, and correspondence containing Personally Identifiable Information (PII). For the everyday consumer, it could be used for secure communication with family members, friends, or companies. With the use of this app, their communication and information will be secure.

  
### Hardware and Software Support
Program Language: Python
Platforms: Microsoft Windows 10 or newer.
Hardware: x86 Based CPU with at least 4 cores.
Languages: English

### Roadmap

MVP: Basic TCP chat between two hosts. Console based

Release 1: Handshake between two hosts before communication and encrypted message payload.

Release 2: Basic GUI

Release 3: File transfer

Release 4: Encryption for file transfer

Release 5: Contact book for IP and port, stored in encrypted file to which only the user knows the key.

Release 6: enhanced GUI to support file transfer and address book.

Release 7: Optional conversation storage in encrypted format on local machine.

Release 8: Group messages

Release 9: Embedded images

Release 10: GUI for group messages


### Extra functionality
emojis, saving group messages, add/remove group members on the fly
