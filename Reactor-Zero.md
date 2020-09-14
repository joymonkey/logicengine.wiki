# Intro
Original Logic Engine kits used two separate "AVR Boards" to control the blinkies. This was later superceded by the "Teensy Reactor" which used the much more powerful Teensy 3.2 to run both front and rear logics. More recent kits have included the "Reactor Zero" board which is based on the Arduino Zero.

# Reactor Zero Variants
Over the years I've made a few tweaks to the board layout. Here's what has changed...
## V4/2018
This was the initial public release of the Reactor Zero board.
## V5/2019 (Red or Green PCB)
SPI pins were exposed. VBAT voltage divider resistors were moved to a more accessible spot.
##  V6/2020 (Blue PCB)
A second set of Serial headers was added, with voltage dividers on each RX pin to make them 5V/3.3V safe without an additional adapter. The Front & Rear headers were changed from 3-pin to 4-pin headers to allow for the new 4-pin 112 LED rear LED board. The I2C pins (SDA and SCL) now have some level shifting mosfets so 5V devices can be used without an adapter. The "Adjust Front/Rear" switch was removed.

# Firmware and Programming 

# Connecting LED Boards

# Manual Settings Adjustment

# Serial Communication

# I2C Communication