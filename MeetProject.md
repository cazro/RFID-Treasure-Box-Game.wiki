

# Introduction #

The Treasure Box is a device that holds a reward and will only open when the user has placed 4 RFID “keys” in the correct locations. If the correct combination is not entered before the timer expires the Treasure Box will emit a damaging IR attack.

# Requirements #

  1. Must Communicate with the MAGE System
    * The treasure box must use Xbee protocol to communicate with the server to establish the correct combination
  1. Activation mechanism
    * The device will have 4 positions to place RFID keys
    * The device must have a mechanism to allow the player to commit the current combination of keys. If this mechanism is activated with the wrong combination, a countdown starts to allow the player to try different combinations.
    * The device must emit damaging IR packets when the timer runs out and the user has not placed the keys in the correct locations.
  1. User indicators
    * The device must show visual indications of the number of “keys” in the correct location.
    * The device must show visual indications while it is transmitting the IR packets.
    * The device must show a countdown timer
    * The device will have audio indication of incorrect combination, correct combination, timer expired, and an IR attack.
  1. Activation
    * The device will start the countdown timer when the user enters the first combination
    * The device will request a combination from the server on startup, after IR Attack, and after successful combination.
  1. Power
    * The device must be internally powered via batteries
    * The device must last for at least a 2-hour gaming session
  1. Modifiability
    * The microcontroller programming port must be easily accessible
    * Batteries must be easily accessible

# Block Diagram #

![http://devmage-team6pack.googlecode.com/files/Block%20Diagram%20v2.4.jpg](http://devmage-team6pack.googlecode.com/files/Block%20Diagram%20v2.4.jpg)

### Older Versions ###
[Version 2.3](http://devmage-team6pack.googlecode.com/files/Block%20Diagram%20v2.3.png)

[Version 2.2](http://devmage-team6pack.googlecode.com/files/Block%20Diagram%20v2.2.png)

[Version 2.1](http://devmage-team6pack.googlecode.com/files/Block%20Diagram%20v2.1.png)

[Version 2.0](http://devmage-team6pack.googlecode.com/files/Block%20Diagram%20v2.0.png)

[Version 1.3](http://devmage-team6pack.googlecode.com/files/Block%20Diagram%20v1.3.png)

[Version 1.2](http://devmage-team6pack.googlecode.com/files/Block%20Diagram%20v1.2.png)

[Version 1.1](http://devmage-team6pack.googlecode.com/files/Block%20Diagram%20v1.1.png)

[Version 1.0](http://devmage-team6pack.googlecode.com/files/Block%20Diagram%20v1.0.png)