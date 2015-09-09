

# Intro #
The visual part of the project is used for flare and also to inform the player of what is going on.

There are two main parts to the visuals, the 7 Segment Displays and the LED lights.

The 7 Segments are used to display the countdown, the time the player has left to enter the correct combination, and the number of keys that they got correct the last time they entered all the keys.

The LEDs will display whether the Box is still locked (red) or when it becomes unlocked (green).  There will be red light strips on the sides of the box that will flash when the box is firing IR at people.

# 7 Segment Decoder #
In order to drive the visuals for the project, we use regular common anode 7 segment displays and an ICM7211 decoder for these.

The Maxim ICM7211 four digit, seven segment display drivers include input data latches, BCD to segment decoders, and all level translation and timing circuits needed to drive non-mulitplexed displays.

Both the ICM7211 and ICM7212 are available in two data input configurations: a mulitplexed BCD interface version and a microprocessor interface version. The multiplexed BCD interface version has four BCD data inputs and four separate digit strobes. The microprocessor interface versions, designated by an "M" suffix, have four chip selects or WRITE inputs.

The ICM7211 and ICM7212 decode the BCD data via an onboard character font ROM. There are two different character fonts available, hexadecimal and Code B.

Improved 2nd Source! (See 3rd page, in the full data sheet, for "Maxim Advantage™").
Directly Drives Four Digit, 7 Segment Displays
ICM7211 - Non-multiplexed Liquid Crystal Display (LCD)
ICM7212 - Non-mulitplexed Common Anode LED
Mulitplexed BCD Interface and µP Interface Versions
No external components needed
Low Power CMOS - 25µW typ. (display blanked)

![http://devmage-team6pack.googlecode.com/files/7211_Diagram.gif](http://devmage-team6pack.googlecode.com/files/7211_Diagram.gif)

## Datasheet ##
[Link to the Datasheet (.pdf)](http://devmage-team6pack.googlecode.com/files/ICM7211-ICM7212.pdf)

# LED Light Strips #
![http://devmage-team6pack.googlecode.com/files/led-flexible-light-strip-snfls-g30_closeOFF.jpg](http://devmage-team6pack.googlecode.com/files/led-flexible-light-strip-snfls-g30_closeOFF.jpg)

<img src='http://devmage-team6pack.googlecode.com/files/Side-Emitting-LED-Flexible-Light-Strip-YAR-SNFLS-x30.jpg' width='70%'>

<img src='http://devmage-team6pack.googlecode.com/files/snfls-x30_mm.jpg' width='70%'>

<h1>Code</h1>
<a href='http://code.google.com/p/devmage-team6pack/source/browse/Treasure+Box.X/visuals.h'>visuals.h</a>
<h1>Prototype</h1>
<a href='http://devmage-team6pack.googlecode.com/files/Datasheet%20real.docx'>Prototype Datasheet (.docx)</a>