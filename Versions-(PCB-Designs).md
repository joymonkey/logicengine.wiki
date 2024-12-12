Over the years I've tweaked the design of the LED and AVR boards slightly to help make assembly or manufacture simpler. Here's a rundown of all the variants!

## Vulcan Logic Prototype : Sometime 2013
This behemoth was seen at Droidcon 2. Using off-the-shelf RGB LED matrixes, and a ridiculous amount of fiber-optic cable. This is where we started to move away from the Teeces name, as these were significantly different beasts. Thankfully Michael Erwin encouraged me to design my own LED boards, making the whole assembly much less chonky.

## Original Run : [December 2013](https://astromech.net/forums/showthread.php?16929)
[<img src="https://lh3.googleusercontent.com/-S0jYTXzhH0A/Us6R87LWZrI/AAAAAAABxeY/By7yGOOm0O8/w1024/IMAG1814.jpg" width="320">](https://lh3.googleusercontent.com/-S0jYTXzhH0A/Us6R87LWZrI/AAAAAAABxeY/By7yGOOm0O8/w1024/IMAG1814.jpg)

The LED boards are noticeably different from all the other runs. In an effort to keep pricing down I made them modular, so the rear logic LED board is actually made up of two 48 LED boards soldered together. The fronts are the same 48 LED boards, though only 40 of those are actually used (the AVR board tells one row from each board to sit it out). These were all Oshpark purple boards, and the back of the boards sported the Royal Engineers of Naboo (REON) logo.

These used AVR Boards, similar to an Arduino UNO. Due to memory limits with the 328P chip, one AVR Board was used to run the front logics, and a separate AVR Board was used for the rear. Each sported a microSD card reader that was never used (I had wanted SD cards to hold fancy animation scripts, but lacked any coding skill to make it happen).

## The Sequel : [September 2014](https://astromech.net/forums/showthread.php?19774)
[<img src="http://lh3.googleusercontent.com/-w1mqFr98qBw/VKmsH9ZI5dI/AAAAAAACWDk/M0dESa1buAI/w1280/IMG_5517.JPG" width="320">](http://lh3.googleusercontent.com/-w1mqFr98qBw/VKmsH9ZI5dI/AAAAAAACWDk/M0dESa1buAI/w1280/IMG_5517.JPG)

This time around the modular LED board idea was scrapped. The rear logic LED board became a single PCB with 96 LEDs and Kenny's photo/McQuarrie artwork on the back. The front LED logic LED boards (V7.0) became a little smaller and have C3PO artwork on the back. Plastics and hardware also changed slightly this run - since the LED boards were more symmetrical some of the plastics no longer needed the cuts to indicate orientation.

## The Revengening! : [June 2015](https://astromech.net/forums/showthread.php?23045)
For this run the front LED boards (now V7.1) were made slightly smaller to try and help with difficulties that some builders were having with mounting the previous version. In many cases the front logics get mounted so close together that there's just not enough space to have them both on top of each other; so a tiny amount was trimmed from the bottom of the front LED board to help with this. The rear LED board and AVR board remained unchanged.

## We Got Death Star : Late 2016
This run was an all new design, featuring smaller LEDs (SK6812), simpler fiber-optic placement, a more powerful single driver board (the Teensy Reactor) and easier mounting.
The rear LED board features Death Star plan artwork blatantly stolen from the [Haynes Death Star Owners Manual](https://amzn.to/3PMrp9a) by Chris Reiff & Chris Trevas. Because LED spacing is tighter, the overall fiber-optic assemblies became much more compact.

<img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/Deathstar1.jpg?raw=true" width="260"> <img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/Deathstar2.jpg?raw=true" width="320"> <img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/Deathstar3.jpg?raw=true" width="320">

The front assembly also benefited from the smaller LEDs. The number of different screws and spacers was reduced, making the whole assembly process a lot easier.

<img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/2016front1.jpg?raw=true" width="320">
<img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/2016front2.jpg?raw=true" width="320">

The Teensy Reactor board was a huge step up from the old 328P AVR Boards. I also moved over to using more trustworthy Pololu voltage regulators.

<img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/TeensyReactorPrototype.jpg?raw=true" width="320">

## Enter The Zero : [August 2018](https://astromech.net/forums/showthread.php?30271&p=485287#post485287)
The Teensy Reactor board was replaced with a "Reactor Zero", based on the Arduino Zero design with an Atmel SAMD21. My own horrible firmware was eventually replaced with [Neil Hutchison's great work](https://github.com/nhutchison/LogicEngine).

The Reactor Zero went through a few minor design changes through its lifespan. Voltage-dividing resistors were added to the serial Rx pins, to make it 5V tolerant and simpler to receive serial commands  from a Marcduino. I also offered a little adapter board to add these resistors to older boards. In 2020 the LED board pin headers went from 3-pin to 4-pin to better support the new Imahara rear LED board.

<img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/Reactor-Zero-20181125.jpg?raw=true" width="320"> <img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/Reactor-Zero-20190915.jpg?raw=true" width="320"> <img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/Reactor-Zero-20200830.jpg?raw=true" width="320">

## The DMX Rabbit Hole :
Sometime around autumn 2017 I was requested to supply lighting systems for a more industrial application. Not many ended up going out in the real world, but this was an interesting few months. All boards were conformal coated for weather resistance, and I did a little test by submerging running boards into water for a few hours.

<img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/LogicEngineDMX.jpg?raw=true" width="300"> <img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/LogicEngineDMX_2.jpg?raw=true" width="300"> <img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/LogicEngineDMX_3.jpg?raw=true" width="300"> <img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/LogicEngineDMX_4.jpg?raw=true" width="300">

## Imahara Edition Rear Logic : [Late 2020](https://astromech.net/forums/showthread.php?30271&p=536269#post536269)
Not much changed for a long time. Then rear LED board was updated to squeeze in more LEDs, to be more screen accurate. Working with Philip Wise, we also worked out a way for the rear assembly to work with [his curved rear logic assembly](https://astromech.net/forums/showthread.php?40077) as an extra option. I also offered [an update kit](https://astromech.net/forums/showthread.php?40235) with just the rear assembly parts for anyone wanted to go curved. For prototyping, I converted a 3D printer into a pick-and-place machine to help with the monotonous job of placing all those LEDs (ironically it would have been much faster for me to place them manually than develop this monster, but it was a fun sidetrack).

<img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/ImaharaRLD1.jpg?raw=true" width="320"> <img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/ImaharaRLD2.jpg?raw=true" width="320"> <img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/ImaharaRLD3.jpg?raw=true" width="320">

During development of this rear board, Grant Imahara very sadly and unexpectedly passed away. As a tribute, a portrait of Grant was added to the back of the PCB and a portion of every sale has been donated to the Grant Imahara STEAM Foundation ever since. I haven't mentioned or shown the PCB artwork in any of the forum threads, intending it to be a nice surprise for builders.

## WReactor32 : [October 2021](https://astromech.net/forums/showthread.php?40649-RSeries-Logic-Engine-dome-lighting-kit-250-(Jan-2021)-Open&p=551816#post551816)

Chip shortages made the Reactor Zero impossible to make, but ESP32 modules seemed unaffected, so we pivoted to using an off-the-shelf ESP32 board (a Lolin D32 Pro). Firmware was [written by Skelmir](https://github.com/reeltwo/WLogicEngine32), and wifi fanciness was introduced.

<img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/WREACTOR32-PCB.png?raw=true" width="420">

The Wreactor32 was revised slightly in 2024, to be more manufacturing friendly. The board is essentially the same, but has some additional IO pins broken out, has a larger trimpot that is easier to turn by hand, no longer relies on the Lolin D32 Pro board, and has a USB-C connector that can supply moar powah.

<img src="https://github.com/joymonkey/logicengine/blob/master/docs/img/WReactor32_2024.jpg?raw=true" width="420">

## RGBW Front LED Boards : [December 2024](https://astromech.net/forums/showthread.php?40649-RSeries-Logic-Engine-dome-lighting-kit-250-(Jan-2021)-Open&p=590872#post590872)

The front LED boards were revised to use RGBW LEDs instead of RGB, allowing for a slightly more accurate emulation of the original trilogy color wheel. I actually designed these boards before DroidCon 2023, but only just got around to writing firmware to make them do their thing.
