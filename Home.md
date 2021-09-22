# Issues / Limitations / TODOs

This is a very rudimentary proof-of-concept. Many things are missing or broken.

**Missing Instructions:**

Firstly, there are a number of instructions that aren't correctly disassembled by capstone, e.g. lines like:

```
/* 22D88 80032788 00E8C848 */  .byte      0x00, 0xe8, 0xc8, 0x48
/* 22D94 80032794 00F0C848 */  .byte      0x00, 0xf0, 0xc8, 0x48
/* 22DA0 800327A0 00D0C848 */  .byte      0x00, 0xd0, 0xc8, 0x48
/* 22DAC 800327AC 00D8C848 */  .byte      0x00, 0xd8, 0xc8, 0x48
/* 22DB8 800327B8 00E0C848 */  .byte      0x00, 0xe0, 0xc8, 0x48
/* 22DC0 800327C0 00C0C048 */  .byte      0x00, 0xc0, 0xc0, 0x48
/* 22DC4 800327C4 00C8C048 */  .byte      0x00, 0xc8, 0xc0, 0x48
```

These should be translated to the GTE macros and/or assembled via `ASPSX.EXE` rather than the MIPS `as` binary.

**Incorrect ASM:**

For example:
```
wine CCPSX.EXE -c -G 0 -Wall -O2 -Iinclude esa/src/3F424.c -o build/esa/src/3F424.c.obj
Z:\ESA\ESA\ASM\NONMATCHINGS\3F424\FUNC_8004EE24.ASM(23) : Error : Illegal addressing mode
lh $10, ($2)
Z:\ESA\ESA\ASM\NONMATCHINGS\3F424\FUNC_8004EE24.ASM(39) : Error : Illegal addressing mode
lh $2, ($7)
Z:\ESA\ESA\ASM\NONMATCHINGS\3F424\FUNC_8004EE24.ASM(73) : Error : Illegal addressing mode
lh $10, ($2)
Z:\ESA\ESA\ASM\NONMATCHINGS\3F424\FUNC_8004EE24.ASM(89) : Error : Illegal addressing mode
lh $2, ($3)
Z:\ESA\ESA\ASM\NONMATCHINGS\3F424\FUNC_8004EE24.ASM(123) : Error : Illegal addressing mode
sh $7, ($2)
```

**INCLUDE_ASM:**

Currently only 1 INCLUDE_ASM per C file. Mixing C with INCLUDE_ASM also results in a mismatch.


# Decompilation Tools

## splat

Naive disassembly on `mkst/psx` branch.

Data/Rodata disassembly is missing (needs little-endian as a minimum)

## asm-differ

`asm-differ` can be used to diff the asm in realtime

```sh
python3 tools/asm-differ/diff.py -mwo3 func_DEADBEEF
```

## decomp-permuter

TODO: 2-stage compile needs handling, as does little-endian, r3000 arch etc.


# Game Info

There are a number of files on the CDROM, explanation are work-in-progress:

**Executables:**
 - `esa.dat`; main game (& more?)
 - `pt.dat`; main menu (& more?)
 - `sles_018.71`; loader (runs `pt.dat/esa.dat`)

**Data:**
 - `sv.wad`; game data, can be extracted with `extract_sv_wad.py` in `scripts/` directory
 - `esa.txt`; (more) strings

**FMV:**
 - `sv.str`; images/video?
 - `stream/*.str`; `MDEC video stream` files
 - `stream/*.xa`; [XA](https://en.wikipedia.org/wiki/XA) format files
