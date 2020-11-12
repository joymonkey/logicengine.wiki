# Intro
Original Logic Engine kits used two separate "AVR Boards" to control the blinkies. This was later superceded by the "Teensy Reactor" which used the much more powerful Teensy 3.2 to run both front and rear logics. More recent kits have included the "Reactor Zero" board which is based on the Arduino Zero.

# Reactor Zero Variants
## V4/2018 and V5/2019
<img src="https://raw.githubusercontent.com/joymonkey/logicengine/master/docs/img/Reactor-Zero-New-Pins.jpg" width="480">

##  V6/2020 (Blue PCB)
<img src="https://raw.githubusercontent.com/joymonkey/logicengine/master/docs/img/Reactor-Zero-V6-overview.jpg" width="480">

A second set of Serial headers was added, with voltage dividers on each RX pin to make them 5V/3.3V safe without an additional adapter. The Front & Rear headers were changed from 3-pin to 4-pin headers to allow for the new 4-pin 112 LED rear LED board. The I2C pins (SDA and SCL) now have some level shifting mosfets so 5V devices can be used without an adapter. The "Adjust Front/Rear" switch was removed.

# Firmware and Programming 

The latest version of the Firmware by TheJugg1er can be found here: 

<a href="https://github.com/nhutchison/LogicEngine">Logic Engine Sketch</a>

# Connecting LED Boards

# Manual Settings Adjustment

## Palette Adjustment

Each press of the palette button will advance the palette by one color set. There are a total of six sets currently available, but more can be added easily.

After changing the palette, a long press (1.5 seconds or more) will save any changes.

If there have been no short presses (less than 1 second), and the button is long pressed then the display that will be changed will flash. Short presses will change the display.

If multiple long presses are made, the display to change will cycle. The order is:

0 presses - All displays <br>
1 press - Front Top Logic <br>
2 presses - Front Bottom Logic <br> 
3 presses - Rear Logic <br>
4 presses - Both front logics <br>

It then cycles back to all displays.

As noted above, after a short press in any mode where a display is cycled, the long press will exit programming mode, and save and settings.

## Brightness

The Brightness can be changed using the BRI Pot on the board.  Turning Clockwise will increase brightness, anti-clockwise will decrease brightness.

# Serial Communication


# I2C Communication

# Battery Voltage Divider
To allow for the droid's main battery level to be displayed on the logic displays, I added a voltage divider on the Reactor Zero. This takes the voltage from the screw terminal and uses two resistors to divide it down to 10%. At this level the voltage can be safely read by the microcontroller, so with appropriate firmware in place we can display battery level when commanded. A slight modification is needed to allow this.

**V4/V5 Reactor Zero** : On the back of the board you will see a thru-hole labeled "DIV" and another labeled "A5". With your battery connected to the screw terminal, use a multimeter to check DC voltage between DIV and one of the GND pins. It should read approximately 10% of the voltage that you're providing to the screw terminal (so if you've connected a 12V battery, DIV should read about 1.2V). Power off and place a short length of insulated wire connecting DIV and A5, soldering each end in place. Now our firmware will be able to safely read the voltage when it does an AnalogRead on the A5 pin!

**V6 Reactor Zero** : On the front of the board, to the right of the Adjust button, you should see solder-jumper pads labeled A5 on one pad and JP1 on the other pad. With your battery connected to the screw terminal, use a multimeter to check DC voltage between the JP1 pad and one of the black GND pins. It should read approximately 10% of the voltage that you're providing to the screw terminal (so if you've connected a 12V battery, DIV should read about 1.2V). Power off and carefully solder across both pads; this connects that 10% battery voltage to our A5 pin. Now our firmware will be able to safely read the voltage when it does an AnalogRead on the A5 pin!