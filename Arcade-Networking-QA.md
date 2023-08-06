Many arcade systems have a communication feature programmed to talk to another pcb for multiplayer. This will list the possible systems that have a network feature with a few exceptions:
* Any system using ethernet of some sort (e.g. seattle.cpp and vegas.cpp) will not be on this list unless they communicate in some obscure way.
* iteagle.cpp gets an honorable mention of using the unconventional dial-up internet to connect to a server for leaderboards. Even then it's not worth going through all the effort for a ridiculously casual game with leaderboards.

## Atari Games
|romset(s)|driver(s)|supported|Max Systems|Comm Devices/Ports|Communication Type|Notes|
|---------|-------|---|---|----------|-----------|------------------------------------|
|racedriv|harddriv.cpp|yes|2|MC68681|serial|Doesn't link up in current builds|
|steeltal|harddriv.cpp|no|2|ADSP-2105 (serial port 0)|serial|Not hooked up entirely|
|roadriot<br>roadriota|atarig42.cpp|no|2|ADSP-2105 (serial port 0)|serial|Not hooked up entirely<br>Comm board program dumped but not in MAME source|
|roadriotb|atarig42.cpp|no|2|dual port ram (bridged)|N/A|Similar dual board comms setup as f1en and airrescue from segas32.cpp|
|motofren|atarigx2.cpp|no|2|ADSP-2105 (serial port 0)|serial|Not hooked up entirely; |
|spclords<br>rrreveng|atarigx2.cpp|no|2|COM20020|ARCNet(multicast)|Not hooked up entirely|
|tmek|atarigt.cpp|no|6|COM20020|ARCNet(multicast)|Not hooked up entirely|
|metalmx|metalmx.cpp|no|2|ADSP-2105 (serial port 0)|serial|Non-working driver|

## Gaelco
|romset(s)|driver(s)|supported|Max Systems|Comm Devices/Ports|Communication Type|Notes|
|---------|-------|---|---|----------|-----------|------------------------------------|
|speedup<br>surfplnt<br>radikalb|gaelco3d.cpp|no|custom serial controller|serial(multicast)|Likely needs refactoring|
|rollext|rollext.cpp|no|custom serial controller|serial(multicast)|Likely similar to gaelco3d.cpp|
|atvtrack<br>smshdrive|atvtrack.cpp|no|custom serial controller|serial(multicast)|Likely similar to gaelco3d.cpp|

## Jaleco
|romset(s)|driver(s)|supported|Comm Devices/Ports|Communication Type|Notes|
|---------|-------|---|----------|-----------|----------------------------|
|bigrun<br>cischeat<br>f1gpstar<br>f1gpstr2|cischeat.cpp|no|custom|I2C?|According to f1gpstar's manual, network signals consist of only DATA and CLK signals; I2C-ish|
|f1superb|ms32.cpp|no|custom|I2C?|Similar system to cischeat.cpp|

## Konami
|romset(s)|driver(s)|supported|Comm Devices/Ports|Communication Type|Notes|
|---------|-------|---|----------|-----------|----------------------------|
|racinfrc<br>midnrun<br>windheat<br>jetwave<br>gticlub|konamigx.cpp<br>zr107.cpp<br>gticlub.cpp|no|k056230|ARCNet(multicast)|Current implementation lacking some features and some aren't understood|
|plygonet<br>polynetw|plygonet.cpp|no|k056230|ARCNet(multicast)|Has 2k network buffer ram instead of 8k like all others|
|thunderh|gticlub.cpp|no|k056230|ARCNet(multicast)|Uses this for gun controls instead of cabinet linking|
|racingj<br>racingj2<br>thrilld|nwk-tr.cpp<br>hornet.cpp|no|GN676 LAN(custom logic)|ARCNet(multicast)|Network traffic stubbed|
|racjamdx|cobra.cpp|no|GY676 LAN(custom logic)|ARCNet(multicast)|May (unsurprisingly) be same as GN676 LAN board|
|sscope2|hornet.cpp|no|GQ931 LAN(custom logic)|ARCNet(multicast)|May (unsurprisingly) be similar to previous Konami networking|
|ddrsbm<br>ddrs2k|ksys573.cpp|no|k573dio|ARCNet(multicast)|Network traffic stubbed|
|code1d<br>gticlub2<br>thrild2<br>xtrial|viper.cpp|no|FPGA|ARCNet(multicast)|May (unsurprisingly) be similar to previous Konami networking|
|wcombat|viper.cpp|no|FPGA|ARCNet(multicast)|Dual board setup connected using this; Two player versions are exempt|

## Namco

## Sega

## Taito
|romset(s)|driver(s)|supported|Comm Devices/Ports|Communication Type|Notes|
|---------|-------|---|----------|-----------|----------------------------|
|cadash|asuka.cpp|no|HD64180RP(z180 based)|serial|Partially hooked; Unsure of how to handle the linking part yet|
|wgp<br>dblaxle<br>racingb|wgp.cpp<br>taito_z.cpp|no|uPD72103/5|serial(HDLC/loop)|Not hooked up entirely|
|gunbustr|gunbustr.cpp|no|dual port ram|N/A|Likely should be emulated as a dual board system|
|cbombers<br>groundfx<br>dangcurv<br>sidebs<br>sidebs2|undrfire.cpp<br>groundfx.cpp<br>taitojc.cpp|no|COM20020|ARCNet(multicast)|Not hooked up entirely|
|gobyrc|taitogn.cpp|no|H8/3062<br>COM20020|ARCNet(multicast)|Not hooked up entirely; H8 firmware not dumped|
|batlgear<br>batlgr2|taitotz.cpp|no|MD8402<br>MD8412|IEEE1394/Firewire|Not hooked up entirely; Non-working driver|

## Other/Misc
|romset(s)|driver(s)|supported|Comm Devices/Ports|Communication Type|Notes|
|---------|-------|---|----------|-----------|----------------------------|
|tail2nos<br>f1gp<br>f1gp2<br>gstriker|tail2nos.cpp<br>f1gp.cpp<br>gstriker.cpp|no|ACIA6850|serial|Hooked up but set as loopback for now; Untested<br>tail2nos and f1gp network these in a loop up to 6 players|
|wheelfir|wheelfir.cpp|no|unknown|unknown|Really unsure how this actually works|
|skimaxx|skimaxx.cpp|no|unknown|unknown|Also unsure how this actually works|
|gobyrc|taitogn.cpp|no|H8/3062<br>COM20020|ARCNet(multicast)|Not hooked up entirely; H8 firmware not dumped|
|batlgear<br>batlgr2|taitotz.cpp|no|MD8402<br>MD8412|IEEE1394/Firewire|Not hooked up entirely|