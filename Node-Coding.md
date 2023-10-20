# Coding

The HomeCAN firmware has a configuration string called `CONFIGURATION STRING`. this string represents the entire node configuration.

It can be changed using the CAN BUS.


## The ConfigMode

To access and change the coding you need to enter configuration mode using the hardware button on the node.

`In this mode the Node no longer responds to channel command messages.`

The Node responds to global search messages with id: 0 and to messages relating to the display and modification of the configuration string.


## Edit the CONFIGURATION STRING

To read and edit the configuration string I recommend using the UtilityHomeCAN software present in my GitHub.
