# PocketMatinee

![PocketMatinee](banner.png)

Plays your own films full screen on the Analogue Pocket, with chapters and a remembered place.

## Watch it

<a href="https://youtube.com/shorts/zhp1hILTZxk"><img src="short.jpg" alt="Watch the PocketMatinee Short on YouTube" width="270"></a>

[Watch the Short on YouTube](https://youtube.com/shorts/zhp1hILTZxk) (simulated footage)

## You need

- An Analogue Pocket (firmware 2.2 or newer) and an SD card with room for your films (about 1 GB for a long film).
- A Windows 10 or 11 PC.
- ffmpeg, a free program. The converter offers to install it if it's missing.
- Films you have the right to convert, as ordinary files. Copy-protected discs and downloads won't work, and this doesn't remove protection.

## Install

1. From the latest release, download `interface2037.PocketMatinee_….zip` and unzip it onto the root of the Pocket's SD card, letting folders merge.
2. Download `PocketMatineeConverter_….zip`, unzip it on your PC, and drag a film onto `PocketMatinee Converter.exe`.
3. Let it copy the film to the card, or copy what's in its `SD card` folder yourself.
4. On the Pocket: openFPGA, PocketMatinee, then pick a film.

**Windows may warn you** the first time you run the converter ("Windows protected your PC"), because the program isn't signed. Choose **More info**, then **Run anyway**. Only do that with a copy downloaded from this project's releases page.

## Controls

| Button | Does |
|---|---|
| A | pause and play |
| B or Start | chapters |
| Left, right | 10 seconds back or on |
| Up, down | 1 minute on or back |
| L, R | previous or next chapter |
| X while paused | numbers |

Your place is written to the card when you leave with **Quit** or switch off with the power button. To watch something else, quit and open it again.

## Limits

- The picture fills the screen, so the sides of a wide film are cut off.
- Sound is stereo, 48 kHz, stored without loss. Surround tracks are mixed to Dolby Pro Logic II. No subtitles, and one sound track. HDR films look pale.
- Sleep is not supported.
- Tested on one Pocket and one PC (NVIDIA RTX 4080). Other graphics cards are untested; the processor can do the work instead.
- The Analogizer settings come from openfpgaOS and have not been tested with this core.

## Licence and credits

Free to use; all rights reserved (see `LICENSE`, inside both downloads). Built on [openfpgaOS](https://github.com/openfpgaOS/openfpgaCore) by ThinkElastic. The chip image, system and loader are its unchanged files; their complete source is at tag [`openfpgaos-pocket-v1.1.0`](https://github.com/openfpgaOS/openfpgaCore/tree/openfpgaos-pocket-v1.1.0). Parts made by others are listed in `THIRD-PARTY.md`, with their licences.

This project is not affiliated with, endorsed or sponsored by Analogue. "Analogue" and "Analogue Pocket" are trademarks of Analogue Enterprises Ltd.

## Support

If this project is useful to you, you can support Interface 2037 on Buy Me a Coffee:
https://buymeacoffee.com/interface2037

Supporter donations help cover hardware, tools, and time for new releases and updates. Thank you!
