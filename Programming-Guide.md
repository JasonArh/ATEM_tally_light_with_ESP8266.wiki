#Programming Guide
Here are the details for programing the D1 Mini.

## Driver
In order for the D1 mini to connect with your computer you need to install the following driver:
* https://www.wemos.cc/en/latest/ch340_driver.html

## Arduino IDE
The Arduino IDE is used to program the D1 mini. You can download it for free at https://www.arduino.cc/en/Main/Software

Once the Arduino IDE is installed two things needs to be done before we can program the D1 mini.
1. Setup ESP board manager
In in order for the Arduino IDE to be able to program the D1 mini it needs a board manager to do so.
* 1. Open the Arduino IDE you just installed
* 2. Open the **preferences** window by selecting Files -> Preferences
* 3. Copy and paste the following link into the "**Additional Boards Manager URLs:**" field.
* `https://arduino.esp8266.com/stable/package_esp8266com_index.json`