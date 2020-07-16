### Step 1 - Rip the message file
I used [WiiXplorer](https://wiibrew.org/wiki/WiiXplorer) to rip the _all_ the game files, but as long as you get `files://UsEnglish/MessageData/Message.arc` (or `files://EuEnglish/MessageData/Message.arc` in Europe) you will be OK. (You can actually use any language you want! Just rip its respective `Message.arc`.)

### Step 2 - Arc Tools
Use the ARC tools by Lunaboy and RenolY2 to extract the message files. You can download these ARC tools [here](https://drive.google.com/file/d/0BxbrHNcXQR26RjgyUUc3MS1mU3M).

Drop the `Message.arc` file on `yaz0dec.exe`, and it will create a file called `Message.arc 0.rarc`. Then drop the new `Message.arc 0.rarc` onto `rarcdump.exe`. It will create a folder.  In this new folder, you will find another folder named `usenglish` (or `euenglish`). Inside that folder should be three files: `message.bmg`, `messageid.tbl`, and `struct.tbl`. We will be editing `message.bmg`; however, `messageid.tbl` is required for proper XML creation.

### Step 3 - Converting message.bmg to an XML
Download the release of this project (you'll also need [a new version of Python](https://www.python.org/downloads/) if you don't already have it). `message.bmg` and `messageid.tbl` have to be in the same folder. Now, drop `message.bmg` onto `msg2xml.bat`. The script will create a new file called `message.xml`!

### Step 4 - Editing the XML
Unfortunately, what you can do with the edited XML is limited. You cannot add messages to the file; all custom text has to replace existing messages. With that out of the way, let's go replace some text!

You can change any text entry in the XML file. If you want to add an emoji, use `<emoji name="button_a" />`.  A (probably) complete list of the emojis you can use can be found [here](https://github.com/epichickensoup/honoruty/blob/master/csv/emoji_hex.csv).  The color tag is formatted `<color name="pink" />`, and you can use the colors listed [here](https://github.com/epichickensoup/honoruty/blob/master/csv/color_hex.csv). If you want to write Mario's name, don't.  Instead, use the `<pluber style="name" />` tag. Check the file and the [`csv` folder](https://github.com/epichickensoup/honoruty/tree/master/csv) for the other tags you can use!

### Step 5 - Converting the XML back into a BMG
As long as `message.xml` and `message.bmg` are in the same folder, drag the XML file onto `xml2msg.bat` and `message.bmg` will be replaced!

### Step 6 - Arc tools again
Remove `message.xml` from the `usenglish` (or `euenglish`) folder, so that it only contains `message.bmg`, `messageid.tbl`, and `struct.tbl`.
Now, drag the `usenglish` (or `euenglish`) folder onto `rarcpack.exe`, then drag the new `usenglish.arc` (or `euenglish.arc`) onto `yaz0enc.exe`. The new file will have the extension `.yaz0`. Now, regardless of your region, rename the file to `Message.arc` (Windows will complain about you changing the file extension... do it anyway!!).

### Step 7 - Patching
Replace the `Message.arc` file in your language folder with the `Message.arc` you just created.

If you're using [Riivolution](https://www.wiibrew.org/wiki/Riivolution), you can use a variation of [this patch template](https://rvlution.net/wiki/SMG-Template.xml). Place this template in `apps/riivolution/`  Next, create an `smg` folder in the root of your SD card, and then put your new `Message.arc` in `smg/UsEnglish/MessageData/Message.arc` (or `smg/EuEnglish/MessageData/Message.arc`).



***

Thanks to Bussun for the information concerning European files.