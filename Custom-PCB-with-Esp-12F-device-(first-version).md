<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/turn%20on.gif" width="400" />   

# List of contents
* [Function of the switches](#function-of-the-switches)  
* [How the buttons work](#how-the-buttons-work)  
* [How to calibrate buttons](#how-to-calibrate-buttons)  
* [Parts list](#parts-list)  
* [Schematic and EasyEDA project](#schematic-and-easyeda-project)  
* [Programming Esp-12F](#programming-esp-12f)  
* [Additional info](#additional-info)  
* [Pictures](#pictures)  

# Function of the switches
<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/switches.jpg" width="400" />    

There are 2 switches at the top of the PCB. The one of the right is a power switch. The one on the left connects GPIO 0 of Esp-12F to GND (allowing it to be programmed). "W" - working mode, "P" - programming mode.  

# How the buttons work
There are 6 buttons, Esp-12F has only 9 "general purpose input-output" (GPIO) pins (excluding RX and TX pins), 5 of them are used to connect RFID module, 2 of them are used to connect the display. As you can see there is not many pins left, for that reason all the buttons are connected to "analog to digital converter" (ADC) pin. The program reads voltage of the ADC pin and determines what button is pressed depending on the voltage. Resistors with different values are connected to buttons resulting in a set of voltage dividers.

<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/schematic_buttons.png" width=400 />

When you buy resistors they usually have a percentage value (tolerance) in their description. That percentage (e.g. 5% or 1%) is how innacurate may be the resistors. For example:
1k resistor (1000 Ohm) with 5% tolerance can have the real resistance of 1.05k (1050 Ohm).  
1k resistor (1000 Ohm) with 1% tolerance can have the real resistance of 1.01k (1010 Ohm).  
As you can see the lower the tolerance the better the accuracy.

For this project I used 5% resistors, the inaccuracy of them as well as the changing voltage of the battery (as it discharges) influences the analog readings used to detect buttons being pressed. This is solved in the following 2 ways:  
1. The code auto adjusts the expected readings of all buttons (that is the reason for the 10k resistor that pulls ADC high even when no buttons are pressed, it provides the reading that decreases respectively to battery level and becomes reference point to adjust other expected readings).  
2. The readings of the ADC pin when buttons are pressed have to be copied into the code (Buttons.cpp file) which is described in the following section.  

# How to calibrate buttons
First get the reading values for each button when it's pressed, see this video on how to do it:  
https://www.youtube.com/watch?v=T5_B_4qfb1Y   
(values in the top-right corner are the readings to get)

In the video I navigate to "buttons calibration" from the menu and well working buttons are required for that so it is the best to enter that "button calibration" mode programatically by temporarily replacing 1 line from GUI.cpp in the `void GUI::Init()` method. The line to replace is:  
```cpp
gui_mode = MODE_INTRO; 
```  

It should become:
```cpp
gui_mode = MODE_BUTTON_CALIBRATION_VIEW;
```  

This way after uploading the code and turning on the device you'll see the numbers presented in the video that will finally have to be copied into the following part of Buttons.cpp file:  

```cpp 
ButtonMap buttonMap[BUTTON_COUNT] = {
 44.5, BUTTON_NONE, "NONE", [](){},
 82.0, BUTTON_UP, "UP", [](){},
 150.0, BUTTON_DOWN, "DOWN", [](){},
 243.0, BUTTON_LEFT, "LEFT", [](){},
 342.0, BUTTON_RIGHT, "RIGHT", [](){},
 480.0, BUTTON_YES, "ACCEPT", [](){},
 660.0, BUTTON_NO, "DECLINE", [](){},
};
```  

# Parts list 
- [PCB](https://easyeda.com/michalmonday17/rfid-cloner-without-cp2102) (￡5.57 from JLCPCB for 10 copies)  
> OSH Park is too costly (because of the size of the board), it's much cheaper to order from JLCPCB in this case. I listed few [assembled PCBs on Tindie](https://www.tindie.com/products/michalmonday/pimp-my-rc522-board-gameboy-style-esp-12f-based/), if you need the plain PCB without any parts just let me know.       
- [Esp-12F](https://www.aliexpress.com/item/Free-shipping-10pcs-ESP8266-serial-WIFI-wireless-module-wireless-transceiver/2037396994.html) (£2)  
- Display ([4-pin I2C SH1106](https://www.aliexpress.com/item/1PCS-1-3-OLED-module-white-blue-color-128X64-1-3-inch-OLED-LCD-LED-Display/32683739839.html)) (£3)  
- RFID module ([RC522](https://www.aliexpress.com/item/13-56MHz-RFID-Module-For-Arduino-MF-RC522-RC-522-Reader-Writer-Sensor-Card-Module-I2C/32785550279.html)) (£1)  
- Battery ([Li-on 3.7V 350mAh 303040](https://www.aliexpress.com/item/1-2-4Pcs-303040-lithium-polymer-battery-Rechargeable-Li-ion-Battery-3-7V-350-mAh-With/32957251209.html)) (£4)
> It just fits perfectly
- Voltage regulator [AMS1117-3.3V](https://www.aliexpress.com/item/50PCS-AMS1117-series-AMS1117-3-3V-AMS1117-ADJ-AMS1117-1-8V-AMS1117-1-2V-AMS1117-5/32844980545.html) (£1.5)  
- Buttons (6x [6\*6\*5mm silicone silent SMD](https://www.aliexpress.com/item/50PCS-lot-Silent-button-6-6-5MM-Silicone-switch-SMD/32788804498.html)) (£2)  
- Switches (2x [MSK-12C02](https://www.aliexpress.com/item/50Pcs-Mini-7-Pin-On-Off-1P2T-SPDT-MSK-12C02-SMD-Toggle-Slide-Switch-For-MP3/32839604589.html)) (£2)  
- [0603 SMD Resistors](https://www.aliexpress.com/item/100pcs-0603-SMD-1-8W-chip-resistor-resistors-0-ohm-10M-0R-1K-4-7K-4K7/32847135098.html) (~£0.6 each type, it may be cheaper to find a ready set of different values) 
    - 2x 10k
    - 1x 4.7k 
    - 1x 2.2k 
    - 2x 1K
    - 1x 680 Ohm  
    - 1x 470 Ohm  
    - 1x 220 Ohm  
- [Standard through-hole resistors](https://www.aliexpress.com/item/100pcs-set-1-4W-Resistance-1-Metal-Film-Resistor-Pack-Assorted-Kit-1K-2K-4-7K/32861819464.html) (£2)  
    - 1x 100k  
    - 1x 220k  
> These are required because PCB is not perfect and requires cutting one trace and soldering 2 of these. See [Additional info section](#additional-info).  
- [Capacitors](https://www.aliexpress.com/item/100pcs-1PF-10UF-0603-SMD-50V-X7R-10-100nf-104K-4-7UF-1UF-10UF-2-2UF/32883367230.html) (~£1 each type)  
    - 2x 10uF   
    - 1x 1uF   
- [Male 51005 2.0mm connector](https://www.aliexpress.com/item/10pcs-5pairs-51005-Male-Female-Connector-SYMA-X5C-X5A-X5SW-2-0mm-2-Pin-Battery-Connector/32823826991.html) (£2)  
> Beware because they're selling female as male and vice-versa, I didn't pay attention to the pictures and had to order again after receiving female connector that supposed to be male. This connector is not essential for this device, it just allows charging it conveniently with a charger like [this](https://www.aliexpress.com/item/4pcs-3-7V-JJRC-H31-400mAh-3-7V-30C-Lipo-Battery-and-4in1-Battery-charger-box/32831397411.html).    

# Schematic and EasyEDA project
https://easyeda.com/michalmonday17/rfid-cloner-without-cp2102

# Programming Esp-12F
FT232RL module is required.  
<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/ft232rl.jpg" width="400" />  

The PCB has pins at the side that fit that module perfectly, FT232 can be insterted and with a little pressure no soldering is required.   
<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/programming%20pins.jpg" width="400" />   

<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/ft232rl%20inserted.jpg" width="400" />   <br>

## Steps:
### 1. Turn off the device and flip the left switch towards letter P (meaning "programming").  
### 2. Insert the FT232RL module into the device as shown on the images above, then plug FT232RL into USB port in your PC.  
### 3. Turn on the device (by using the right switch).  
### 4. Install required libraries in Arduino IDE.  
[Esp8266 for Arduino](https://github.com/esp8266/Arduino#installing-with-boards-manager) - the `Installing with boards manager` section (in README.md of the linked github repository) explains how to install it.  


The three additional libraries ([Rfid](https://github.com/miguelbalboa/rfid/), [Esp8266 OLED](https://github.com/ThingPulse/esp8266-oled-ssd1306/), [LinkedList](https://github.com/ivanseidel/LinkedList)) should be put in the "libraries" folder on the Arduino IDE installation path. On my PC it's:  
`C:\Program Files (x86)\Arduino\libraries`  

If you're not sure whether the you copied them properly, the structure of the folders/files should be as on the following example:  
`Arduino\libraries\LinkedList\README.md`  
`Arduino\libraries\rfid\README.rst`  
`Arduino\libraries\esp8266-oled-ssd1306\README.md` 
 
You can download the updated versions of these libraries (hoping they will work), or you can use the ones [included in this repository](https://github.com/michalmonday/RFID-cloner/tree/master/rfidCloner%202/src/Working%20copy%20of%20libraries%20(in%20case%20if%20these%20will%20be%20modified%20in%20future)) which I recommend.  

### 5. Open the project in Arduino IDE.  
[Download the whole repository](https://github.com/michalmonday/RFID-cloner/archive/master.zip), unzip it and navigate to: `RFID-cloner\rfidCloner 2\src\rfidCloner_2\`, then open `rfidCloner_2.ino` file. and select the following settings:  

![settings image](https://camo.githubusercontent.com/d30cec81ca987c070bb87b6a17ad81a9f7631723/68747470733a2f2f692e696d6775722e636f6d2f557a4f746449692e706e67)  


### 6. Press upload button in Arduino IDE and apply some "sideways" pressure on the FT232RL to make sure its' pins are in contact with the metal holes of the device at all time during upload (see gif below).  

<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/programming_gif.gif" width="400" />   

The code should start compiling and uploading.  

### 7. After upload is complete, remove the FT232RL, slide the left switch towards letter "W" (meaning "working mode") and reset device by using right switch (power switch).   

# Additional info
The PCB is not perfect and requires:
- cutting one trace  
- adding 2 "through hole" resitors  
- adding 1 wire connection  
See image below:  
<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/trace%20to%20cut.jpg" width="400" />    

There's a layer of around 2-3mm hot glue between the battery and RC522 module. RC522 cannot sit directly on the battery because it interferes with RFID communication (cards were unable to read or readings were incomplete until I moved it away).  
 
<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/hot%20glue%20distancing.jpg" width="400" />   

Before soldering display and rfid module use hot glue or blue tac to position them. Re-positioning may bevery difficult if all the pins are soldered already.  

# Pictures
From the back:  
<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/back.jpg" width="400" /> <br>  

<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/side.jpg" width="400" /> <br>  

<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/insides.jpg" width="400" /> <br>  

Comparison with previous version size/shape:  
<img src="https://raw.githubusercontent.com/michalmonday/files/master/RFID-Cloner/images%20first%20PCB/comparison with previous.jpg" width="400" /> <br>  

