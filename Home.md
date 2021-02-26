Welcome to the aund wiki!

I've built and tested aund on a raspberry pi and on a Intel Mac. I've run beebem clients on Windows and Mac and it seems fine.

##Build
from the main directory type
sh ./bootstrap.sh
 
./configure

then type make

You can then run the server as a foreground or background process.

sudo ./aund &

The program needs to be run with root privileges to create sockets.

if you do not see the fileserver started at station {stationnumber} and are on linux, check that your library directory 
has a leading period (.)

lib ./Library in /etc/aund.conf
