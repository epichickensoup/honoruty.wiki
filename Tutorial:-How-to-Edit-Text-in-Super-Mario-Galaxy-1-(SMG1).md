In the olden days, you had to use a hex editor to make changes to messages in Super Mario Galaxy. Now you can use this editor, which makes it a little easier.

### Step 1 - Rip the message file
I used [WiiXplorer](https://wiibrew.org/wiki/WiiXplorer) to rip the _all_ the game files, but as long as you get `files://UsEnglish/MessageData/Message.arc` (or `files://EuEnglish/MessageData/Message.arc` in Europe) you will be OK. (You can actually use any language you want! Just rip its respective `Message.arc`.)

### Step 2 - Arc Tools
Use the ARC tools by Lunaboy and RenolY2 to extract the message files. You can download these ARC tools [here](https://drive.google.com/file/d/0BxbrHNcXQR26RjgyUUc3MS1mU3M).

Drop the `Message.arc` file on `yaz0dec.exe`, and it will create a file called `Message.arc 0.rarc`. Then drop the new `Message.arc 0.rarc` onto `rarcdump.exe`. It will create a folder.  In this new folder, you will find another folder named `usenglish` (or `euenglish`). Inside that folder should be three files: `message.bmg`, `messageid.tbl`, and `struct.tbl`. We will be editing `message.bmg`; however, `messageid.tbl` is required for proper XML creation.

### Step 3 - msg2xml.py
Download the python scripts in this project (you'll need a [a new version of Python](https://www.python.org/downloads/), as well as Python on path for Win users). `message.bmg` and `messageid.tbl` must remain in the same folder. Now, drop `message.bmg` onto `msg2xml.py`. The script will create a new file called ``.

### Step 4 - editing the XML.
Unfortunately, what you can do with the edited XML is limited. You cannot add messages to the file; all custom text has to replace existing messages. With that out of the way, let's go replace some text! 

***

Thanks to Bussun for the information concerning European files.