# Switch / Light Commands

These commands are used to control switch nodes or binary light nodes.

## Frames format
Each message is formatted as follows:

Example: ` 03F   0     1     1`

***

The message ID represents the ID of the target node. in this case `3F`


***

The first byte represents the type of command:

0 = SET Status

1= Get Status

In this example: `0 Set state`
***


The second byte indicates the target channel

In this example: `channel 1`


***

The third byte indicates the channel status

In this example: `1 set ON`


## Set a state

To set a status it is very simple:

Example: ` 03F   0     1     1`

This example set the channel 1 in the node 03F to ON.

Every time the node changes the status of its channel it sends a status frame as a response.

## Get A State

Every time the node changes the state of its channel it sends the following frame:

Example: ` 03F   1     1     1     0`

This message is a state message (b1 = 1) and indicates that channel 1 has status 1: ON.

## Request a State
It is possible to ask for an update on the status of a channel. To do this, simply send the frame like the following example.

Example: ` 03F   1     1`

This request an updated status of channel 1.