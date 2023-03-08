This document covers the architecture for file transfer. While creating this functionality, Tkinter will be use for the GUI portion and for the emojis, openmoji will be used as a source. Please see [this link](https://docs.python.org/3/library/tkinter.html) for more information on Tkinter and see [this link](https://openmoji.org/) for information about openmoji.
  
## Prerequisites
Before we implement emojis, file transfer must be complete. 
  
## Major Backend Components
The backend for emojis will utilize the our emoji pack which can be found in our application's files. Besides this, we will need a way to communicate that a emoji is in a message. This will be done by having all chat messages scanned before being display. Emojis will be denoted by having a colon on either side of an emoji's ID. For example, the emoji for a smile would be : smile :, which can easily be detected by scanning through a message. In this scanning, we will look for any work with a colon on either side and no spaces. 

Once a emoji is found in a message, it will need to be displayed on the front end. No images are transferred to send emojis, only text. This keeps messaging quick and avoids using bandwidth when not needed. 

## Major Frontend Components
In the chat screen, a button needs to be added for emojis. This should then bring up a list of emojis, which scrolls if possible. At the start, as many emojis from the pack should be displayed as possible. In addition, this menu should be made such that it would be easy to add more in the future. 

As stated above, emojis will not be transferred as images. So, the code we have for embedded image transfer will not be usable. When an emoji is identified in a message, it must be displayed embedded in text. When a user is typing and selects and emoji, it should be displayed embedded on the chat bar if possible. 

## Emojis to be Used:  
Smile - :1F603:  
Laugh - :1F602:  
Wink - :1F609:  
Hearts - :1F970:  
Kiss - :1F618:  
Thinking - :1F914:  
Shush - :1F92B:  
Eyes Rolling - :1F644:  
Sleeping - :1F634:  
Sick - :1F922:  
Hot - :1F975:  
Cold - :1F976:  
Frown - :2639:  
Thumbs Up - :1F44D:  
Thumbs Down - :1F44E:  