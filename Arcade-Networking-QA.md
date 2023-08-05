Many arcade systems have a communication feature programmed to talk to another pcb for multiplayer. This will list the possible systems that have a network feature with a few exceptions:
* Any system using ethernet of some sort (e.g. seattle.cpp and vegas.cpp) will not be on this list unless they communicate in some obscure way.
* iteagle.cpp gets an honorable mention of using the unconventional dial-up internet to connect to a server for leaderboards. Even then it's not worth going through all the effort for a ridiculously casual game with leaderboards.

## Atari Games
|romset(s)|driver|supported|Comm Devices/Ports|Communication Type|Notes|(Possible)Method of Linkup|
|---------|------|---|----------|-------------------|-----------------|---------------------------|
|racedriv|harddriv.cpp|unknown|MC68681|serial (rs232)||bitbanger|
|steeltal|harddriv.cpp|no|ADSP-2105 (serial port 0)|serial(rs232)|Not hooked up entirely|bitbanger|
|roadriot<br>roadriota|atarig42.cpp|no|ADSP-2105 (serial port 0)|serial|Not hooked up entirely<br>Comm board program dumped but not in MAME source|bitbanger|
|roadriotb|atarig42.cpp|no|dual port ram (bridged)|N/A|Similar dual board comms setup as f1en and airrescue from segas32.cpp|N/A|