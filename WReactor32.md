The WReactor32 is based around the ESP32-WROVER module.
The successor to the Reactor Zero, this came about due to sourcing issues with the Zero's most important component; the SAMD21G18.

![WREACTOR32 PCB](https://github.com/joymonkey/logicengine/blob/master/docs/img/WREACTOR32-PCB.png?raw=true)

Initial board design is based around an off-the-shelf Lolin D32 Pro board, which incorporates the WROVER module with a USB circuit, an SD card reader, and breakout for the I2C pins.

We now use 3 buttons and one trimpot to manually configure logic display settings. Hold Adj.Front or Adj.Rear for a second to enter adjustment mode for either display. With each short press of the same Adj button, the adjustment mode will cycle through "Shift Color Hues", "Adjust Brightness", "Adjust Fade Speed", "Adjust Pause Time". A short press of the Palette button will cycle through the preset color palettes.
Once settings are to your liking, hold the Adj button again for over a second and the settings will be saved.

The Arduino IDE can be used to upload new firmware to the board via USB. In some cases IO0 pin will need to be connected to GND to put it into  upload mode. IO0 is also known as Serial2 TX on our WReactor32 board.
