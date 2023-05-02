### Konami PowerPC 403GA based system QA
***
Last updated 1/26/2023
* all sets using the Konami 3d custom k001005 need improved fifo emulation so a hack isn't required to bypass the fifo test
* all sets using the Konami 3d custom k001005 run at an incorrect refresh rate, cfr MT#8469. Comparing with a Midnight Run pcb recording and Mame side by side, the refresh rate has been approximated to 58.1ish Hz. Screen parameters are likely not correct either
* all sets using 3dfx voodoo as its 3d system are lacking important features across other CG board devices. Performance is also a concern (mainly with hangplt, racingj, racingj2, sscope and sscope2)
* all sets in gticlub, nwk-tr and hornet have the 'colorful graphics effect' before POST drastically different compared to pcb recordings
* thrilld and all hornet sets have sort of a 'colorful graphics effect' afterimage in the video board check during POST. It doesn't do that in pcb recordings
* k033906 needs to be updated to use the current PCI bus emulation
* k037122 and k001604 need CRTC emulation
* konppc consists of spaghetti code assuming the CG board bus I/F is same across all four systems. Needs further testing
* racingj and thrilld can use up to four pedal-like analog ports (gas, brake, handbrake and clutch) but only three pedals per player are supported in Mame's core, can bypass by setting one of those ports as player 2
* k056800 is lacking features that aren't fully understood (volume control for example)
* later sets using an m68000/k056800/RF5C400 sound system have a tendency to control/alter "m_sound_timer_usec" on the fly (controls the music tempo in all sets but racingj/racingj2 and the time music samples loop in racingj/racingj2). In racingj's case, some music tracks loop properly at 2400 usec while others loop properly at 2800usec. The samples that don't loop properly at these respective rates either prematurely end or have .25-50s of silence before playing the next sample
## Compatibility table
***
|romset|driver|playable|test status|emulation status|
|------|------|--------|-----------|----------------|
|midnrun|zr107|yes|_all three courses_|unemulated wheel feedback logic (parallel data port) but doesn't actively check<br><br>tilemap roms in maskrom check mark as bad (deep k056832 issue), cfr MT#7731<br><br>has cab linking (k056230)|
|windheat|zr107|yes|_all three courses_|same as midnrun|
|jetwave|zr107|yes|_all three courses_|unemulated seat feedback logic (parallel port), bypass with DIP2 off<br><br>missing additional sensor inputs tied to player 2 buttons<br><br>has cab linking (k056230)|
|gticlub|gticlub|partial|_all three courses_|unemulated wheel feedback logic and gives a "DEVICE ERRROR STEERING WHEEL" because of this (parallel port), bypass with DIP3 on<br><br>brakes are always active during gameplay (adc1038)<br><br>has cab linking (k056230)|
|thunderh|gticlub|partial|_played to completion_|unemulated gun controls (main and gun I/O bds communicate via k056230 and gun bd logic isn't emulated)<br><br>Gives a "GUN I/F ERROR" shortly in attract, bypass with DIP1 on (k056230)<br><br>can play the game with joystick inputs|
|slrasslt|gticlub|yes|_played through one loop_||
|hangplt|gticlub|yes|_all three courses_|unemulated step lock logic (parallel port), has the program roms patched to bypass this and POST marks these as bad<br><br>If the patches were disabled, POST hangs during the dsp board check spamming "[:voodoo0] internal_lfb_r: Buffer offset out of bounds" in console, cfr MT#8341<br><br>Shows eight DIP switches in test mode with the last four set on (likely located on both CG boards?)<br><br>minor graphical problems|
|racingj|nwktr|partial|_most courses_|POST does not complete, some parts of POST are displayed by the second k001604 and do not show<br><br>unemulated wheel feedback logic and gives a "DEVICE ERRROR STEERING WHEEL" because of this (parallel port), bypass with DIP2 on<br><br>misaligned tilemap/3d (k001604/voodoo)<br><br>picture in picture doesn't work (course/car select, rearview mirror)<br><br>has cab linking (gn676_lan)|
|racingj2|nwktr|partial|_most courses_|same as racingj but randomly hangs with sticky 3d and shortly crashes with a fatal error related to "dsp_comm_w" (konppc)|
|thrilld|nwktr|partial|_all three courses_|same as racingj but randomly hangs with sticky 3d during gameplay without a crash, can lower the chances of hanging by underclocking the maincpu and dsp (konppc)<br><br>analog input values in calibration setting go up to 2047 (should go up to 4095 on actual h/w)<br><br>doesn't check for a second cg board meaning it may be possible to remove the second board potentially increasing performance|
|gradius4|hornet|yes|_played through one loop_|"Fatal error: sharc_iop_r: Unimplemented IOP reg 0D at 000224E3" randomly during stage 6 boss, cfr MT#8423<br><br>crashes during mask rom check with drc enabled, cfr MT#6322<br><br>Sometimes softlocks during mask rom check with drc disabled.<br><br>crashes during POST running at 15khz resolution (voodoo?), cfr MT#8523<br><br>Minor background graphical issues with drc enabled, cfr MT#6535|
|nbapbp|hornet|yes|_a few rounds_|same 15khz POST crash as gradius4|
|terabrst|hornet|partial|_played to completion_|has the exact same hang in POST as hangplt<br><br>tilemap priority issues in attract where the 3d should be over the 2d (CG board check, "Alien Invasion"/"Fire the machinegun" sequence, high score screen, "Insert more coins" message on title screen)<br><br>Gun board logic is simulated instead of emulated (tied to IRQs 4 and 5 of the gun board CPU at address 30000e)<br><br>minor 3d graphical problems with drc enabled<br><br>hangs with sticky 3d during major explosion events with drc enabled (stage 1 gas station, stage 1-3 bosses)<br><br>Stage 2 boss sequence is bugged with the flying saucer staying in place (for ~5 mins) instead of moving towards the left building destroying it and spawning the boss|
|terabrstua|hornet|no|N/A|same POST issue as terabrst<br><br>goes into purgatory shortly after boot (konppc)|
|thrilldgeu|hornet|partial|_all three courses_|exact same issues as nwktr thrilld but with one video board|
|sscope|hornet|partial|_played to completion_|scope screen runs at half frame rate compared to pcb recordings<br><br>attract mode scope on main screen has buggy graphics/priority<br><br>Tilemap text has a black box surrounded, likely an unemulated blending feature in k037122, see pcb recordings for how the text should look<br><br>realtime scope option viewing in the main screen doesn't view properly<br><br>random sticky 3d freezes (konppc)<br><br>crashes in POST on second video board check (same reason as gradius4 and nbapbp as second video board runs at 15khz)|
|sscope2|hornet|partial|_played to stage 6_|same above issues as sscope<br><br>bad 3d textures (bad data rom dump or something else?)<br><br>has cab linking (likely similar to k056230 tied through IRQ 2)|
