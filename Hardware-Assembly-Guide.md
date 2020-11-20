# Introduction to DIY guide.

Even though this is a DIY electronics project, no coding is required at all, and only a limited amount of soldering is needed. The D1 mini board (with the ESP8266 WiFi module) handles powering the chip via USB, and enables uploading the firmware over the same USB connection from PC or Mac.   
Continue reading for the USB powered version.   
Click [here](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/wiki/Hardware-Assembly-Guide#assembling-battery-version) to jump to the battery powered version.

## Parts Needed

I purchased all of the components off of Amazon. Here are some Amazon links.   
(DISCLAIMER: I take no responsibility for the components you choose to buy, you do so at your own risk!).

* D1 mini (ESP8266) - Make sure to get one with 4M Bytes of flash (not D1 mini lite with only 1M Byte flash!) [Amazon](https://www.amazon.com/dp/B076F52NQD/ref=cm_sw_r_cp_api_i_j8BMFbVMD981K?_encoding=UTF8&psc=1)
* RGB LED - Common Anode - I am using a single LED off of some 5v LED tape. This has great solder points and already has the resistors built in. [Amazon](https://www.amazon.com/dp/B08CXQ2Q6Y/ref=cm_sw_r_cp_api_i_ZuHMFb9DC0RYG?_encoding=UTF8&psc=1)
* Small amount of wire. I'm using some 5 conductor flat wire for LED tape. [Amazon](https://www.amazon.com/dp/B089N4SWC1/ref=cm_sw_r_cp_api_i_9yHMFbMJH4DRB)
* USB to Micro USB cable and a 5V power source (one per unit).
* #3 3/8" screws x 4
* And of course solder and a soldering iron.


## Soldering the circuit
The circuit itself is quite simple, but the size of it can make the soldering process a bit tricky. Having something to hold the components in place while soldering is a great help.

The LED strip has four pads - Blue, RED, GREEN, and Positive +. The length of each wire is very important to not crowd the case or break the contacts.  
Color  |  Length
-------|---------
Blue | 32mm
Red | 32mm
Green | 30mm
Black | 21mm

![](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/blob/master/Assembly_Photos/LED.JPG)

Connect the wires as follows.  
Color  |  Pin
-------|-------
Blue  | D0   
Red  | D1  
Green  |  D2   
Black  |  5V  

![](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/blob/master/Assembly_Photos/D1_LED.JPG)

Once connected CAREFULLY bend the wires underneath the LED and route them around the silver box as shown in the picture above.  
When finished, I suggest you go [here](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/wiki/Programming-Guide) and program the board and check for correct operation before continuing on and install it into the case.

## Printing Case
Print in any material you like. I used PETG with a 0.4mm nozzle at 0.25mm layer height.   
The dome for the LED was printed in clear PETG 0.25mm layer height 2 parameters and 5% infill with 2 top and bottom layers.   
The trick with the dome is to uses as little material as possible too allow as much light through as possible.    
No supports are needed for any pieces if they are oriented correctly.

## Assembling The Case
Once you have printed all the the case parts assembly is quite simple.
* Insert the D1 board into the case bottom. You may need to sand the edges of the board a little to get it to slide in easier (See Photo Below).
* Press the Dome into the opening in the top. It should just snap into place. If needed you can use a little super glue.
* Place the top onto to bottom. Be sure to align the dome over the LED. (The dome is not centered on the top.)
* Use 4 screws to attach the top. 

![](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/blob/master/Assembly_Photos/D1_LED_In_Case.JPG)
![](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/blob/master/Assembly_Photos/USB_Version.JPG)


# Assembling Battery Version
This version is much more complicated an requires a bit of modification to the individual parts.

## Parts Needed
* Everything listed in the above [parts list](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/wiki/Hardware-Assembly-Guide#parts-needed).
* D1 Battery Shield [Amazon](https://www.amazon.com/dp/B0855RYB5J/ref=cm_sw_r_cp_api_i_V7BMFbVTESWP2?_encoding=UTF8&psc=1)
* 500mAh 3.7v Lithium Ion pack (Must Be 33mm x 25mm x6mm to fit in the case) [Amazon](https://www.amazon.com/dp/B07TS8M2FK/ref=cm_sw_r_cp_api_i_05BMFbX8CPVRC?_encoding=UTF8&psc=1)
* Micro latching switch 7mm X 7mm [Amazon](https://www.amazon.com/dp/B07F72G225/ref=cm_sw_r_cp_api_i_2vHMFb5C7TZ7A?_encoding=UTF8&psc=1)
* Small heat shrink tubing
* Hot Glue

## Assembling the Components.
* The first step is to remove the battery connector from the battery shield. Apply a little heat from the soldering iron and use pliers to pull the connector off. Be careful because we will be soldering the battery wires directly to the pads where the connector was.
* Cut the power connector off of the battery and leave 30mm of wire attached to the battery.   
DO NOT CUT BOTH WIRES AT THE SAME TIME!!! If you do you will short the battery at that can cause a FIRE!!! USE EXTREME CAUTION!!
* Solder the battery wires to the pads on the battery shield. The pads are labeled. Red + Black - Move the wires to the left so they can bend over the notch on the left side of the board. Use some hot glue to glue the wires down to the board. This will prevent them from breaking. (See Photo Below)

![](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/blob/master/Assembly_Photos/Battery_And_Board.jpg)

* Solder the header pins to the battery shield as show in the picture above. Note that one pin is removed from the right side. The only pin that must be soldered is the GND pin. Other than that solder as many pins as you'd like to secure them to the board.
* Use a continuity tester to find which two pins on the micro switch latch closed when the button is pressed. The ones I have are DPDT so there will be 2 sets that work. Cut off all 4 other pins.
* Solder 2 24mm long wires to each pin of the switch and seal with heat shrink tubing.
* Solder one wire from the switch to the remaining 5V hole of the battery shield.
* Solder the Remaining switch wire to the 5V hole on the D1 Mini from the underside. Silver rectangle WIFI module is the top. (See Photo Below)   
Before continuing, make sure the switch is in the off position. We don't want to be soldering on live components.

![](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/blob/master/Assembly_Photos/D1_Battery_and_Switch.JPG)

* Slide the D1 board onto the header pins on the battery shield. Make sure to push it all the way down until the two USB connectors are touching. Then solder the matching pins that you soldered on the battery shield. Be sure to also solder pins D0, D1, D2, D3 and GND. This will make soldering the led easier.
* Solder the wires to the LED strip, it has four pads - Blue, RED, GREEN, and Positive +.  
The length of each wire is very important to not crowd the case or break the contacts.   

  Color  |  Length   
  -------|---------  
  Blue | 32mm  
  Red | 30mm  
  Green | 30mm  
  Black | 21mm  

![](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/blob/master/Assembly_Photos/LED.JPG)


* Connect the wires as follows.    

  Color  |  Pin   
  -------|-------  
  Blue  | D0     
  Red  | D1   
  Green  |  D2     
  Black  |  5V   

![](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/blob/master/Assembly_Photos/D1_Battery_Assembled.JPG)

* Once soldered CAREFULLY bend the wires underneath the LED and route them around the silver box as shown in the picture above.
* Once you have finished soldering everything I suggest you go [here](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/wiki/Programming-Guide) and program the board and check for correct operation before continuing on and install it into the case.

## Assembling The Case
Once you have printed all of the pieces assembly is quite simple.
* Place the battery into the bottom of the case with the wires going into the cutout on the left side of the case.
* Slide the button through the hole on the right side of the case. Be sure to have the wires on the left side.
* Place the boards into the case on top of the battery. Make sure that the boards are pushed all the way to the back of the case where the large opening is. You may need to sand the edges of the board slightly to make it easier to insert.

![](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/blob/master/Assembly_Photos/D1_Battery_In_Case.JPG)
   
Be sure to pay attention to the battery and switch wires to avoid pinching or breaking them.
* Press the Dome into the top from the side with the raised tabs. It's a snap fit but if needed you can use super glue.
* Slide the top onto the case bottom. The long skinny tab goes between the boards and the case opposite the usb connectors. Make sure the LED signs up with the dome.
* Insert 4 screws.

![](https://github.com/JasonArh/ATEM_tally_light_with_ESP8266/blob/master/Assembly_Photos/Battery_Version.JPG)

## Opperation
Once everything is assembled you're ready to go. Here are some tips with how the battery case operates.
* Battery life is a little over an hour and a half and charges to full in less than half an hour.
* The top USB port can be used to program the board and provide power if you do not wish to use the battery.   
It is recommended that you have the switch in the off position when plugging into a computer.
* The bottom USB port is for charging the battery. There are some LEDs inside that will light up to show status. Red= Charging. Blue= Charged.   
You can use the Tally Light while it is being charged off of USB.