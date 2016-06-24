

# Intro #
The micro controller is the so-called "brain" of any project.  It will deal with the interactions of users and produce a response depending on the input of the user.  For this project, the MCU must accept the RFID keys and determine if they match the correct combination.  If it doesn't, then it must keep track of a countdown and set the correct pins on the output to control the physical countdown.  It also must control other indicators such as audio.  In certain circumstances, such as getting the correct combination, or not, it must send the right signal to unlock the Box or send "deadly" IR signals, respectively.

# The Chosen One #
The Micro Controller that we decided on using was the PIC18F6722 by Microchip.  It's based on the 6720 version with extra features for power sensitive applications.
## PIC18F6722 Info ##
![http://devmage-team6pack.googlecode.com/files/6722_Device_Overview.png](http://devmage-team6pack.googlecode.com/files/6722_Device_Overview.png)

![http://devmage-team6pack.googlecode.com/files/6722_Other_Features.png](http://devmage-team6pack.googlecode.com/files/6722_Other_Features.png)

![http://devmage-team6pack.googlecode.com/files/6722_Details.png](http://devmage-team6pack.googlecode.com/files/6722_Details.png)

![http://devmage-team6pack.googlecode.com/files/6722_Device_Feats.png](http://devmage-team6pack.googlecode.com/files/6722_Device_Feats.png)
### Datasheet ###
[Link to Datasheet (.pdf)](http://devmage-team6pack.googlecode.com/files/PIC18F6722.pdf)

## PIC17F6720 Info ##
![http://devmage-team6pack.googlecode.com/files/6720_Device_Overview.png](http://devmage-team6pack.googlecode.com/files/6720_Device_Overview.png)

![http://devmage-team6pack.googlecode.com/files/6720_Details.png](http://devmage-team6pack.googlecode.com/files/6720_Details.png)

### Datasheet ###
[Link to Datasheet (.pdf)](http://devmage-team6pack.googlecode.com/files/PIC18F6720.pdf)
# Flow Chart #
![http://devmage-team6pack.googlecode.com/files/Microprocessor%20Program%20Flow%20Chart.png](http://devmage-team6pack.googlecode.com/files/Microprocessor%20Program%20Flow%20Chart.png)
# Code #
See the ["Source"](http://code.google.com/p/devmage-team6pack/source/browse/Treasure%20Box.X) tab where all the code is stored and you can even see revisions through time.

# Alternatives Considered #