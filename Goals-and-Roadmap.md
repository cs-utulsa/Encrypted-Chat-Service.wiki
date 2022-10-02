### Product Vision

Modern day chat services, such as google chat or whatsapp, claim to be end to end encrypted. While the messages may be encrypted in transmission, they are still vulnerable. All major chat services today use a central cloud server. This comes with several benefits, including easily finding contacts, messages being saved, messaging across devices and more. While this central cloud server is very useful, it also creates a vulnerability. If you look at the news, data breaches happen all the time. Facebook for instance seems to get breached every couple years. These cloud servers for chat services are no different. The central server can be breached, leading to all users of that service having their messages compromised. Should someone have sent sensitive data with these services, it could be out in the wild after a breach.

For everyday communication, these cloud based services are great. However, for more secure or sensitive messages they fall short. Here is where this application comes in. Our goal in creating this is a secondary, very secure, line of communication. One which is immune to large data breaches. Once complete, it should also feature file transfer, group chats and more. In a corporate environment, this service could be used for sending sensitive files, such as certificates or documents containing PII, as well as messages which are of a sensitive nature. For the everyday consumer, it could be used for secure communication with family members, friends or companies they need to submit sensitive data to. An example would be a consumer trying to communicate with their lawyer. With use of this app in place, communication and information will be secure.

In this application, we plan to use TCP. This internet protocol features reliable delivery of messages and error detection. Today it is the gold standard of communication protocols. To avoid the dangers of a cloud server, this chat service will be peer to peer connection based. Alongside TCP, we plan to use elliptic curve encryption to establish a secure connection and protected all messages being sent. When a communication link is being established, elliptic curve comes into play. Before any messages can be sent, it carries out a handshake between the two clients to ensure the connection is secure, data sent will be encrypted and the encryption used every time a new connection is made is unique. These features will make for a secure service everyone from an average user to a security professional can use and trust.  
  
### Hardware and Software Support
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
