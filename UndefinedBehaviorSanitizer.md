make SYMBOLS=1 DEBUG=1 OPTIMIZE=3 SANITIZE=undefined CC=@clang LD=@clang++ TARGET=mess -j 9

with "-fsanitize=shift" enabled

```
/home/notroot/trunk/src/emu/machine/s3c24xx.inc:2179:2: runtime error: value -nan is outside the range of representable values of type 'unsigned int'
/home/notroot/trunk/src/emu/rendersw.inc:1843:16: runtime error: value -nan is outside the range of representable values of type 'int'
/home/notroot/trunk/src/emu/rendersw.inc:1844:16: runtime error: value -nan is outside the range of representable values of type 'int'
/home/notroot/trunk/src/emu/rendersw.inc:1845:16: runtime error: value -nan is outside the range of representable values of type 'int'
/home/notroot/trunk/src/emu/rendersw.inc:1846:16: runtime error: value inf is outside the range of representable values of type 'int'
/home/notroot/trunk/src/emu/rendersw.inc:1846:16: runtime error: value -nan is outside the range of representable values of type 'int'
/home/notroot/trunk/src/mame/video/powervr2.c:678:5: runtime error: value 267.75 is outside the range of representable values of type 'unsigned char'
/home/notroot/trunk/src/mame/video/tia.c:284:4: runtime error: value -nan is outside the range of representable values of type 'unsigned char'
/home/notroot/trunk/src/mame/video/tia.c:343:4: runtime error: value -nan is outside the range of representable values of type 'unsigned char'
obj/sdl64d/emu/cpu/m6502/m6502.inc:10567:8: runtime error: signed integer overflow: -2147483648 + -1 cannot be represented in type 'int'
src/emu/bus/megadrive/rom.c:967:28: runtime error: signed integer overflow: 56797 * 131072 cannot be represented in type 'int'
src/emu/bus/megadrive/rom.c:968:16: runtime error: signed integer overflow: 56797 * 131072 cannot be represented in type 'int'
src/emu/bus/megadrive/rom.c:998:43: runtime error: left shift of negative value -86
src/emu/bus/snes/sa1.c:907:46: runtime error: signed integer overflow: -572662307 * 32 cannot be represented in type 'int'
src/emu/bus/snes/snes_slot.c:1360:53: runtime error: shift exponent 123 is too large for 32-bit type 'int'
src/emu/bus/snes/snes_slot.c:1360:53: runtime error: shift exponent 51 is too large for 32-bit type 'int'
src/emu/bus/snes/snes_slot.c:1360:53: runtime error: shift exponent -7 is negative
src/emu/bus/snes/snes_slot.c:1360:53: runtime error: shift exponent 89 is too large for 32-bit type 'int'
src/emu/cpu/arm7/arm7ops.c:150:11: runtime error: shift exponent 32 is too large for 32-bit type 'UINT32' (aka 'unsigned int')
src/emu/cpu/arm7/arm7thmb.c:1354:20: runtime error: left shift of negative value -11
src/emu/cpu/arm7/arm7thmb.c:1354:20: runtime error: left shift of negative value -49
src/emu/cpu/arm7/arm7thmb.c:1368:20: runtime error: left shift of negative value -16
src/emu/cpu/arm7/arm7thmb.c:1368:20: runtime error: left shift of negative value -4
src/emu/cpu/arm7/arm7thmb.c:1368:20: runtime error: left shift of negative value -9
src/emu/cpu/arm7/arm7thmb.c:1381:20: runtime error: left shift of negative value -18
src/emu/cpu/arm7/arm7thmb.c:1381:20: runtime error: left shift of negative value -5
src/emu/cpu/arm7/arm7thmb.c:1394:20: runtime error: left shift of negative value -11
src/emu/cpu/arm7/arm7thmb.c:1394:20: runtime error: left shift of negative value -5
src/emu/cpu/arm7/arm7thmb.c:1407:20: runtime error: left shift of negative value -6
src/emu/cpu/arm7/arm7thmb.c:1420:20: runtime error: left shift of negative value -11
src/emu/cpu/arm7/arm7thmb.c:1459:20: runtime error: left shift of negative value -18
src/emu/cpu/arm7/arm7thmb.c:1472:20: runtime error: left shift of negative value -18
src/emu/cpu/arm7/arm7thmb.c:1485:20: runtime error: left shift of negative value -18
src/emu/cpu/arm7/arm7thmb.c:1498:20: runtime error: left shift of negative value -4
src/emu/cpu/arm7/arm7thmb.c:1498:20: runtime error: left shift of negative value -85
src/emu/cpu/arm7/arm7thmb.c:1511:20: runtime error: left shift of negative value -11
src/emu/cpu/arm7/arm7thmb.c:1511:20: runtime error: left shift of negative value -5
src/emu/cpu/arm7/arm7thmb.c:1524:20: runtime error: left shift of negative value -5
src/emu/cpu/es5510/es5510.c:1212:13: runtime error: left shift of 158463 by 15 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/es5510/es5510.c:1212:13: runtime error: left shift of 261133 by 15 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/es5510/es5510.c:1212:13: runtime error: left shift of 261134 by 15 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/es5510/es5510.c:722:33: runtime error: left shift of negative value -1
src/emu/cpu/es5510/es5510.c:777:76: runtime error: left shift of negative value -11165622
src/emu/cpu/es5510/es5510.c:777:76: runtime error: left shift of negative value -6952960
src/emu/cpu/es5510/es5510.c:777:76: runtime error: left shift of negative value -7699200
src/emu/cpu/jaguar/jaguar.c:907:26: runtime error: signed integer overflow: 63071 * 63071 cannot be represented in type 'int'
src/emu/cpu/m68000/m68kmmu.h:312:62: runtime error: left shift of negative value -1
src/emu/cpu/m68000/m68kmmu.h:407:21: runtime error: left shift of negative value -1
src/emu/cpu/mips/mips3drc.c:1390:5: runtime error: left shift of negative value -16456
src/emu/cpu/mips/mips3drc.c:1390:5: runtime error: left shift of negative value -16480
src/emu/cpu/mips/mips3drc.c:1390:5: runtime error: left shift of negative value -23548
src/emu/cpu/mips/mips3fe.c:109:43: runtime error: left shift of negative value -3
src/emu/cpu/mips/mips3fe.c:109:43: runtime error: left shift of negative value -4
src/emu/cpu/mips/mips3fe.c:109:43: runtime error: left shift of negative value -5
src/emu/cpu/mips/mips3fe.c:125:43: runtime error: left shift of negative value -1
src/emu/cpu/mips/mips3fe.c:125:43: runtime error: left shift of negative value -31
src/emu/cpu/mips/mips3fe.c:399:43: runtime error: left shift of negative value -5
src/emu/cpu/mips/mips3fe.c:399:43: runtime error: left shift of negative value -9
src/emu/cpu/mips/mips3fe.c:426:43: runtime error: left shift of negative value -52
src/emu/cpu/mips/r3000.c:1171:52: runtime error: left shift of negative value -8
src/emu/cpu/mips/r3000.c:1174:54: runtime error: left shift of negative value -2
src/emu/cpu/psx/psx.c:1549:67: runtime error: left shift of negative value -9
src/emu/cpu/rsp/rspdrc.c:3852:19: runtime error: left shift of negative value -3072
src/emu/cpu/rsp/rspdrc.c:4315:23: runtime error: left shift of negative value -28184
src/emu/cpu/rsp/rspdrc.c:6533:47: runtime error: left shift of negative value -1
src/emu/cpu/rsp/rspfe.c:100:45: runtime error: left shift of negative value -187
src/emu/cpu/rsp/rspfe.c:100:45: runtime error: left shift of negative value -3
src/emu/cpu/rsp/rspfe.c:237:45: runtime error: left shift of negative value -6
src/emu/cpu/rsp/rspfe.c:86:45: runtime error: left shift of negative value -2
src/emu/cpu/score/score.c:1262:54: runtime error: left shift of negative value -3
src/emu/cpu/score/score.c:279:13: runtime error: shift exponent 32 is too large for 32-bit type 'int'
src/emu/cpu/score/score.c:279:21: runtime error: signed integer overflow: -2147483648 - 1 cannot be represented in type 'int'
src/emu/cpu/score/score.c:862:53: runtime error: left shift of negative value -124
src/emu/cpu/sh2/sh2drc.c:1538:26: runtime error: left shift of 40964 by 20 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:1538:26: runtime error: left shift of 40981 by 20 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:1538:26: runtime error: left shift of 45054 by 20 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:1552:26: runtime error: left shift of 45064 by 20 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:1552:26: runtime error: left shift of 45070 by 20 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:1552:26: runtime error: left shift of 45246 by 20 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:2702:25: runtime error: left shift of 35080 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:2702:25: runtime error: left shift of 35087 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:2702:25: runtime error: left shift of 35322 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:2715:25: runtime error: left shift of 35585 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:2715:25: runtime error: left shift of 35589 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:2715:25: runtime error: left shift of 35811 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:2730:26: runtime error: left shift of 36105 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:2730:26: runtime error: left shift of 36348 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2drc.c:2751:26: runtime error: left shift of 36860 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2fe.c:692:25: runtime error: left shift of 35080 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2fe.c:692:25: runtime error: left shift of 35589 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2fe.c:692:25: runtime error: left shift of 35811 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2fe.c:700:25: runtime error: left shift of 36860 by 24 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2fe.c:89:33: runtime error: left shift of 40964 by 20 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2fe.c:89:33: runtime error: left shift of 45054 by 20 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh2/sh2fe.c:89:33: runtime error: left shift of 45246 by 20 places cannot be represented in type 'INT32' (aka 'int')
src/emu/cpu/sh4/sh4.c:891:28: runtime error: left shift of negative value -1
src/emu/cpu/sh4/sh4.c:891:28: runtime error: left shift of negative value -127
src/emu/cpu/tms9900/tms9900.c:1981:42: runtime error: signed integer overflow: 60196 * 40292 cannot be represented in type 'int'
src/emu/cpu/tms9900/tms9900.c:2367:50: runtime error: left shift of negative value -1
src/emu/cpu/tms9900/tms9900.c:2456:27: runtime error: left shift of negative value -107
src/emu/cpu/tms9900/tms9900.c:2456:27: runtime error: left shift of negative value -14
src/emu/cpu/tms9900/tms9900.c:2456:27: runtime error: left shift of negative value -5
src/emu/cpu/tms9900/tms9900.c:2456:27: runtime error: left shift of negative value -75
src/emu/cpu/tms9900/tms9995.c:2823:27: runtime error: left shift of negative value -14
src/emu/cpu/tms9900/tms9995.c:2823:27: runtime error: left shift of negative value -2
src/emu/cpu/tms9900/tms9995.c:2823:27: runtime error: left shift of negative value -3
src/emu/cpu/tms9900/tms9995.c:2823:27: runtime error: left shift of negative value -5
src/emu/cpu/tms9900/tms9995.c:2823:27: runtime error: left shift of negative value -6
src/emu/cpu/unsp/unsp.c:376:21: runtime error: shift exponent 128 is too large for 32-bit type 'int'
src/emu/cpu/upd7725/upd7725.c:339:19: runtime error: left shift of negative value -1027474819
src/emu/cpu/z8000/z8000ops.inc:4701:18: runtime error: left shift of negative value -1
src/emu/cpu/z8000/z8000ops.inc:4701:18: runtime error: left shift of negative value -2
src/emu/cpu/z8000/z8000ops.inc:4701:18: runtime error: left shift of negative value -3
src/emu/diexec.c:795:51: runtime error: left shift of negative value -1
src/emu/imagedev/cassette.c:121:44: runtime error: load of value 4294967295, which is not a valid value for type 'cassette_state'
src/emu/imagedev/cassette.c:122:52: runtime error: load of value 4294967295, which is not a valid value for type 'cassette_state'
src/emu/machine/i8257.c:82:19: runtime error: left shift of negative value -2
src/emu/machine/s3c24xx.inc:2176:31: runtime error: division by zero
src/emu/memory.c:3438:77: runtime error: left shift of 256 by 24 places cannot be represented in type 'int'
src/emu/memory.c:3438:77: runtime error: left shift of 257 by 24 places cannot be represented in type 'int'
src/emu/memory.c:3438:77: runtime error: left shift of 258 by 24 places cannot be represented in type 'int'
src/emu/memory.c:3438:77: runtime error: left shift of 268 by 24 places cannot be represented in type 'int'
src/emu/memory.c:3438:77: runtime error: left shift of 271 by 24 places cannot be represented in type 'int'
src/emu/rendersw.inc:1820:61: runtime error: division by zero
src/emu/rendersw.inc:1821:61: runtime error: division by zero
src/emu/rendersw.inc:1822:61: runtime error: division by zero
src/emu/rendersw.inc:1823:61: runtime error: division by zero
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -1
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -10
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -1035
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -12
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -17
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -19
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -2
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -234
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -272
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -28
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -3
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -317
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -344
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -361
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -393
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -5072
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -5144
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -86
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -87
src/emu/sound/fm2612.c:1578:68: runtime error: left shift of negative value -88
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -1
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -10
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -109
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -12
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -13
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -155
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -156
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -2
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -21
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -218
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -22
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -3
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -36
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -4
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -5
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -6299
src/emu/sound/fm2612.c:1627:64: runtime error: left shift of negative value -8
src/emu/sound/fm2612.c:2481:37: runtime error: left shift of negative value -1
src/emu/sound/fm2612.c:2481:37: runtime error: left shift of negative value -127
src/emu/sound/fm2612.c:2481:37: runtime error: left shift of negative value -128
src/emu/sound/fm2612.c:2481:37: runtime error: left shift of negative value -2
src/emu/sound/fm2612.c:2481:37: runtime error: left shift of negative value -4
src/emu/sound/fm.c:1050:68: runtime error: left shift of negative value -1
src/emu/sound/fm.c:1050:68: runtime error: left shift of negative value -4
src/emu/sound/fm.c:1050:68: runtime error: left shift of negative value -44
src/emu/sound/fm.c:1050:68: runtime error: left shift of negative value -5
src/emu/sound/fm.c:1050:68: runtime error: left shift of negative value -8
src/emu/sound/fm.c:1378:65: runtime error: left shift of negative value -4
src/emu/sound/fm.c:1378:65: runtime error: left shift of negative value -9
src/emu/sound/fmopl.c:893:78: runtime error: left shift of negative value -1
src/emu/sound/fmopl.c:934:51: runtime error: left shift of negative value -1
src/emu/sound/mos6560.c:653:30: runtime error: left shift of negative value -16384
src/emu/sound/mos6560.c:655:16: runtime error: left shift of negative value -4096
src/emu/sound/mos7360.c:328:30: runtime error: left shift of negative value -16384
src/emu/sound/mos7360.c:330:16: runtime error: left shift of negative value -4096
src/emu/sound/nes_apu.c:269:16: runtime error: signed integer overflow: 1734723440 + 433680860 cannot be represented in type 'int'
src/emu/sound/nes_apu.c:269:16: runtime error: signed integer overflow: 2083025774 + 130189110 cannot be represented in type 'int'
src/emu/sound/nes_apu.c:269:16: runtime error: signed integer overflow: 2100527966 + 131282997 cannot be represented in type 'int'
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -1
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -10
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -11
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -12
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -14
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -15
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -2
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -22
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -3
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -34
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -4
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -5
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -6
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -64
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -7
src/emu/sound/nes_apu.c:770:24: runtime error: left shift of negative value -8
src/emu/sound/s14001a.c:657:45: runtime error: left shift of negative value -1
src/emu/sound/scspdsp.c:10:21: runtime error: left shift of negative value -10352
src/emu/sound/scspdsp.c:10:21: runtime error: left shift of negative value -11154
src/emu/sound/scspdsp.c:10:21: runtime error: left shift of negative value -316
src/emu/sound/scspdsp.c:160:30: runtime error: left shift of negative value -16
src/emu/sound/scspdsp.c:160:30: runtime error: left shift of negative value -640
src/emu/sound/scspdsp.c:160:30: runtime error: left shift of negative value -80
src/emu/sound/scspdsp.c:166:9: runtime error: left shift of negative value -10240
src/emu/sound/scspdsp.c:166:9: runtime error: left shift of negative value -1280
src/emu/sound/scspdsp.c:166:9: runtime error: left shift of negative value -256
src/emu/sound/scspdsp.c:187:6: runtime error: left shift of negative value -10236
src/emu/sound/scspdsp.c:187:6: runtime error: left shift of negative value -1280
src/emu/sound/scspdsp.c:187:6: runtime error: left shift of negative value -256
src/emu/sound/scspdsp.c:20:14: runtime error: left shift of negative value -10352
src/emu/sound/scspdsp.c:20:14: runtime error: left shift of negative value -11154
src/emu/sound/scspdsp.c:20:14: runtime error: left shift of negative value -2372
src/emu/sound/scspdsp.c:204:5: runtime error: left shift of negative value -22
src/emu/sound/scspdsp.c:22:7: runtime error: left shift of negative value -1307
src/emu/sound/scspdsp.c:22:7: runtime error: left shift of negative value -316
src/emu/sound/scspdsp.c:22:7: runtime error: left shift of negative value -714
src/emu/sound/scspdsp.c:260:4: runtime error: left shift of negative value -3278
src/emu/sound/sp0256.c:1095:47: runtime error: left shift of negative value -1
src/emu/sound/sp0256.c:1102:11: runtime error: left shift of negative value -1
src/emu/sound/sp0256.c:345:42: runtime error: left shift of negative value -102
src/emu/sound/tms5220.c:1046:19: runtime error: left shift of negative value -16
src/emu/sound/tms5220.c:1107:66: runtime error: left shift of negative value -64
src/emu/sound/ym2413.c:888:78: runtime error: left shift of negative value -115
src/emu/sound/ym2413.c:939:53: runtime error: left shift of negative value -4
src/emu/video/snes_ppu.c:1184:52: runtime error: left shift of negative value -572662307
src/emu/video/snes_ppu.c:1186:104: runtime error: left shift of negative value -572662307
src/emu/video/snes_ppu.c:1979:51: runtime error: shift exponent 56797 is too large for 32-bit type 'UINT32' (aka 'unsigned int')
src/emu/video/snes_ppu.c:664:5: runtime error: shift exponent 224 is too large for 32-bit type 'UINT32' (aka 'unsigned int')
src/emu/video/snes_ppu.c:665:5: runtime error: shift exponent 224 is too large for 32-bit type 'UINT32' (aka 'unsigned int')
src/emu/video/snes_ppu.c:725:23: runtime error: shift exponent 224 is too large for 32-bit type 'int'
src/emu/video/snes_ppu.c:731:23: runtime error: shift exponent 221 is too large for 32-bit type 'int'
src/emu/video/snes_ppu.c:813:24: runtime error: shift exponent 221 is too large for 32-bit type 'int'
src/emu/video/snes_ppu.c:825:11: runtime error: left shift of negative value -35
src/emu/video/snes_ppu.c:907:5: runtime error: left shift of 65494 by 19 places cannot be represented in type 'INT32' (aka 'int')
src/emu/video/snes_ppu.c:909:5: runtime error: left shift of 65310 by 19 places cannot be represented in type 'INT32' (aka 'int')
src/emu/video/stvvdp1.c:1238:30: runtime error: left shift of negative value -1
src/emu/video/stvvdp1.c:1238:30: runtime error: left shift of negative value -16
src/emu/video/stvvdp1.c:1238:30: runtime error: left shift of negative value -20
src/emu/video/stvvdp1.c:694:30: runtime error: left shift of negative value -1
src/emu/video/stvvdp1.c:694:30: runtime error: left shift of negative value -16
src/emu/video/stvvdp1.c:694:30: runtime error: left shift of negative value -20
src/lib/formats/cassimg.c:58:25: runtime error: left shift of negative value -12
src/lib/formats/cassimg.c:58:25: runtime error: left shift of negative value -128
src/lib/formats/cassimg.c:58:25: runtime error: left shift of negative value -3
src/lib/formats/cassimg.c:58:25: runtime error: left shift of negative value -48
src/lib/formats/cassimg.c:63:25: runtime error: left shift of negative value -1
src/lib/formats/cassimg.c:63:25: runtime error: left shift of negative value -11599
src/lib/formats/cassimg.c:63:25: runtime error: left shift of negative value -1536
src/lib/formats/cassimg.c:63:25: runtime error: left shift of negative value -23198
src/lib/formats/cassimg.c:63:25: runtime error: left shift of negative value -32767
src/lib/formats/cassimg.c:63:25: runtime error: left shift of negative value -32768
src/lib/formats/td0_dsk.c:926:16: runtime error: shift exponent 68 is too large for 32-bit type 'int'
src/lib/formats/td0_dsk.c:963:18: runtime error: shift exponent 66 is too large for 32-bit type 'int'
src/mame/audio/snes_snd.c:490:19: runtime error: left shift of negative value -1
src/mame/audio/snes_snd.c:490:19: runtime error: left shift of negative value -2
src/mame/audio/snes_snd.c:490:19: runtime error: left shift of negative value -4
src/mame/audio/snes_snd.c:490:19: runtime error: left shift of negative value -5
src/mame/audio/snes_snd.c:490:19: runtime error: left shift of negative value -8
src/mame/audio/snes_snd.c:519:50: runtime error: left shift of negative value -154
src/mame/audio/snes_snd.c:519:68: runtime error: left shift of negative value -154
src/mame/audio/snes_snd.c:538:36: runtime error: left shift of negative value -1280
src/mame/audio/snes_snd.c:538:36: runtime error: left shift of negative value -2048
src/mame/audio/snes_snd.c:538:36: runtime error: left shift of negative value -4
src/mame/audio/snes_snd.c:538:36: runtime error: left shift of negative value -512
src/mame/video/jagblit.inc:494:21: runtime error: signed integer overflow: 2147418112 + 65536 cannot be represented in type 'int'
src/mame/video/jagblit.inc:532:36: runtime error: left shift of 12320768 by 16 places cannot be represented in type 'INT32' (aka 'int')
src/mame/video/jagblit.inc:532:36: runtime error: left shift of 15728640 by 16 places cannot be represented in type 'INT32' (aka 'int')
src/mame/video/jagblit.inc:532:36: runtime error: left shift of 25165824 by 16 places cannot be represented in type 'INT32' (aka 'int')
src/mame/video/n64.c:2028:19: runtime error: left shift of negative value -103
src/mame/video/n64.c:2028:34: runtime error: left shift of negative value -103
src/mame/video/n64.c:2028:49: runtime error: left shift of negative value -60
src/mame/video/n64.c:2028:64: runtime error: left shift of negative value -60
src/mame/video/n64.c:2029:19: runtime error: left shift of negative value -103
src/mame/video/n64.c:2029:34: runtime error: left shift of negative value -103
src/mame/video/n64.c:2029:49: runtime error: left shift of negative value -60
src/mame/video/n64.c:2029:64: runtime error: left shift of negative value -60
src/mame/video/n64.c:2030:19: runtime error: left shift of negative value -103
src/mame/video/n64.c:2030:34: runtime error: left shift of negative value -103
src/mame/video/n64.c:2030:49: runtime error: left shift of negative value -60
src/mame/video/n64.c:2030:64: runtime error: left shift of negative value -60
src/mame/video/n64.c:2031:19: runtime error: left shift of negative value -285
src/mame/video/n64.c:2031:34: runtime error: left shift of negative value -285
src/mame/video/n64.c:2031:49: runtime error: left shift of negative value -285
src/mame/video/n64.c:2031:64: runtime error: left shift of negative value -285
src/mame/video/n64.c:2032:19: runtime error: left shift of negative value -480
src/mame/video/n64.c:2032:34: runtime error: left shift of negative value -480
src/mame/video/n64.c:2032:49: runtime error: left shift of negative value -742
src/mame/video/n64.c:2032:64: runtime error: left shift of negative value -742
src/mame/video/n64.c:2222:54: runtime error: left shift of negative value -2690048
src/mame/video/n64.c:2222:70: runtime error: signed integer overflow: 898105344 - -1982275584 cannot be represented in type 'int'
src/mame/video/n64.c:2223:54: runtime error: left shift of negative value -2048
src/mame/video/n64.c:2224:60: runtime error: signed integer overflow: 1983497216 + 399649920 cannot be represented in type 'int'
src/mame/video/n64.c:2224:69: runtime error: signed integer overflow: 1996822016 - -152465872 cannot be represented in type 'int'
src/mame/video/n64.c:2389:54: runtime error: left shift of negative value -2666496
src/mame/video/n64.c:2389:70: runtime error: signed integer overflow: 1147142144 - -1011056640 cannot be represented in type 'int'
src/mame/video/n64.c:2390:54: runtime error: left shift of negative value -2176
src/mame/video/n64.c:365:16: runtime error: left shift of negative value -238223360
src/mame/video/rdpspn16.c:248:92: runtime error: left shift of 690640818 by 3 places cannot be represented in type 'int'
src/mame/video/rdpspn16.c:342:51: runtime error: negation of -2147483648 cannot be represented in type 'int'; cast to an unsigned type to negate this value to itself
src/mame/video/rdpspn16.c:424:92: runtime error: left shift of 812438784 by 3 places cannot be represented in type 'int'
src/mame/video/rdptpipe.c:487:9: runtime error: left shift of negative value -4096
src/mame/video/rdptpipe.c:497:9: runtime error: left shift of negative value -4096
src/mame/video/rdptpipe.c:582:19: runtime error: signed integer overflow: 2146355712 + 1245184 cannot be represented in type 'int'
src/mame/video/rdptpipe.c:583:19: runtime error: signed integer overflow: -1637842944 + -545259520 cannot be represented in type 'int'
src/mame/video/rdptpipe.c:653:19: runtime error: signed integer overflow: 2146336768 + 1245184 cannot be represented in type 'int'
src/mame/video/rdptpipe.c:654:19: runtime error: signed integer overflow: -2126479360 + -1015021568 cannot be represented in type 'int'
src/mame/video/rdptpipe.c:811:19: runtime error: signed integer overflow: 2146336768 + 1245184 cannot be represented in type 'int'
src/mame/video/rdptpipe.c:812:19: runtime error: signed integer overflow: -1745846272 + -1015021568 cannot be represented in type 'int'
src/mess/audio/gb.c:283:67: runtime error: signed integer overflow: 65536 * 48000 cannot be represented in type 'int'
src/mess/audio/gb.c:783:8: runtime error: left shift of negative value -105
src/mess/audio/gb.c:783:8: runtime error: left shift of negative value -161
src/mess/audio/gb.c:783:8: runtime error: left shift of negative value -28
src/mess/audio/gb.c:783:8: runtime error: left shift of negative value -4
src/mess/audio/gb.c:783:8: runtime error: left shift of negative value -56
src/mess/audio/gb.c:783:8: runtime error: left shift of negative value -63
src/mess/audio/gb.c:784:9: runtime error: left shift of negative value -105
src/mess/audio/gb.c:784:9: runtime error: left shift of negative value -28
src/mess/audio/gb.c:784:9: runtime error: left shift of negative value -4
src/mess/audio/gb.c:784:9: runtime error: left shift of negative value -56
src/mess/audio/gb.c:784:9: runtime error: left shift of negative value -63
src/mess/audio/gb.c:784:9: runtime error: left shift of negative value -7
src/mess/audio/mea8000.c:386:37: runtime error: left shift of negative value -1
src/mess/audio/vboy.c:371:26: runtime error: left shift of negative value -68
src/mess/audio/wswan_snd.c:246:8: runtime error: left shift of negative value -1920
src/mess/audio/wswan_snd.c:247:9: runtime error: left shift of negative value -1920
src/mess/drivers/lola8a.c:212:16: runtime error: shift exponent -1 is negative
src/mess/drivers/supracan.c:967:102: runtime error: left shift of negative value -1
src/mess/drivers/supracan.c:967:114: runtime error: left shift of negative value -1
src/mess/drivers/supracan.c:967:124: runtime error: left shift of negative value -1
src/mess/machine/gb.c:424:44: runtime error: left shift of negative value -1
src/mess/machine/smartmed.c:486:44: runtime error: left shift of negative value -1
```