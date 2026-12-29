# Outside code, tools and licences

This list rests on the notes and headers kept while the code was written, a comparison with the projects named below, and the linker's list of what goes into each program.

## Part of this project

- **Converter and encoder:** everything in `enc/`: `converter.c`, `os.c`, `pv2enc.c`, `card.c`, `cpu.c`, `film.c`, `bits.h`, `usual.h`, `cycles.h`, `kernels.cl` and the Python and shell scripts. The OpenCL functions are declared by hand from the public OpenCL specification. No header or loader is copied.
- **The film format and its decoder:** `common/`, except for the sound method and its table (see QOA).
- **The player:** `player/main.c`, `old.c` and `cinepak.c`. `cinepak.c` was written for this project from the published description of the Cinepak format. No Cinepak code was copied.
- **Tests and scripts:** `test/`, except for the parts of `test/qsim.patch` that are openfpgaSDK's own lines, and `package.sh`.

These files are Interface 2037's, all rights reserved: see `LICENSE`. Their headers say `SPDX-License-Identifier: LicenseRef-Interface2037` (`common/pv2snd.c` adds MIT for QOA's part). Versions up to v0.7.0 carried MIT headers.

The picture format uses well-known ideas: 16x16 and 8x8 moving blocks, an 8x8 whole-number cosine transform with the numbers 10 9 6 2 and 5 2 (a published family, also used by the AVS video standard), the usual zigzag order and Huffman codes. These are methods, not copied code. Patents were not checked.

## PocketFin

No code from PocketFin is in here.

## Copied or adapted source code

| What | Where here | From | Licence |
|---|---|---|---|
| QOA, the sound method: the 16x8 table is QOA's, and the decoder follows its method. The code is new | `common/pv2snd.c`, sound part of `enc/film.c` | https://github.com/phoboslab/qoa (Dominic Szablewski) | MIT, `licenses/QOA-MIT.txt` |
| 8x8 letters 32 to 127 | `player/font.h` | openfpgaOS, `src/firmware/os/targets/pocket/terminal.c`: https://github.com/openfpgaOS/openfpgaCore | Apache-2.0 |
| Build file for a custom core, with the name changed | `player/Makefile` | openfpgaSDK's project template: https://github.com/openfpgaOS/openfpgaSDK | Apache-2.0 |
| The core's settings. `audio.json`, `interact.json` and `variants.json` are unchanged; `core.json`, `data.json`, `input.json` and `video.json` are changed for the film player | `sdcard/Cores/interface2037.PocketMatinee/*.json` | openfpgaSDK's Pocket templates | Apache-2.0 |
| Changes to the simulator, with some of its own lines around them | `test/qsim.patch` | openfpgaSDK `tools/qsim` | Apache-2.0 |

## Built files from others, kept here unchanged

| File | From | SHA-256 |
|---|---|---|
| `sdcard/Cores/interface2037.PocketMatinee/os25.rbf_r` (the chip image) | `runtime/pocket/os25.rbf_r` | `0faed65d6120723f5a6e5dd956c80ede0c6c1df67d9cf9276b193beb588ebd1f` |
| `sdcard/Assets/pocketmatinee/common/os.bin` (the system) | `runtime/pocket/os.bin` | `1eb00b5ba253c25411d335ca85e8970635032f865d7f92ac1f2816c4eac914c6` |
| `sdcard/Cores/interface2037.PocketMatinee/loader.bin` | `runtime/pocket/loader.bin` | `fc1f8d37eb0fb322006b4428f0b59d2801c9b74978bd3f24103f5f9bbfca3c99` |

All three are byte for byte the files of openfpgaSDK v1.1.0, commit `53606702f61813c6e2d5076d99bf02dafc7a5317`. Their source is https://github.com/openfpgaOS/openfpgaCore, tag `openfpgaos-pocket-v1.1.0`. By that project's own notice they contain:

| Part | In | Licence |
|---|---|---|
| openfpgaOS (ThinkElastic) | all | Apache-2.0 |
| Analogue Pocket Framework (Analogue) | chip image | Analogue's own agreement: only for making things for Analogue's products |
| Analogizer (RndMnkIII), with MiSTer video parts by Till Harbaum, Alexey Melnikov, Mike Simone and others | chip image | GPL. The project lists it as GPL-2.0-or-later, but the headers of `scandoubler.v` and `scandoubler_2.v` say version 3 or later |
| Intel/Altera clock and memory blocks | chip image | Intel's FPGA IP terms |
| VexiiRiscv and SpinalHDL, https://github.com/SpinalHDL/VexiiRiscv | chip image | MIT |
| cram0_phy (Adam Gastineau), and an SDRAM method from Obsidian.dev's openRTL | chip image | MIT |
| musl libc, https://musl.libc.org | system | MIT |
| dlmalloc (Doug Lea) | system | CC0 / MIT-0 |
| lib9660 (Erin Shepherd) | system | ISC |

`sdcard/Assets/pocketmatinee/common/filmplayer.elf` is the player from `player/`, built with openfpgaSDK. It also contains the SDK's start-up code (Apache-2.0), musl (MIT) and GCC's libgcc (GPL-3.0 with the Runtime Library Exception, which allows this without conditions on the player).

## Inside "PocketMatinee Converter.exe" besides the code here

| What | Licence |
|---|---|
| mingw-w64 start-up code and C library parts, https://www.mingw-w64.org | ZPL-2.1, public domain and others, `licenses/mingw-w64-copyright.txt` |
| winpthreads, part of mingw-w64 | MIT and BSD-3-Clause, same file |
| libgcc | GPL-3.0 with the Runtime Library Exception, `licenses/gcc-copyright.txt` |

## Used, but not included

| What | For | Licence |
|---|---|---|
| ffmpeg and ffprobe, https://ffmpeg.org | reads the films; a separate program that the user installs | LGPL-2.1-or-later or GPL, depending on the build |
| OpenCL in the graphics driver | the graphics card's path | the driver maker's |
| GCC, mingw-w64, Python, make, zip | building | GPL and others; they put no conditions on the result beyond the tables above |
| Wine, PoCL, NumPy, SciPy | tests only | LGPL, MIT, BSD, BSD |

## What the licences ask for

This is a reading of the licence texts, not legal advice.

- **Kept private:** the GPL's duties start when copies are given to others, so a private repo that nobody else can open sets none of them off. The notices are kept here all the same.
- **When you give the program or the repo to anyone:**
  - Apache-2.0: keep the licence text and the NOTICE files, and say which files were changed. This file and `licenses/` do that.
  - MIT, ISC, BSD and ZPL: the notices have to go along with the program too. `release/make_release.py` puts this file, `LICENSE` and `licenses/` into both downloads.
  - GPL, for the chip image: offer its complete matching source. A link to the tag above may not be enough by itself, so keep a copy of that source.
- **Still open for a public release:** the chip image mixes GPL parts with Analogue's and Intel's own terms. openfpgaOS already gives it out that way, and its notice tells others to check first. Ask that project, or leave the three built files out and have users take them from openfpgaSDK.
