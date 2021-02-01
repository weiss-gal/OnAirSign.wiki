**Under construction**

Start here if you are looking to set up your own On Air Sign
# Prerequisites 
## Skills
Some skill in electronics and programming will make it a software ride, but curiosity and resourcefulness can be enough
## Software requirements
* A computer running windows 10 (Windows 8.1 may work as well, but I haven't tested that)
## Hardware requirements
* An Arduino Nano or any arduino Nano clone - like this one: [Geekcreit Arudino Nano clone](https://www.banggood.com/Geekcreit-ATmega328P-Nano-V3-Module-Improved-Version-With-USB-Cable-Development-Board-Geekcreit-for-Arduino-products-that-work-with-official-Arduino-boards-p-933647.html?cur_warehouse=CN&rmmds=search)
* A USB to MicroUSB cable (included in the item in the previous line) 
* MAX7219 Led Matrix with compatible wires - like this one: [MAX7219 Dot Matrix Module](https://www.banggood.com/MAX7219-Dot-Matrix-Module-4-in-1-LED-Display-Module-p-1072083.html?cur_warehouse=CN&rmmds=search)
* **Optional:** A half size breadboard - line this one: [Mini Breadboard](https://www.banggood.com/5pcs-Mini-Breadboard-Protoboard-DIY-Kit-Universal-Transparent-Solderless-SYB-170-Breadboard-170Tie-points-Prototype-Boards-35X47MM-p-1457781.html?cur_warehouse=CN&rmmds=search)

# Wiring the Arduino to LED matrix
Connect the Arduino pins (using the provided wires) to the LED matrix according to the following diagram, if you use female-to-female cables - no soldering would be required. Alternatively - if you are using the optional breadboard - you would need a female-to-male wires.

![Connecting arduino to LED matrix diagram](https://github.com/weiss-gal/OnAirSign/blob/master/docs/wiki_images/led_matrix_connection_diagram.svg)

# Loading the firmware to the arduino board
1. Download the arduino part code from here: [https://github.com/weiss-gal/OnAirSign-Arduino](https://github.com/weiss-gal/OnAirSign-Arduino)
  - The simplest way would be to click the "Code" button at the top right corner and then "download ZIP" 
2. Download the arduino IDE from here: [https://www.arduino.cc/en/software](https://www.arduino.cc/en/software)
  - Don't forget to install 

# Getting the host (windows) application

# Let's start