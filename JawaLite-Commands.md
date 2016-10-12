#JawaLite Syntax
JawaLite is a command protocol developed by Scott Gray for the JEDI Display system.

JawaLite command syntax uses plain text format, followed by a carriage return.  
Format is address - command letter - value:  
    **xxYzzz<cr>**  
where xx= address (one or two chars), Y=command letter, zzz=optional argument, <cr>= carriage return character ('\r'=0x13)

The address field is interpreted as follows:  
0 - global address, addresses all the displays that support the command  
1 - TFLD (Top Front Logic Dislay)  
2 - BFLD (Bottom Front Logic Display)  
3 - RLD  (Rear Logic Display)  
4 - Front PSI  
5 - Rear PSI  
6 - Front Holo (JEDI only, not implemented in Teeces)  
7 - Rear Holo  (JEDI only, not implemented in Teeces)  
8 - Top Holo   (JEDI only, not implemented in Teeces)  

For example, to tell all the logics to perform the "short circuit" animation sequence, we would send the command 0T4

#The Revised JawaLite Alphabet
This list was compiled based on Scott Gray's [JawaLite 2.0 Programmers Reference
Manual](http://www.jedicontrol.com/JawaLite2_0_X12.pdf?attredirects=0) documentation. Updated with commands used in [Curious Marc's version of Teeces code](http://www.curiousmarc.com/teeces-logics-dome-lights), and extra codes used by the Logic Engine.  
I've market commands that are not relevant to the Logic Engine as [N/A]. All other commands are planned to be supported by the Logic Engine, but may not yet be implemented.

- A = [N/A] Go to main mode of operation (usually sent after initially configuring units) 
- B = [N/A] Change Baud rate
- C = Change the message scroll speed 
- D = Go to Default mode and speeds
- E = [N/A] Minimum channel Evaluation rate
- F = Adjusts Fade time/speed of specific logics (time a pixel will stay paused at a tween color)  
    0-3Fx where x=0 to 16
- G = Adjusts Delay time/speed of specific logics (max time a pixel will stay paused at a key color)  
    0-3Fx where x=0 to 255
- H = Shifts the color Hue of specific logics  
    0-3Hx where x=0 to 255
- I = [N/A] Send R/C channel Information
- J = Adjust global Brightness of logics  
        0Jx where x=0 to 255
- K
- L = [N/A] Load a character into loadable fonts
- M = set message for the text. 0= all logics, 1=TFLD, 2=BFLD, 3=RLD  
    0-3Mmessage - where "message" is an ASCII string to be displayed. Only uppercase implemented.
- N = [N/A] Auto-Negotiate the address of the units on chain
- O = [N/A] On/Off state 
- P = Define a custom Parameter  
    0-3P60  - switch display to latin (e.g.english) characters  
    0-3P61  - switch display to aurabesh characters  
    0-3P70  - "Reset" revert to default logic speeds & colors  
    0-3P71  - "Load" revert to logic speeds & colors stored in EEPROM  
    0-3P72  - "Save" save current logic speeds & colors to EEPROM  
    0-3P73  - "Palette" cycle logic display through predefined color palettes
- Q
- R = Adjusts random style  
    0-3Rx where x=0 to 6.
- S = *** [ changed by CuriousMarc, Command S was originally "Change random display Speed". 1 – 9 to change the display speed of Dave Everett’s FLDs ]  
    PSI State  
    0,4-5S0  - PSI all on (same as 4-5T0)  
    0,4-5S1  - PSI normal mode (same as 4-5T1)  
    0,4-5S2  - PSI first color  
    0,4-5S3  - PSI second color  
    0,4-5S4  - PSI off
- T = Change main mode Type  
    0-5T0   - test (switches all logics to on)  
    0-5T1    - display to normal random  
    0T2  - flash, same as alarm  
    0T3  - alarm for 4 seconds (flashes displays on and off)  
    0T4  - short circuit (10 seconds sequence)  
    0T5  - scream, same as alarm  
    0T6  - leia, 34 seconds (moving horizontal bar)  
    0T10   - Star Wars. Displays "Star Wars" on RLD, "STAR" on TFLD, "WARS" on BFLD  
    0T11   - March (alternating halfs of logics, 47 seconds)  
    0-3T92   - spectrum, bargraph displays. Runs forever, reset by calling to 0T1  
    0-3T100  - Text displays. Displays text set by the M command below  
    6T1, 7T1, 8T1 -> holos on  - not implemented, HP lights controlled by MarcDuino HP.  
    0D, 6D, 7D, 8D -> holos off  - not implemented, HP lights controlled by MarcDuino HP.  
    Extra command T to turn displays off  
    0-5T20
- U
- V = [N/A] Play a VMusic 2 sound/song or stop a sound/song
- W = [N/A] Wait <value> number of seconds, then revert to default mode 
- X = [N/A] Examine new channel values for multiple channels 
- Y
- Z = [N/A] Go to message scroll mode 
- : = [N/A] Information text 