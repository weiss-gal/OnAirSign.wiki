**Under construction**

Start here if you are looking to set up your own On Air Sign
# Prerequisites 
## Skills
Some skill in electronics and programming will make it a swift ride, but curiosity and resourcefulness can be enough
## Software requirements
* A computer running windows 10 (Windows 8.1 may work as well, but I haven't tested that)
## Hardware requirements
* An Arduino Nano or any arduino Nano clone - like this one: [Geekcreit Arudino Nano clone](https://www.banggood.com/Geekcreit-ATmega328P-Nano-V3-Module-Improved-Version-With-USB-Cable-Development-Board-Geekcreit-for-Arduino-products-that-work-with-official-Arduino-boards-p-933647.html?cur_warehouse=CN&rmmds=search)
* A USB to MicroUSB cable (included in the item in the previous line) 
* MAX7219 Led Matrix with compatible wires - like this one: [MAX7219 Dot Matrix Module](https://www.banggood.com/MAX7219-Dot-Matrix-Module-4-in-1-LED-Display-Module-p-1072083.html?cur_warehouse=CN&rmmds=search)
* **Optional:** A half size breadboard - like this one: [Mini Breadboard](https://www.banggood.com/5pcs-Mini-Breadboard-Protoboard-DIY-Kit-Universal-Transparent-Solderless-SYB-170-Breadboard-170Tie-points-Prototype-Boards-35X47MM-p-1457781.html?cur_warehouse=CN&rmmds=search)

# Wiring the Arduino to LED matrix
Connect the Arduino pins (using the provided wires) to the LED matrix according to the following diagram, if you use female-to-female cables - no soldering would be required. Alternatively - if you are using the optional breadboard - you would need a female-to-male wires.

![Connecting arduino to LED matrix diagram](https://github.com/weiss-gal/OnAirSign/blob/master/docs/wiki_images/led_matrix_connection_diagram.svg)

# Loading the firmware to the arduino board
1. Download the arduino part code from here: [https://github.com/weiss-gal/OnAirSign-Arduino](https://github.com/weiss-gal/OnAirSign-Arduino)
  - The simplest way would be to click the "Code" button at the top right corner and then "download ZIP" 
  - Extract the source code to any directory you choose.
2. Download the arduino IDE from here: [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)
  - Don't forget to install 
3. Install the LED matrix library 
  - Open The Arduino SDK and go to _Tools_-> _Manage Libraries_
  - look for MD_MAX72XX library
  - install it by clicking _install_
4. Set up your arduino board
  - In the Arduino SDK click on _Tools_ -> _Board_ and choose **Arduino Nano** from the list (unless you are using another board)
  - In the Arduino SDK click on _Tools_ -> _Processor_ and choose **ATmega328P (Old bootloader)** 
  - In the Arduino SDK click on _Tools_ -> _Port_ and choose the correct port. **Tip** - how do you find the correct port ? clicking on _Tools_ -> _Get board info_ will give you the board data if you choose the right USB port. Otherwise it would fail.
5. Burn the firmware to the board
- In the arduino SDK click on _File_ -> _Open..._ and choose the file **onairsign.ino** which should be in the code direcotry under **onairsign** directory
- On the toolbar click on the _Upload_ (Normally looks like a right-facing arrow) button or press ctrl+u. The SDK will build and load the Arduino firmware. Make sure that you get the _Done uploading_ message on the Status strip (between the editor window and the output window)
# Getting the host (windows) application
1. Download the Host part code from here: [https://github.com/weiss-gal/OnAirSign](https://github.com/weiss-gal/OnAirSign)
  - The simplest way would be to click the "Code" button at the top right corner and then "download ZIP" 
  - Extract the source code to any directory you choose.
2. Download Visual Studio from [https://visualstudio.microsoft.com/downloads/](). The _Community Edition_ is sufficient (and free)
3. Open Visual Studio and choose _Open a project or solution_. 
4. In the file menu that will be opened go to the correct directory (the one from step 1) and choose the file _OnAirSign.sln_.
5. Build the solution: _Build_ -> _Build Solution_ or just press F6
6. The host program will be built in <Your directory>/bin/Release and will include at least 3 files:
- OnAirSign.exe
- OnAirSign.exe.config
- OnAirSign.pdb
<br>for your convenience you can copy these files to any directory and then create a shortcut by doing right-click on OnAirSign.exe and choose _Pin to start_ from the context menu.
 
# Let's start
We're ready - let's start ! 
1. Make sure that the arduino is connected by USB (close the Arduino SDK if you haven't done so)
2. Start the host program by double clicking OnAirSign.exe or the shortcut you created
3. You should get the following program window: 
<br> ![Host program image](https://github.com/weiss-gal/OnAirSign/blob/master/docs/wiki_images/host_program_image.png)
<br> You can also look at the [do-it-yourself "On Air" sign](https://youtu.be/PvdshrXLmXM) - demo clip I uploaded to youtube.

## That's it
The program will now look for the Arduino, it can take up to 10 seconds. When it does, the label near _LED Display_ will change to _Connected_. The _Playback Status_ and _Microphone Status_ shows what is going on on your computer. If the Arduino is connected the same status will be shown on the LED matrix
- Whenever your speaker (or headset) is playing the _Playback Status_ will change to _Streaming_ and the LED matrix will show an activity animation next to the speaker symbol. 
- Whenever your microphone is recording the _Microphone Status_ will change to _Streaming_ and the LED matrix will show and activity animation next to the microphone symbol.
<br> **Now you can finally work from home knowing that your family members are aware of your status and avoid interrupting**. 

