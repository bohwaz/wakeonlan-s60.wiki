PyS60  
Updated Feb 4, 2010 by rafa...@gmail.com

Python for S60 is Nokia's port of the Python language to the S60 smartphone platform. In addition to the standard features of the Python language, PyS60 provides access to many of the phone's uniquely smartphone-y functions, such as camera, contacts, calendar, audio recording and playing, TCP/IP and Bluetooth communications and simple telephony.

It's open source, under Apache 2 and Python licenses. You can download the source for the latest release from garage.maemo.org or use community managed Python for Series 60 community edition which comes with some extra goodies for low level hackers.

...and what it is really about is making it not only possible but also easy and fun to hack these wonderful gadgets.
Comment by kevlo...@gmail.com, Jul 3, 2009

I am not sure if that is actually the case because I only have tested it on one phone (mine), but on my N95, your program seemed to require the latest version of PyS60 (1.4.5). I had 1.4.2 installed and it didn't work with that version.

I have not tested it with PyS60 1.9.6 though.
Comment by car...@gmail.com, Nov 26, 2009

I'd really love to be able to specify a port so that it is possible to send teh magic packet to a WAN interface and let the router broadcast it on the LAN. That way I've could have used this to power on my server via the Internet.
Comment by reddy....@gmail.com, Jun 11, 2010

im not able to access with pys60 1.4.5.any procedure.
Comment by patrikba...@gmail.com, Feb 9, 2012

for python 2.0 is necessary one little change,replace:

import socket

with:

import btsocket as socket

Thank for script
