== Release Date ==
MAME 0.155 was released on 15 October 2014.


== Contributors ==
The known contributors for this version are, in alphabetical order:


* [[2600]]
* [[Ace]]
* [[AintBigAintClever]]
* [[Al Kossow]]
* [[Alex Jackson]]
* [[Andreas Naive]]
* [[Andrew Welburn]]
* [[Angelo Salese]]
* [[Anonymous]]
* [[ANY]]
* [[Arzeno Fabrice]]
* [[asure]]
* [[Basilio Garcia]]
* [[Ben76]]
* [[bnathan]]
* [[Brian Troha]]
* [[bytestorm]]
* [[Cah4e3]]
* [[caius]]
* [[Carl]]
* [[Casper Ti. Vector]]
* [[Cesare Falco]]
* [[Claudio Bechini]]
* [[Comboman]]
* [[darksoft]]
* [[Darq]]
* [[Datasat]]
* [[David Haywood]]
* [[dink]]
* [[Dyq]]
* [[Dragon's Lair Project]]
* [[Dullaron]]
* [[elnaib (AUMAP)]]
* [[f205v]]
* [[Fabio Priuli]]
* [[Felipe Sanches]]
* [[Firehawke]]
* [[Frank Palazzolo]]
* [[ghoolster]]
* [[Gor]]
* [[gregf]]
* [[Guru]]
* [[hap]]
* [[Hammy]]
* [[Icronnya77]]
* [[iq_132]]
* [[J. Wallace]]
* [[Jan Kretschmer]]
* [[Joe Magiera]]
* [[Kai Bauer]]
* [[kurobee]]
* [[lowen]]
* [[Luca Elia]]
* [[Mamesick]]
* [[MarathonMan]]
* [[Mariusz Wojcieszek]]
* [[MASH]]
* [[MetalliC]]
* [[Mucci]]
* [[neocps1]]
* [[Nigel Parker]]
* [[Oliver Galibert]]
* [[Oliver Stöneberg]]
* [[Osso]]
* [[Palindrome]]
* [[Peter Ferrie]]
* [[Phil Bennett]]
* [[phulshof]]
* [[PokeMAME]]
* [[Porchy]]
* [[Pugsy]]
* [[R. Belmont]]
* [[Robbbert]]
* [[Roberto Fresca]]
* [[Rockman]]
* [[rtw]]
* [[ShouTime]]
* [[Silvio Grazini]]
* [[smf]]
* [[Smitdogg]]
* [[stephh]]
* [[Stiletto]]
* [[system11]]
* [[Tafoid]]
* [[The Dumping Union]]
* [[the sheep]]
* [[Tirino73]]
* [[trap15]]
* [[Ville Linde]]
* [[Wilbert Pol]]
* [[Yasuhiro]]


== Specific Contributions ==
The known contributions for this version are, in the order specified in the whatsnew:


* [[system11]] updated tourvis.c: Added version 5.3 BIOS to the Tourvision driver.

* [[Casper Ti. Vector]] updated m68kmake.c: change overlapping memcpy() to memmove().

* [[Roberto Fresca]] changed set mpoker and driver to mgames. Also description from Multi-Poker to Match Games accordingly with the official flyer. http://flyers.arcade-museum.com/?page=thumbs&db=videodb&id=6500 In fact, these are skill instead of poker games. Also added way more documentation and some cosmetic fixes.

* [[Roberto Fresca]] updated the unknown Pac-Man gambling game driver: Rename and redefine the inputs to match the behavior of both games. Added complete instructions to play the stealth gambling game.

* [[Roberto Fresca]] updated the unknown Pac-Man gambling game driver: Added proper sound support. Rearranged some inputs and hooked extra port. Found some DIP switches. Added technical notes and instructions. Cleaned up the whole driver.

* [[Alex Jackson]] updated k053246_k053247_k055673.c: Make 8-bit-per-pixel ROM readback work; hook up ROM readback properly in rungun.c; hook up registers properly in tasman.c (sprite ROM tests pass now, still doesn't draw anything)

* [[dink (FB Alpha project)]] updated fm2612: fixed missing dac channel on savestate load.

* [[Andreas Naive]] added decryption support for Music Ball.

* [[Brian Troha]] updated speedbal.c: Give Music Ball it's own correct Bonus dipswitch settings. Add dipswitch locations to Speed Ball & Music Ball.

* [[iq_132]] improved Funny Strip / Puck People protection simulation.

* [[MASH]] updated tatsumi.c: Fixed Cycle Warriors (set 1) hangs at boot.

* [[Alex Jackson]] updated the k005289 device: fix off-by-one frequency; adds missing detune effect to nemesis BGM.

* [[O. Galibert]] updated the floppy emulation: Handle half and quarter tracks.

* [[Joe Magiera]] updated williams.c - Added missing video board PROM to Joust 2.

* [[R. Belmont]] updated flopimg: don't trash a bunch of memory when loading legacy floppies.

* [[Brian Troha]] and [[system11]] updated gcpinbal.c: Added PCB layout for Grand Cross Pinball.

* [[Brian Troha]] and [[ShouTime]] updated ssv.c: Add PCB for the Storm Blade game rom board.

* [[Dragon's Lair Project]] and [[J. Wallace]] added and reorganised Laserdisc titles to include dumps from other sources. ALG titles in particular have been heavily reorganised.

* [[system11]] updated taito_b.c: Verified clock speeds for the East Technology's ET910000A PCB used by Sel Feena and Ryu Jin.

* [[Phil Bennett]] updated namconb1.c - Improved interrupt handling, fixing raster-effects (used by nebulray and machbrkr) and nebulray test mode.

 * [[Alex Jackson]] implemented the Namco Custom 116 palette and raster IRQ controller as a device, and hooked it up to the namcos1, namconb1 and namcofl drivers.

* [[Alex Jackson]] updated digfx.c: Make some members protected instead of private to be less fascistic and more consistent with other device_interfaces.

* [[Cesare Falco]] updated the SDL port: update manpages.

* [[Cesare Falco]] allowed use of external SQLite3.

* [[Roberto Fresca]] updated coinmvga.c driver: Minor cleanup, new set added, and changed game descriptions.

* [[R. Belmont]] updated the msm5832 device: day of week is 0-6, not 1-7.

* [[system11]] updated galaxian.c: redumped atlantis2.

* [[Luca Elia]] addded preliminary IGS029 protection simulation for mgcs: fixes sound, dips and crash at game start.

* [[Phil Bennett]] updated bwidow.c - Various changes:
** Added address decoder PROMs to Gravitar and clones.
** Renamed ROMs to include correct part numbers and locations.
** Renamed set gravp to gravitar1.

* [[Phil Bennett]] updated centiped.c - Various changes:
** Made centtime the parent (this is actually revision 4).
** Renamed ROMs to include correct part numbers and locations.
** Added sync PROM to Warlords.

* [[system11]] updated fuukifg2.c: Correct clock speeds for the Susume! Mile Smile / Go Go! Mile Smile and Gyakuten!! Puzzle Bancho sets.

* [[iq_132]] added decryption for Gundam Wing: Endless Duel (SNES bootleg).

* [[O. Galibert]] updated the floppy emulation: Don't infloop in set_write_splice when there's no floppy (fixes MT5672).

* [[MarathonMan]] updated mips3drc: Throw badcop exceptions on COP1 accesses while the COP1 status bit is not enabled.

* [[Brian Troha]] updated segaybd.c: Give the new Power Drift (Japan, Link Version) it's own correct dipswitch settings.

* [[Alex Jackson]] updated the ymf278b device: Use the memory system to access wavetable data. This should make it possible to hook up RAM as well as ROM to the device, e.g. for computer sound cards in MESS.
 
* [[Alex Jackson]] updated the psikyo4 driver: Improve and clean up wavetable ROM banking. The mask ROM tests in hotgm4ev and hotgmcki pass now. loderndf still fails for unknown reasons. Miscellaneous cleanups as well.

* [[O. Galibert]] updated mfi_dsk: Fix leaks.

* [[R. Belmont]] updated the SDL port: fall through to the baseline Win32 implementations for file, socket, and pty/named pipe I/O.

* [[R. Belmont]] updated the SDL port: init timebase the first time it's needed on Windows, Mac, and OS/2 targets.

* [[Angelo Salese]] and [[Olivier Galibert]] fixed sprite DMA for Raiden 2, bullets are now visible.

* [[R. Belmont]] updated the SDL port: remove dead code from SDL2 renderer, fix laserdisc crash with SDL2 -video accel rendering.

* [[system11]] replaced a rom in ryukendna set.

* [[R. Belmont]] updated the SDL port: link properly on OS X for SDL2.

* [[R. Belmont]] updated the SDL port: Use the same screen selection method for SDL2 as Windows.

* [[Robbbert]] upgraded various pinballs to working (see list below).

* [[Robbbert]] added sound for Atari pinball machines.

* [[Fabio Priuli]] updated gtia.c: converted to be a device.

* [[Cah4e3]] updated the hikaru driver: add mask dumps for podrace.

* [[Peter Ferrie]] updated voodoo.c, vooddefs.h: Added support for writes to trexInit1 register, to return TMU configuration data. 

* [[Fabio Priuli]] updated antic.c: converted to be a device.

* [[R. Belmont]] updated the SDL port: Allow -sound dsound on SDL Windows builds.

* [[Wilbert Pol]] removed legacy_cpu_device.

* [[trap15]] added proper NMK004 internal rom.

* [[trap15]] and [[David Haywood]] hooked up support for NMK004 internal rom in MAME, replacing Nicola's old simulation code.

* [[trap15]] fixed TLCS90 16-bit timers & support NMI in the core.

* [[trap15]] and [[David Haywood]] provided various tweaks and improvements in nmk16.c (timings, sound balance, etc.):
** US AAF Mustang now has sound / music for the first time.
** Much better sound / music in the following games Bio-ship Paladin, Vandyke, Black Heart, Acrobat Mission, Koutetsu Yousai Strahl, Thunder Dragon, Hacha Mecha Fighter, Super Spacefortress Macross, GunNail.

* [[R. Belmont]] updated the SDL port: use Windows OSD's font-selection semantics for SDL Windows builds.

* [[phulshof]] updated the softlist code: fixed inconsistent -listsoftware output.

* [[Fabio Priuli]] updated the ui: fixed crash when loading floppies with no parent software from softlist (only via internal File Manager, though).

* [[Fabio Priuli]] added generic cartslot / ROM socket slot device, which offers basic allocation and access handlers, and converted a few drivers to use this instead of code from cartslot.c.

* [[Fabio Priuli]] updated the softlist code: restored the support for loading games from compatible softlists (like gbcolor games in gameboy, and viceversa, msx1 carts in msx2, etc.) by using the syntax mess system -media list:gamename You can now for instance use again "mess gbcolor -cart gameboy:sml" to play "Super Mario Land" with the custom palettes of the Game Boy Color.

* [[smf]] provided NS8250 fixes:
** Loopback: tx goes high and data is clocked at the correct rate instead of appearing instantly.
** Modem status register: don't lose track of external signals when starting, resetting, switching loopback off, writing to register.
** Handshaking: active low for consistency (RS232 port now defaults handshaking lines high and serial mouse dtr/rts handling has been adjusted).

* [[Alex Jackson]] provided memory system and Namco improvements:
** Explicit regions in address maps (AM_REGION) are now looked up relative to the device rather than as siblings when in an internal address map (similar to devices and shared pointers). Besides being more orthogonal than before, this allows internal ROMs of MCUs and	similar devices to be hooked up in a nicer and more foolproof way. Updated the m37710 and m5074x (m6502 derivative) to take advantage of this.
** Divided the M37702/M37710 into specific models, with each model having its own internal address map containing the correct amounts of internal RAM and ROM.
** M37702 MCUs found on various Namco PCBs are now all unique devices and have their respective internal ROMs loaded as device ROMs.

* [[Guru]] updated the namcops2: Documentation fixes.

* [[Alex Jackson]] updated addrmap.c: Only install the default device address map if the owner didn't provide one.

* [[smf]] updated the 8250 device: call interrupt callback after clearing internal interrupt state when resetting.

* [[Oliver Stöneberg]] added workaround to build with XCode 6.0.1 out-of-the-box.

* [[lowen, O. Galibert]] updated wd_fdc: Hopefully fix reading sectors with DDAM.

* [[Angelo Salese]] moved protection vectors from hachamfb to hachamf, making the latter to work properly too.

* [[Firehawke]] updated the web UI: allow pasting in text.

* [[Peter Ferrie]] provided Gundam Wing: Endless Duel updates:
** added additional shared memory block.
** added protection handlers.
** corrected reset vector.
** worked around bad startup.
** game now boots but doesn't coin up.

* [[Peter Ferrie]] fixed compile on MSVC 2012 & 2013.

* [[stephh]] updated snesb.c: Add coin/DSW inputs to Gundam Wing, game is now playable.

* [[Robbbert]] updated s4.c : fixed sound, 4 games marked as working (Flash, Stellar Wars, TriZone, TimeWarp).

* [[stephh]] updated snesb: Set up dip switches for Gundam Wing.

* [[Brian Troha]] updated peplus.c: Various fixes, all sets should be working now.

* [[Firehawke]] updated the WebUI: clean up and fixed HTML compliance.

* [[Oliver Stöneberg]] added makefile variable OPENMP to enable usage of OpenMP (includes vconv support of -fopenmp).

* [[Mamesick]] provided blktiger priority fixes.

* [[Comboman]] updated dragrace.c: Added tachometer outputs.

* [[Palindrome]] handcrafted PAL for actual Varth US PCB.

* [[R. Belmont]] and [[MetalliC]] updated awboard: add "offset protection" used by some carts. samsptk and kofxi boot now.

* [[Ville Linde]] updated the model3 driver: Rewrote 2D tilemap rendering.

* [[Alex Jackson]] rewrote k053260 sound device.

* [[Pugsy]] made cheat initialization debugger message more verbose.

* [[iq_132]] made the orlegend111t set work.

* [[Alex Jackson]] updated chqflag.c: improve k007232 volume/pan controls, still largely guesswork.

* [[Alex Jackson]] updated wecleman.c: add missing k007232 volume callback.

* [[anonymous]], [[MetalliC]] and [[rtw]] updated naomi.c:
** [[MetalliC]] and [[rtw]] provided M2-type cartridges 4/8MB mode mapping documentation/code.
** [[MetalliC]] provided F355 protection key, small docs update/corrections.
** [[MetalliC]] implemented Atomiswave controller type register.
** [[anonymous]] and [[MetalliC]] added InitialD Ver3 Cycraft PIC key.

* [[Felipe Sanches]] updated eepromuser.c: Added support for MSM16911 Serial eeprom.

* [[Felipe Sanches]] updated mb88xx.c: Added support for Fujitsu M88201-202 MCU.

* [[Ville Linde]] updated the model3 driver: New 3D renderer + various fixes (still heavily WIP).

* [[smf]] updated the Beatmania IIDX Twinkle hardware: The IDE DMA is now hooked up, but the sound board isn't running well enough yet for it to make a difference. Hooked up the FDC37665GT and HLE the XVD701 and the 68k sound board responses to get most of the games booting. There is no sound and the games all fail with a hdd error when you start a stage. Beatmania IIDX with DDR 2nd Club Version wants the GQ863 hard disk.

* [[smf]] updated the Beatmania IIDX Twinkle hardware: beatmania IIDX Substream with DDR 2nd Club Version 2 wants the harddisk from beatmania IIDX Substream. Added missing 3rd & 6th style CD images & replaced 5th style images.

* [[Carl]] updated the upd7220 device: add Bresenham arc and complete char drawing.

* [[Alex Jackson]] updated the m68000 core: add missing item to save state.

* [[David Haywood]] converted battlera.c driver to use real PCE video code, fixing several longstanding bugs (present since driver was added in 0.37b2 era).

* [[David Haywood]] reorganized ST0016 code, detangling several drivers, and fixing some missing video features used by gostop.

* [[David Haywood]] refactored legionna.c COP code to use new Raiden II implementation fixing several bugs along the way.

* [[David Haywood]] tweaked Raiden II collision detection based on user feedback citing specific bullet patterns and expected hitbox sizes.

* [[David Haywood]] added note about tharrier Dipswitches being likely read via the protection device (not yet hooked up).

* [[David Haywood]] fixed girls 4,5,6 in the 'popbingo' bonus rounds.

* [[Dink]] and [[David Haywood]] fixed what appears to be bad sound ROM banking in sandscrp.


== Game Support ==


'''New games added or promoted from NOT_WORKING status'''
* [http://www.progettoemma.net/index.php?gioco=musicbal&lang=en Music Ball]
* [http://www.progettoemma.net/index.php?gioco=bmcpokr&lang=en Dongfang Shenlong]
* [http://www.progettoemma.net/index.php?gioco=sboblbobl&lang=en Bobble Bobble (set 2)]
* [http://www.progettoemma.net/index.php?gioco=jumpjump&lang=en Jump Jump]
* [http://www.progettoemma.net/index.php?gioco=elfin&lang=en Elfin]
* [http://www.progettoemma.net/index.php?gioco=raiden2&lang=en Raiden 2]
* [http://www.progettoemma.net/index.php?gioco=raidendx&lang=en Raiden DX]
* [http://www.progettoemma.net/index.php?gioco=r2dx_v33&lang=en Raiden II New / Raiden DX (newer V33 PCB) (2 sets, different EEPROM for each game)]
* [http://www.progettoemma.net/index.php?gioco=nzeroteam&lang=en New Zero Team / Zero Team 2000]
* [http://www.progettoemma.net/index.php?gioco=pepk1024&lang=en Player's Edge (PK1024) Aces and Faces Poker]
* [http://www.progettoemma.net/index.php?gioco=americna&lang=en Americana (9131-00)]
* [http://www.progettoemma.net/index.php?gioco=endless&lang=en Gundam Wing: Endless Duel (SNES bootleg)]
* [http://www.progettoemma.net/index.php?gioco=mgavegas&lang=en Vegas 1 (Ver 2.3 dual coin pulse, shorter)]
* [http://www.progettoemma.net/index.php?gioco=mgavegas21&lang=en Vegas 1 (Ver 2.1 dual coin pulse, longer)]
* [http://www.progettoemma.net/index.php?gioco=mgavegas133&lang=en Vegas 1 (Ver 1.33 single coin pulse)]
* [http://www.progettoemma.net/index.php?gioco=mtjpoker&lang=en Merit Touch Joker Poker (9132-00)]
* [http://www.progettoemma.net/index.php?gioco=blvelvet&lang=en Black Velvet]
* [http://www.progettoemma.net/index.php?gioco=camlight&lang=en Camel Lights]
* [http://www.progettoemma.net/index.php?gioco=foxylady&lang=en Foxy Lady]
* [http://www.progettoemma.net/index.php?gioco=real&lang=en Real]
* [http://www.progettoemma.net/index.php?gioco=rio&lang=en Rio]
* [http://www.progettoemma.net/index.php?gioco=chucklck&lang=en Chuck-a-luck]
* [http://www.progettoemma.net/index.php?gioco=famlyfun&lang=en Family Fun]
* [http://www.progettoemma.net/index.php?gioco=startrip&lang=en Star Trip]
* [http://www.progettoemma.net/index.php?gioco=vegasgp&lang=en Vegas]
* [http://www.progettoemma.net/index.php?gioco=sshootep&lang=en Sharp Shooter]
* [http://www.progettoemma.net/index.php?gioco=coneyis&lang=en Old Coney Island]
* [http://www.progettoemma.net/index.php?gioco=lizard&lang=en Pinball Lizard]
* [http://www.progettoemma.net/index.php?gioco=suprnova&lang=en Super Nova]
* [http://www.progettoemma.net/index.php?gioco=sshootr2&lang=en Sharp Shooter II]
* [http://www.progettoemma.net/index.php?gioco=gwarfare&lang=en Global Warfare]
* [http://www.progettoemma.net/index.php?gioco=attila&lang=en Attila the Hun]
* [http://www.progettoemma.net/index.php?gioco=agent777&lang=en Agents 777]
* [http://www.progettoemma.net/index.php?gioco=cpthook&lang=en Captain Hook]
* [http://www.progettoemma.net/index.php?gioco=ladyshot&lang=en Lady Sharpshooter]
* [http://www.progettoemma.net/index.php?gioco=rota_101&lang=en Rotation VIII (v. 1.01)]
* [http://www.progettoemma.net/index.php?gioco=rota_115&lang=en Rotation VIII (v. 1.15)]
* [http://www.progettoemma.net/index.php?gioco=pinball&lang=en Pinball]
* [http://www.progettoemma.net/index.php?gioco=stingray&lang=en Stingray ]
* [http://www.progettoemma.net/index.php?gioco=stars&lang=en Stars]
* [http://www.progettoemma.net/index.php?gioco=memlane&lang=en Memory Lane]
* [http://www.progettoemma.net/index.php?gioco=lectrono&lang=en Lectronamo]
* [http://www.progettoemma.net/index.php?gioco=wildfyre&lang=en Wildfyre]
* [http://www.progettoemma.net/index.php?gioco=nugent&lang=en Nugent]
* [http://www.progettoemma.net/index.php?gioco=dracula&lang=en Dracula]
* [http://www.progettoemma.net/index.php?gioco=trident&lang=en Trident]
* [http://www.progettoemma.net/index.php?gioco=hothand&lang=en Hot Hand]
* [http://www.progettoemma.net/index.php?gioco=magic&lang=en Magic]
* [http://www.progettoemma.net/index.php?gioco=princess&lang=en Cosmic Princess]
* [http://www.progettoemma.net/index.php?gioco=freedom&lang=en Freedom]
* [http://www.progettoemma.net/index.php?gioco=nightrdr&lang=en Night Rider]
* [http://www.progettoemma.net/index.php?gioco=blackjck&lang=en Black Jack]
* [http://www.progettoemma.net/index.php?gioco=evelknie&lang=en Evel Knievel]
* [http://www.progettoemma.net/index.php?gioco=matahari&lang=en Mata Hari]
* [http://www.progettoemma.net/index.php?gioco=eightbll&lang=en Eight Ball]
* [http://www.progettoemma.net/index.php?gioco=pwerplay&lang=en Power Play]
* [http://www.progettoemma.net/index.php?gioco=stk_sprs&lang=en Strikes and Spares]
* [http://www.progettoemma.net/index.php?gioco=suprpick&lang=en Super Picker]
* [http://www.progettoemma.net/index.php?gioco=royclark&lang=en Roy Clark - The Entertainer]
* [http://www.progettoemma.net/index.php?gioco=thndbolt&lang=en Thunderbolt]
* [http://www.progettoemma.net/index.php?gioco=hoedown&lang=en Hoe Down]
* [http://www.progettoemma.net/index.php?gioco=takefive&lang=en Take Five]
* [http://www.progettoemma.net/index.php?gioco=heartspd&lang=en Hearts & Spades]
* [http://www.progettoemma.net/index.php?gioco=foathens&lang=en Flame of Athens]
* [http://www.progettoemma.net/index.php?gioco=disco79&lang=en Disco '79]
* [http://www.progettoemma.net/index.php?gioco=erosone&lang=en Eros One]
* [http://www.progettoemma.net/index.php?gioco=circa33&lang=en Circa 1933]
* [http://www.progettoemma.net/index.php?gioco=starshot&lang=en Star Shooter]
* [http://www.progettoemma.net/index.php?gioco=fjholden&lang=en FJ Holden]
* [http://www.progettoemma.net/index.php?gioco=orbit1&lang=en Orbit 1]
* [http://www.progettoemma.net/index.php?gioco=shark&lang=en Shark]
* [http://www.progettoemma.net/index.php?gioco=howzat&lang=en Howzat!]
* [http://www.progettoemma.net/index.php?gioco=empsback&lang=en The Empire Strikes Back]
* [http://www.progettoemma.net/index.php?gioco=atla_ltd&lang=en Atlantis]
* [http://www.progettoemma.net/index.php?gioco=bhol_ltd&lang=en Black Hole]
* [http://www.progettoemma.net/index.php?gioco=hvymetap&lang=en Heavy Metal]
* [http://www.progettoemma.net/index.php?gioco=taitest&lang=en Taito Test Fixture]
* [http://www.progettoemma.net/index.php?gioco=shock&lang=en Shock]
* [http://www.progettoemma.net/index.php?gioco=obaoba&lang=en Oba Oba]
* [http://www.progettoemma.net/index.php?gioco=meteort&lang=en Meteor]
* [http://www.progettoemma.net/index.php?gioco=sureshop&lang=en Sure Shot]
* [http://www.progettoemma.net/index.php?gioco=cosmic&lang=en Cosmic]
* [http://www.progettoemma.net/index.php?gioco=vortexp&lang=en Vortex]
* [http://www.progettoemma.net/index.php?gioco=rally&lang=en Rally]
* [http://www.progettoemma.net/index.php?gioco=stest&lang=en Speed Test]
* [http://www.progettoemma.net/index.php?gioco=drakor&lang=en Drakor]
* [http://www.progettoemma.net/index.php?gioco=brvteam&lang=en Brave Team]
* [http://www.progettoemma.net/index.php?gioco=canasta&lang=en Canasta 86]
* [http://www.progettoemma.net/index.php?gioco=lapbylap&lang=en Lap by Lap]
* [http://www.progettoemma.net/index.php?gioco=pinmoonl&lang=en Moon Light]
* [http://www.progettoemma.net/index.php?gioco=pinclown&lang=en Clown]
* [http://www.progettoemma.net/index.php?gioco=atleta&lang=en Atleta]
* [http://www.progettoemma.net/index.php?gioco=mundial&lang=en Mundial 90]
* [http://www.progettoemma.net/index.php?gioco=corsario&lang=en Corsario]
* [http://www.progettoemma.net/index.php?gioco=ind250cc&lang=en 250CC]
* [http://www.progettoemma.net/index.php?gioco=faeton&lang=en Faeton]
* [http://www.progettoemma.net/index.php?gioco=skijump&lang=en Ski Jump]
* [http://www.progettoemma.net/index.php?gioco=spacecty&lang=en Space City]
* [http://www.progettoemma.net/index.php?gioco=strike&lang=en Strike]
* [http://www.progettoemma.net/index.php?gioco=odin&lang=en Odin]
* [http://www.progettoemma.net/index.php?gioco=odin_dlx&lang=en Odin De Luxe]
* [http://www.progettoemma.net/index.php?gioco=solarwap&lang=en Solar Wars]
* [http://www.progettoemma.net/index.php?gioco=poleposn&lang=en Pole Position]
* [http://www.progettoemma.net/index.php?gioco=sonstwar&lang=en Star Wars]
* [http://www.progettoemma.net/index.php?gioco=wolfman&lang=en Wolf Man]
* [http://www.progettoemma.net/index.php?gioco=nemesisp&lang=en Nemesis]
* [http://www.progettoemma.net/index.php?gioco=odisea&lang=en Odisea Paris-Dakar]
* [http://www.progettoemma.net/index.php?gioco=flash_l2&lang=en Flash]
* [http://www.progettoemma.net/index.php?gioco=trizn_l1&lang=en Tri-Zone]
* [http://www.progettoemma.net/index.php?gioco=tmwrp_l2&lang=en Time Warp]
* [http://www.progettoemma.net/index.php?gioco=stlwr_l2&lang=en Stellar Wars]
* [http://www.progettoemma.net/index.php?gioco=lzbal_l2&lang=en Laser Ball]
* [http://www.progettoemma.net/index.php?gioco=scrpn_l1&lang=en Scorpion]
* [http://www.progettoemma.net/index.php?gioco=blkou_l1&lang=en Blackout]
* [http://www.progettoemma.net/index.php?gioco=grgar_l1&lang=en Gorgar]
* [http://www.progettoemma.net/index.php?gioco=algar_l1&lang=en Algar]
* [http://www.progettoemma.net/index.php?gioco=alpok_l6&lang=en Alien Poker]
* [http://www.progettoemma.net/index.php?gioco=wrlok_l3&lang=en Warlok]
* [http://www.progettoemma.net/index.php?gioco=lsrcu_l2&lang=en Laser Cue]
* [http://www.progettoemma.net/index.php?gioco=tmfnt_l5&lang=en Time Fantasy]
* [http://www.progettoemma.net/index.php?gioco=thund_p1&lang=en Thunderball]
* [http://www.progettoemma.net/index.php?gioco=scrzy_l1&lang=en Still Crazy]
* [http://www.progettoemma.net/index.php?gioco=bk_l4&lang=en Black Knight]
* [http://www.progettoemma.net/index.php?gioco=csmic_l1&lang=en Cosmic Gunfighter]
* [http://www.progettoemma.net/index.php?gioco=pharo_l2&lang=en Pharaoh]
* [http://www.progettoemma.net/index.php?gioco=strlt_l1&lang=en Star Light]
* [http://www.progettoemma.net/index.php?gioco=jngld_l2&lang=en Jungle Lord]
* [http://www.progettoemma.net/index.php?gioco=fpwr2_l2&lang=en Firepower II]
* [http://www.progettoemma.net/index.php?gioco=vrkon_l1&lang=en Varkon]
* [http://www.progettoemma.net/index.php?gioco=dfndr_l4&lang=en Defender]
* [http://www.progettoemma.net/index.php?gioco=sorcr_l2&lang=en Sorcerer]
* [http://www.progettoemma.net/index.php?gioco=sshtl_l7&lang=en Space Shuttle]


'''New clones added'''
* [http://www.progettoemma.net/index.php?gioco=pex0124&lang=en Player's Edge Plus (X000124P+XP000053) Deuces Wild Poker]
* [http://www.progettoemma.net/index.php?gioco=pex2308p&lang=en Player's Edge Plus (X002308P+XP000112) Triple Double Bonus Poker]
* [http://www.progettoemma.net/index.php?gioco=armwara&lang=en Armored Warriors (Asia 941024)]
* [http://www.progettoemma.net/index.php?gioco=punchouta&lang=en Punch-Out!! (Rev B)]
* [http://www.progettoemma.net/index.php?gioco=spnchouta&lang=en Super Punch-Out!! (Rev A)]
* [http://www.progettoemma.net/index.php?gioco=f1enu&lang=en F1 Exhaust Note (US)]
* [http://www.progettoemma.net/index.php?gioco=copsuk&lang=en Cops (UK)]
* [http://www.progettoemma.net/index.php?gioco=pacmaniao&lang=en Pac-Mania (111187 sound program)]
* [http://www.progettoemma.net/index.php?gioco=stmbladej&lang=en Storm Blade (Japan)]
* [http://www.progettoemma.net/index.php?gioco=searchey&lang=en Search Eye (English / Korean / Japanese / Spanish)]
* [http://www.progettoemma.net/index.php?gioco=skysharka&lang=en Sky Shark (US, set 2)]
* [http://www.progettoemma.net/index.php?gioco=growla&lang=en Growl (World, Rev 1)]
* [http://www.progettoemma.net/index.php?gioco=bonzeadvp&lang=en Bonze Adventure (World, prototype)]
* [http://www.progettoemma.net/index.php?gioco=coloramas&lang=en Colorama (P521 V13, Spanish)]
* [http://www.progettoemma.net/index.php?gioco=viprp1h&lang=en Viper Phase 1 (New Version, Holland)]
* [http://www.progettoemma.net/index.php?gioco=phoenixdal&lang=en Phoenix (D&L bootleg)]
* [http://www.progettoemma.net/index.php?gioco=wb3bble&lang=en Wonder Boy III - Monster Lair (encrypted bootleg)]
* [http://www.progettoemma.net/index.php?gioco=shdancbla&lang=en Shadow Dancer (bootleg, set 2)] 
* [http://www.progettoemma.net/index.php?gioco=19xxa&lang=en 19XX: The War Against Destiny (Asia 960104)]
* [http://www.progettoemma.net/index.php?gioco=foodf1&lang=en Food Fight (rev 1)]
* [http://www.progettoemma.net/index.php?gioco=candory&lang=en Candory (Ponpoko bootleg with Mario)]
* [http://www.progettoemma.net/index.php?gioco=centiped1&lang=en Centipede (revision 1)]
* [http://www.progettoemma.net/index.php?gioco=arescuej&lang=en Air Rescue (Japan)]
* [http://www.progettoemma.net/index.php?gioco=gaplust&lang=en Gaplus (Tecfri PCB)]
* [http://www.progettoemma.net/index.php?gioco=simpsons2p3&lang=en The Simpsons (2 Players World, set 3)]
* [http://www.progettoemma.net/index.php?gioco=fantasian&lang=en Fantasia (940803 PCB)]
* [http://www.progettoemma.net/index.php?gioco=xfilesk&lang=en The X-Files]
* [http://www.progettoemma.net/index.php?gioco=vendetta2peba&lang=en Vendetta (World, 2 Players, ver. unknown)]
* [http://www.progettoemma.net/index.php?gioco=hachamfb&lang=en Hacha Mecha Fighter (19th Sep. 1991, unprotected, bootleg Thunder Dragon conversion)]
* [http://www.progettoemma.net/index.php?gioco=mmancp2ur1&lang=en Mega Man: The Power Battle (CPS2, USA 950926, SAMPLE Version)]
* [http://www.progettoemma.net/index.php?gioco=raidendxj&lang=en Raiden DX (Japan)]
* [http://www.progettoemma.net/index.php?gioco=raidendxch&lang=en Raiden DX (China, Ideal International Development Corp license)]
* [http://www.progettoemma.net/index.php?gioco=raiden2u&lang=en Raiden II (US, set 2)]
* [http://www.progettoemma.net/index.php?gioco=raiden2g&lang=en Raiden II (easy version, Germany)]
* [http://www.progettoemma.net/index.php?gioco=raiden2dx&lang=en Raiden II (harder, Raiden DX hardware)]
* [http://www.progettoemma.net/index.php?gioco=baryona&lang=en Baryon - Future Assault (set 2)]
* [http://www.progettoemma.net/index.php?gioco=pepp0158&lang=en Player's Edge Plus (PP0158) 4 of a Kind Bonus Poker (set 1)]
* [http://www.progettoemma.net/index.php?gioco=zerohouri&lang=en Zero Hour (Inder)]
* [http://www.progettoemma.net/index.php?gioco=initdo&lang=en Initial D Arcade Stage (Japan)]
* [http://www.progettoemma.net/index.php?gioco=mbutrfly&lang=en Initial D Arcade Stage Ver. 2 (Japan)]
* [http://www.progettoemma.net/index.php?gioco=sf2mdtc&lang=en Street Fighter II': Magic Delta Turbo (bootleg, set 4)]
* [http://www.progettoemma.net/index.php?gioco=sf2m9&lang=en Street Fighter II': Champion Edition (M9, bootleg)]
* [http://www.progettoemma.net/index.php?gioco=sf2ebbl2&lang=en Street Fighter II: The World Warrior (TAB Austria, bootleg, set 3)]
* [http://www.progettoemma.net/index.php?gioco=sf2ebbl3&lang=en Street Fighter II: The World Warrior (TAB Austria, bootleg, set 4)]
* [http://www.progettoemma.net/index.php?gioco=orlegend111t&lang=en Oriental Legend / Xi You Shi E Zhuan (ver. 111, Taiwanese Board)]
* [http://www.progettoemma.net/index.php?gioco=arkanoidj&lang=en Arkanoid (Japan)]
* [http://www.progettoemma.net/index.php?gioco=chelnovjbl&lang=en Chelnov - Atomic Runner (Japan, bootleg with I8031, set 1)]
* [http://www.progettoemma.net/index.php?gioco=chelnovjbla&lang=en Chelnov - Atomic Runner (Japan, bootleg with I8031, set 2)]
* [http://www.progettoemma.net/index.php?gioco=shtriderb&lang=en Shot Rider (bootleg)]
* [http://www.progettoemma.net/index.php?gioco=hexaa&lang=en Hexa (with 2xZ80, protected)]
* [http://www.progettoemma.net/index.php?gioco=jumpinga&lang=en Jumping (set 2)]
* [http://www.progettoemma.net/index.php?gioco=pacmanjpm&lang=en Pac-Man (JPM bootleg)]
* [http://www.progettoemma.net/index.php?gioco=speedup10&lang=en Speed Up (Version 1.00)]
* [http://www.progettoemma.net/index.php?gioco=friskytb&lang=en Frisky Tom (set 3, encrypted?)]
* [http://www.progettoemma.net/index.php?gioco=pengojpm&lang=en Pengo (bootleg on JPM Pac-Man hardware)]
* [http://www.progettoemma.net/index.php?gioco=ssf2&lang=en Super Street Fighter II: The New Challengers (World 931005)]
* [http://www.progettoemma.net/index.php?gioco=froggeram&lang=en Frogger (bootleg on Amigo? hardware)]
* [http://www.progettoemma.net/index.php?gioco=mspacmanblt&lang=en Come-Cocos (Ms. Pac-Man) ('Made in Greece' Triunvi bootleg)]
* [http://www.progettoemma.net/index.php?gioco=mariobl&lang=en Mario Bros. (Japan, bootleg) (different music/sfx)]


'''New games marked as GAME_NOT_WORKING'''
* [http://www.progettoemma.net/index.php?gioco=revlatns&lang=en Revelations (Nova Productions)]
* [http://www.progettoemma.net/index.php?gioco=cafepara&lang=en Mahjong Cafe Paradise]
* [http://www.progettoemma.net/index.php?gioco=numcrash&lang=en Number Crash]
* [http://www.progettoemma.net/index.php?gioco=suhosong&lang=en Su Ho Seong]
* [http://www.progettoemma.net/index.php?gioco=hostinv&lang=en Host Invaders]
* [http://www.progettoemma.net/index.php?gioco=pdriftl&lang=en Power Drift (Japan, Link Version)]
* [http://www.progettoemma.net/index.php?gioco=bazooka&lang=en Bazooka (TTL)]
* [http://www.progettoemma.net/index.php?gioco=wontmuch&lang=en Won!Tertainment Music Channel]
* [http://www.progettoemma.net/index.php?gioco=yorizori&lang=en Yori Zori Kuk Kuk]
* [http://www.progettoemma.net/index.php?gioco=spcwarp&lang=en Space Warp (Century Electronics)]
* [http://www.progettoemma.net/index.php?gioco=trivia&lang=en Trivia (TTL)]
* [http://www.progettoemma.net/index.php?gioco=sbxc&lang=en Sengoku Basara X Cross]
* [http://www.progettoemma.net/index.php?gioco=kinniku2&lang=en Kinnikuman Muscle Grand Prix 2]
* [http://www.progettoemma.net/index.php?gioco=gdvsgdnx&lang=en Gundam vs. Gundam Next]
* [http://www.progettoemma.net/index.php?gioco=eggsplc&lang=en Eggs Playing Chicken]
* [http://www.progettoemma.net/index.php?gioco=cspin2&lang=en Capriccio Spin 2]
* [http://www.progettoemma.net/index.php?gioco=caprcyc&lang=en Capriccio Cyclone]
* [http://www.progettoemma.net/index.php?gioco=mushi2k5&lang=en MushiKing The King Of Beetle 2K5 1st]


[[Category:Releases 2014]]