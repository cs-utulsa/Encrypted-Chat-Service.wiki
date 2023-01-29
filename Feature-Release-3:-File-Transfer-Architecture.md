This document covers the architecture for file transfer. While creating this functionality, Tkinter will be use for the GUI portion and for the user to select what file should be sent or where it should be put. Please see [this link](https://docs.python.org/3/library/tkinter.html) for more information on Tkinter and it's use.
  
## Prerequisites
Before file transfer can be implemented, our encryption will need to modified to support encrypting the file. 
  
## Major Backend Components
The first step in getting file transfer working will be to prompt the user to select a file to transfer. This should come up when the attach file button is clicked. We will use Tkinter to bring up the file explorer for the user to select the file. On this is done, we must read the file in. We should be able to support almost any file type.

Once our file has been read in, it must be encrypted. Please see the encryption architecture for details on how our encryption functions. The file should be able to encrypted normally as the payload, but may require some modification.

With our encrypted file, we are ready to send it. However, the user should be given an option to send a file or to cancel. We should do this because someone may select the wrong file which they may not want sent. The data for the file itself can be sent in the payload of a message, but this will need special headers to indicate a file is being sent. What the format of the file is will also need to be included, as well as the title. 

When the file is send, the client needs to be able to properly receive it and decrypt it. Once this is done, the user should have the option to download the file or not, after being shown the name and format, and if they decide to download it, Tkinter should be used again for the user to select where to place the file. 

## Major Frontend Components
In the chat screen, the button for file transfer needs to be enabled and cause the program to call a method for file selection and to start reading in the file. We will then also need a chat item for a file. Discord can be seen as a good example for this. When a file is received, it should show in chat as a message, which the user can click on to download. 

## Classes Required
First, a class called fInput should be created. This class should handle the process of reading in and reading out a file. 

Second, a class called fEncrypt. This class should handle formatting and encrypting the file. 