Many arcade systems have a communication feature programmed to talk to another pcb for multiplayer. This will list the possible systems that have a network feature with a few exceptions:
* Any system using ethernet of some sort (e.g. seattle.cpp and vegas.cpp) will not be on this list unless they communicate in some obscure way.
* iteagle.cpp gets an honorable mention of using the unconventional dial-up internet to connect to a server for leaderboards. Even then it's not worth going through all the effort for a ridiculously casual game with leaderboards.

## Atari Games
|romset(s)|driver|supported|Comm Devices/Ports|Communication Type|Notes|Method of Linkup|
|---------|------|---|----------|-----------|------------------------------|------------|
|racedriv|harddriv.cpp|yes|MC68681|serial|For the most part untested|bitbanger|
|steeltal|harddriv.cpp|no|ADSP-2105 (serial port 0)|serial|Not hooked up entirely|bitbanger|
|roadriot<br>roadriota|atarig42.cpp|no|ADSP-2105 (serial port 0)|serial|Not hooked up entirely<br>Comm board program dumped but not in MAME source|bitbanger|
|roadriotb|atarig42.cpp|no|dual port ram (bridged)|N/A|Similar dual board comms setup as f1en and airrescue from segas32.cpp|N/A|
|motofren|atarigx2.cpp|no|ADSP-2105 (serial port 0)|serial|Not hooked up entirely|bitbanger|
|spclords<br>rrreveng|atarigx2.cpp|no|COM20020|ARCNet(multicast)|Not hooked up entirely|bitbanger?|
|tmek|atarigt.cpp|no|COM20020|ARCNet(multicast)|Not hooked up entirely|bitbanger?|
|metalmx|metalmx.cpp|no|ADSP-2105 (serial port 0)|serial|Non-working driver|bitbanger|

## Gaelco
|romset(s)|driver|supported|Comm Devices/Ports|Communication Type|Notes|Method of Linkup|
|---------|------|---|----------|-----------|------------------------------|------------|
|speedup<br>surfplnt<br>radikalb|gaelco3d.cpp|no|custom serial controller|serial(multicast)|Likely needs refactoring|bitbanger?|
|rollext|rollext.cpp|no|custom serial controller|serial(multicast)|Likely similar to gaelco3d.cpp|bitbanger?|
|atvtrack<br>smshdrive|atvtrack.cpp|no|custom serial controller|serial(multicast)|Likely similar to gaelco3d.cpp|bitbanger?|

## Jaleco
|romset(s)|driver|supported|Comm Devices/Ports|Communication Type|Notes|Method of Linkup|
|---------|------|---|----------|-----------|------------------------------|------------|
|bigrun<br>cischeat<br>f1gpstar<br>f1gpstr2|cischeat.cpp|no|custom|I2C?|According to f1gpstar's manual, network signals consist of only DATA and CLK signals<br>I2C-ish|bitbanger?|
|f1superb|ms32.cpp|no|custom|I2C?|Similar system to cischeat.cpp|bitbanger?|

## Konami

## Namco

## Sega

## Taito

## Other/Misc