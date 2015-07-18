The LEDs used in the logics are WS2812B's. These are super-bright RGB LEDs with built-in serial controller chips. Each one consumes quite a bit more power than an average 3mm single color LED.

A typical 12V SLA battery will run at 13.8V when fully charged. Using a bench top power supply set at 13.8 V I tested an RLD board to get an idea of how much current the logics consume. Note that I don't ever recommend setting LED brightness to over 75%; even 50% is plenty bright. Going over 75% is pretty blinding, washes out colors and eats batteries like crazy. That said, here are my results...

###96 LEDs, standard RLD patterns, 100% brightness : 0.42A
As the display sequences are random, power usage varies while running between 0.34A and 0.42A. At this level a 1Ah battery would last for about 2 hours and 22 minutes.

###96 LEDs, standard RLD patterns, 75% brightness : 0.31A
As the display sequences are random, power usage varies while running between 0.25A and 0.31A. At this level a 1Ah batter would last for about 3 hours and 12 minutes.

###96 LEDs, standard RLD patterns, 50% brightness : 0.22A
As the display sequences are random, power usage varies while running between 0.18 and 0.22A. At this level a 1Ah battery would last for about 4 hours and 30 minutes.

###80 LEDs displaying standard FLD patterns, 50% brightness : 0.21A
As the display sequences are random, power usage varies while running between 0.15 and 0.21A. At this level a 1Ah battery would last for about 4 hours and 45 minutes.

###48 LEDs set at 100% white : 1.05A
This is a ridiculous scenario and nobody should ever need to set a bunch of LEDs to 100% white at 100% brightness. With this much current being consumed the PCB heats up very quickly. A full RLD set to 100% white like this would run very close to the limit of the logics power supply.

