Info from reverse engineering done by John Bennett:

The current implementation so far works with RR Fullscale, Driver's Eyes, Ridge-Racer 2 and Rave Racer (latter two with 2 players and rather buggy). System 22 games are implemented using MAME's LAN comms, so multiple instances of MAME are required. For Ridge Racer Full Scale it's possible to use a MAME instance as a different CPU Core. Transmission rate is likely dynamic, noticeable with 3+ players, and is likely determined by the number of systems connected (the more systems connected, the more buffer RAM the device has to send to make up for the other systems connected). The current implementation has a tendency to drop frames if +3 MAME instances are connected. Some games tolerate this while others do not.

Known specs of this device
* Device behaves like a UART controller IC.
* Baud rate is 1Mbit
* 8k x 9-bit external buffer SRAM (CPU reads/writes accesses RAM through C139)
* 8 x 16-bit control registers
* Games are wired in a 'ring' much like SEGA games; peer to peer in a circle. The exception being 3-screen games like Driver's Eyes and Ridge Racer Full Scale, where the center is a master and only transmits to the other two systems.
* Transmission packet lengths vary from game to game, but are tens/hundreds of bytes, not the entire 8k buffer. They likely increase the more systems connected too.
* Games handle the 'ID' of the PCBs (either set via jumpers or NVRAM). Time Crisis II's 'ID' is determined via JVS I/O and is the only game that does so.
* In addition to the registers, the C139 seems to look at the data in the messages to decide what to do. 
* The 9th bit might be for parity in the real IC, but seems to be used as a sort of 'start' bit to start a transmission in some games (rather than via registers)
* An errata of this IC, C422, was used in later Namco boards (mainly System 12 and 23 but also present on later System Super 22 board revs). The current differences remain unknown (likely higher baud rate and packet lengths). Buffer SRAM remains the same size. Linkup between an earlier and later rev System Super 22 board work without any problems (tested with a Cyber Cycles twin cab).
* System FL may (unsurprisingly) use another lesser known errata of this IC. It's only known change may be CPU I/F changes to interface better with an i960 CPU.

Game specific notes
* The Final Lap (including R) and Suzuka games do not like it if the network loop is open and break (verified on hardware). In Final Lap R, it will get stuck on a "waiting for other racers to finish" screen.
* Any disconnected players in a linked game will disappear from the other player's view. Interestingly if one disconnects a link cable and reconnects it, the other player will reappear (tested on two linked Motocross Go cabs).

TODO (from forked C139 changes):
* Implement data transfer as actual serial instead of moving packet data all at once.
* This code is full of game-specific switches. These need to be consolidated into different modes for the chip, once more games downloaded and comms fully understood.
* The 'Ring' is not fully understood, which may explain so much not working. Does the C139 send-on the data automatically, or do the games do it? Does the C139 know where to put the data in the RAM for different board IDs?
* System 2 games (Final Lap, Suzuka...) don't presently work as they use this IC in a manner not fully understood yet (investigations have shown comms can be emulated, but only one board ever appears in the link).
* The rest of the System 21 games (Winning Run, Cyber Sled) remain untested.
* In addition, System FL games (Final Lap R, Speed Racer) remain untested.
* Frame sync'ing isn't working. Not so easy in a no 'master' setup. Fullscale actually has a sync line as well as the C139, so that could benefit from sync as there's a 1+ frame lag with side views
* Drivers Eyes support has been removed for now. It will return in the next update, hopefully playable on a 2023 PC.
* C422 support (if differences are subtle enough); add to namcos12 and namcos23. The latter likely won't be supported anytime soon in its current state.