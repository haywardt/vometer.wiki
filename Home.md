# VOMeter

After purchase a lot of different Volt-Ohm meters, multimeters I got really frustrated that none where quite right for me. There are a number of good ones but none that did the things I wanted. 
## Requirements and Nice-to-Haves:
* Remote display (probably a web server)
* multiple input channels
* multiple front ends (maybe jumper selected)
* prototyping area for new front ends and back ends.
* local display

It is a prototyping board with special locations for the power supply, programming connections or FTDI, passive and active front ends, maybe some special packages. They are all connected by two 8 wide that can be used various ways. Configuration may be done by dipswitches, cutting traces(ala stripboard) or soldering 0ohm jumpers. A matrix on the bottom of the board can connect any number of spots on the other side to VCC and Gnd. The TX and RX lines are carried to the prototyping areas.

The prototyping area is made of layouts generalized for different purposes. The input signal block is configured to be a voltage divider or amplifier just by populating different components onto the board and cutting jumpers. It is made to have flexibility but finite configurations of a battery charger, buck converter and boost converter, management. 