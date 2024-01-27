The WReactor32 is based around the ESP32-WROVER module.
The successor to the Reactor Zero, this came about due to sourcing issues with the Zero's most important component; the SAMD21G18. This may have been a blessing in disguise, as it's forced us to up-rev to a much sleeker, more powerful board with a ton of features and a taste that kids love!
New hardware design aside, the big bonus here comes from some very clever firmware that was written for us by Skelmir over on the Astromech.net forum.

![WREACTOR32 PCB](https://github.com/joymonkey/logicengine/blob/master/docs/img/WREACTOR32-PCB.png?raw=true)

Initial board design is based around an off-the-shelf Lolin D32 Pro board, which incorporates the WROVER module with a USB circuit, an SD card reader, and breakout for the I2C pins.
## Web Interface
To get to the boards web interface, connect your computer or phone to the "R2D2" wifi access point, using password "Astromech" and then point your web browser to 192.168.4.1

[![](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/1-home_th.png)](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/1-home.png "home page")
[![](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/2-logics_th.png)](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/2-logics.png "logics page")
[![](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/3-setup_th.png)](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/3-setup.png "setup page")
[![](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/4-firmware_th.png)](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/4-firmware.png "setup page")

[![](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/5-marcduino_th.png)](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/5-marcduino.png "setup page")
[![](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/6-wifi_th.png)](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/6-wifi.png "setup page")
[![](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/7-setuplogics_th.png)](https://github.com/joymonkey/logicengine/raw/master/docs/img/wreactor32/7-setuplogics.png "setup page")

From this page you can make adjustments to the logic display settings, upload new firmware, adjust Marcduino related behavior, reset everything, and play around with logic patterns and animation sequences.

## Resetting Wifi Settings & Disabling Wifi
The "Wifi Rst" button on the board can be used to manually change wifi settings or disable the wifi features entirely. These features were added in the 20211016 firmware update.
* Hold the "Wifi Rst" button for 2-4 seconds will toggle wifi on or off and reboot the board.
* Hold the "Wifi Rst" button for 5+ seconds will reset wifi settings (SSID name & password) back to defaults, and enable wifi. 
## Manual Adjustment
We now use 3 buttons and one trimpot to manually configure logic display settings. Hold Adj.Front or Adj.Rear for a second to enter adjustment mode for either display. With each short press of the same Adj button, the adjustment mode will cycle through "Shift Color Hues", "Adjust Brightness", "Adjust Fade Speed", "Adjust Pause Time". A short press of the Palette button will cycle through the preset color palettes.
Once settings are to your liking, hold the Adj button again for over a second and the settings will be saved.
## Updating Firmware
Firmware can be updated via SD card, or OTA (over the air) via the web interface. Compiled firmware files can be found [here](https://github.com/joymonkey/logicengine/tree/master/wreactor32_firmware).

If using an SD card, save the compiled firmware file as LEngine.bin in the root of the SD card. Press the reset button (next to the USB connector) and the board will start to itself. This will take about 60 seconds, and during this time the board may appear to have frozen, give it some time and when complete the board should restart and begin the usual logic display patterns, and status LED blinking again.

To do an OTA update, connect to the board as described above in the 'Web Interface' section. Go to the Setup->Firmware page. Click the 'Choose File' button and point it towards your LEngine.bin firmware file. Click the 'Reflash' button and the file will begin to transfer over wifi and be flashed to the board. During this process the Logic Displays will show a bar graph indicating progress, and the board will restart once complete.

The Arduino IDE can also be used to customize, compile and upload new firmware to the board via USB. In some cases IO0 pin will need to be connected to GND to put it into  upload mode. IO0 is also known as Serial2 TX on our WReactor32 board.

Skelmir's firmware source can be found [here](https://github.com/reeltwo/WLogicEngine32). You will also need the [FastLED library](https://github.com/FastLED/FastLED/releases), and Skelmir's ReelTwo library from [here](https://github.com/reeltwo/Reeltwo). From the Arduino IDE, you'll need to add the official ESP32 boards json in Preferences [(link)](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html) (don't choose the latest version as it may have problems with the FastLED library, version 1.0.6 of the EPS32 Boards is known to be good), then under Tools->Board you'll want to choose ESP32/Lolin D32 Pro, and change PSRAM to enabled.
## Serial Issues & Rework
WReactor32 boards labeled "2022-03-15" include an unfortunate design error, which may allow incoming serial signals from 5V devices (such as a Marcduino) to harm the 3.3V logic-level pins of the ESP32. In many cases the ESP32 appears to tolerate this 5V signal, but I have seen some instances where a 5V signal going into Serial1 RX will cause the ESP32 to freeze upon boot-up for 20 seconds, then not recognize incoming RX signals, possibly causing damage to that GPIO pin of the IC itself.

One fix for this is to use a logic-level adapter/shifter that will drop the incoming 5V logic signal down to a safe 3.3V level, before it hits the RX pin of either Serial1 or Serial2.

Another fix is to correct the voltage dividers on the WReactor32 board itself with a little SMD rework. This is not for the faint of heart, but if you are familiar and comfortable with SMD rework it might not be so bad. The offending circuitry is under the Lolin D32 Pro board, so remove it from the WReactor32 and you should see two groups of 3 resistors; R7-9 (Serial1/GPIO34) and R10-12 (Serial2/GPIO13). To rework this circuit for Serial1 you would...
* With the Lolin D32 Pro removed, apply 5V to Serial1 RX and measure voltage at 34. It should read 5V ([photo](https://github.com/joymonkey/logicengine/blob/master/wreactor32_rework/rework1.jpg))
* Remove R7 and R8 (these are 100K 0402) ([photo](https://github.com/joymonkey/logicengine/blob/master/wreactor32_rework/rework2.jpg))
* Cut the trace going from R7 to R9 ([photo](https://github.com/joymonkey/logicengine/blob/master/wreactor32_rework/rework3.jpg))
* Place a 51K resistor (0805 size is ideal, an 0603 can also work), bridging R7 and R9
* Place a small jumper wire going from R9 to the R8 pad closest to the "34" label ([photo](https://github.com/joymonkey/logicengine/blob/master/wreactor32_rework/rework4.jpg))
* To test your work, apply 5V to Serial1 RX and measure voltage at 34. It should now read around 3.3V ([photo](https://github.com/joymonkey/logicengine/blob/master/wreactor32_rework/rework5.jpg))