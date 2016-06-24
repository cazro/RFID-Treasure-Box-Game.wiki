

# Intro #
IR (Infra Red) is the vehicle that MAGE uses to cause damage between between players and objects in the game. For the Treasure Box, we were only required to emit damaging IR packets and not take damage.  Therefore The Box only contains a single IR emitter at the front of the box so that it will just damage the person standing in front of the box trying to unlock it.  At the beginning we were thinking of including emitters all around the box to damage everyone around it but decided it was enough to just hurt the one person.  It was not in the requirements to make our project a bomb so we didn't.

# The Chosen One #
The IR emitter that will be used is the QSE113 from Fairchild Semiconductor.  This is what was used in our first project and will be sufficient for the use in The Box.

http://devmage-team6pack.googlecode.com/files/IREmitter.PNG

# Datasheet #
[QSE113 PDF Datasheet (.pdf)](http://devmage-team6pack.googlecode.com/files/QSE113.pdf)
# Code #
[IR.h](http://code.google.com/p/devmage-team6pack/source/browse/Treasure+Box.X/IR.h)
# Prototype Schematic #
[IR Schematic (.ms11)](http://devmage-team6pack.googlecode.com/files/IR%20Emitter.ms11)
# Alternatives Considered #