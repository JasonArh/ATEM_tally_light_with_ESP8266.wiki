Here are the details for programing the D1 Mini.

## Driver
In order for the D1 mini to connect with your computer you need to install the following driver:
* https://www.wemos.cc/en/latest/ch340_driver.html

## Arduino IDE
The Arduino IDE is used to program the D1 mini. You can download it for free at https://www.arduino.cc/en/Main/Software

Once the Arduino IDE is installed two things needs to be done before we can program the D1 mini.

### 1. Setup ESP board manager
In in order for the Arduino IDE to be able to program the D1 mini it needs a board manager to do so.
1. Open the **Arduino** IDE you just installed
2. Open the **preferences** window by selecting Files -> Preferences
3. Copy and paste the following link into the "**Additional Boards Manager URLs:**" field.  
  
    `https://arduino.esp8266.com/stable/package_esp8266com_index.json`    
    
     Then close the preferences window.

4. Open the **Boards Manager** window in Tools -> Board:"_board name_" -> Boards Manager...

5. search for **esp8266** and click install. Once done, close the Boards Manager window.

6. Select "**LOLIN(WEMOS) D1 R2 & mini**" in the list of boards through Tools -> Board:"board name" -> ...

### 2. Download Tally light program files

Now we need to download the the files containing the program for the tally light.

1. Download the latest release [here](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/releases). Select **Source code (zip)** and extract the zip files once the download has completed.
2. Open the **Arduino** sketch folder. By default created in **Documents/Arduino** on your computer by the Arduino IDE.
3. Copy and paste the **libraries** and **ATEM_tally_light** folder from the download into the **Arduino** folder (A libraries folder might be there, in that case the content should merge. If not, copy the content of the libraries folder into the Documents/Arduino/libraries folder)

### Programming the D1 mini

By now you should be all set to program the D1 mini by following these steps.

1. Open the **ATEM_tally_light_2_1_LED_Strip.ino** file with the Arduino IDE (placed in Documents/Arduino/ATEM_tally_light_2_1_LED_Strip/ATEM_tally_light_2_1_LED_Strip.ino)
2. Check which COM ports ports are currently available in the Arduino IDE in Tools -> port -> list of COM ports (if none, don't worry)
3. Connect the D1 mini to your computer with a usb cable, and **select** the new COM port that came up. You should now be connected to your board.
4. Hit the **upload** button (2nd button, with an arrow pointing right) and wait for the upload to finish. This can take a few minutes and red text will be shown in the console at the bottom of the window. It might show a few warnings but this is normal. The important part is that a small LED on the D1 mini board should start blinking after a while, and the tally LED will flicker in red, while the console prints out how far it is with uploading the program. It will tell you when it's done in the blue bar above the console. If it fails the bar will turn orange and give an error message.

**Note:** You can reset the WiFi settings of the chip by selecting "Sketch + WiFi Settings", and all settings by selecting "All Flash Contents" in the list under Tools -> Erase Flash: "setting" -> ...

Remember to select "Only Sketch" again, so that future uploads doesn't erase settings unintentionally.

## Initial setup

Once the program is uploaded to the ESP8266 the setup is done with a webpage it serves over WiFi where you are able to see status details, and perform the basic setup.

1. Wait for the LED to turn white (if it turns pink instead, see [Unable-to-access-setup-page?](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/wiki/Programming-Guide/_edit#unable-to-access-setup-page))

2. Connect to the network named "Tally light setup" and open [192.168.4.1](192.168.4.1) in a browser.

3. Set tally name, number & mode, WiFi name & password, IP addresses for the tally light, and the IP address of your switcher or another tally unit already connected.  

   ![](https://github.com/AronHetLam/ATEM_tally_light_with_ESP8266/raw/master/Wiki/DIY_guide/img/Setup_page.jpg)   


   **WARNING:** Do NOT leave the tally lights IP addresses static with values 255. A fresh chip will result in tallyNo and IPs being set to 255, which gives for an invalid configuration resulting in you being unable to reach the setup page.  
 **Preferably** you set a valid static IP, which you also add in your router, so that it doesn't collide with other devices. Disabling static IP will make it harder for you to change settings later on, as you need to find the IP address via the router first.

4. Hit **Save Changes**. You should get a success message. Wait for 5-10 seconds whereafter it reboots with the new settings applied.

   You can now access the setup page by entering the IP address assigned to the tally light while connected to the same network.

Once set up correctly, it will automatically connect to your WiFi and swithcer when powered on.

To get around the ATEM switchers' connection limit of 5-8 clients, v2.0 introduced Tally Server functionality. This makes the system only require one connection from the switcher. An example setup is shown in the diagram below, where arrows indicate the direction of tally data from swtcher/tally unit to client tally unit.

Example setup with tally server functionality

![](https://github.com/AronHetLam/ATEM_tally_light_with_ESP8266/raw/master/Wiki/DIY_guide/img/Example_setup.jpg)

NOTE: As this brings a lot of flexibility with how to connect the units, bear in mind that the ESP8266 isn't that powerful, and is limited to 5 clients each. (In some cases 5 might even be too many).

## Unable to access setup page?

The "Tally light setup" network will be available if the tally light is unable to connect to WiFi, which is signalled with the light being white. When it's connected to a network, you need to access the setup page through it's assigned IP address. There are multiple options if you don't know the IP address.

* Locate the IP address through you routers client list. See your routers manual for how to.
* Connect the tally light to your computer, and open the Arduino IDE. Select the correct COM port, and open the serial monitor (top right button). Select "115200 baud" bottom right in the window, and press the reset button on the tally light. Once connected to WiFi it will print the IP settings.
* Reset the WiFi settings.

### Reset WiFi settings

If the IP settings are invalid, you'd need to either move the tally light out of range of your network or reset the WiFi settings in order to access the "Tally light setup" network.

To reset the WiFi settings select "Sketch + WiFi Settings" in Tools -> Erase Flash: "setting" -> ... and reupload the program.




