Many arcade systems have a communication feature programmed to talk to another pcb for multiplayer. This will list the possible systems that have a network feature with a few exceptions:
* Any system using ethernet of some sort (e.g. seattle.cpp and vegas.cpp) will not be on this list unless they communicate in some obscure way.
* iteagle.cpp gets an honorable mention of using the unconventional dial-up internet to connect to a server for leaderboards. Even then it's not worth going through all the effort for a ridiculously casual game with leaderboards.

## Atari Games
|romset(s)|driver|supported|Comm Devices/Ports|Communication Type|Notes|Plan of attack|
|---------|------|---|----------|-------------------|--------------|------------------|
|racedriv|harddriv.cpp|yes|ADSP-2105 (serial port 0)|serial (rs232)|Not hooked up entirely<br>Comm board program dumped but not in MAME source|bitbanger|
|roadriot<br>roadriota|atarig42.cpp|no|ADSP-2105 (serial port 0)|serial|Not hooked up entirely<br>Comm board program dumped but not in MAME source|bitbanger|
|roadriot<br>roadriota|atarig42.cpp|no|ADSP-2105 (serial port 0)|serial|Not hooked up entirely<br>Comm board program dumped but not in MAME source|bitbanger|