# Neo Geo MVS Multi-Slot for MiSTer FPGA

**Version 0.1 — Developed by Mungrin**

This modified Neo Geo core brings the authentic multi-slot MVS arcade experience to MiSTer FPGA, allowing users to load up to four games into memory and seamlessly switch between them without manually reloading ROMs, just like an original Neo Geo MVS arcade cabinet.

## Features

- Up to four selectable cartridge slots.
- Five configurable SDRAM memory layouts.
- Fast, arcade-style game switching.
- Automatic skipping of empty cartridge slots.
- Automatic skipping of games that exceed their allocated slot capacity.
- Customizable game selection button.
- Designed for 128 MB SDRAM.
- Full Neo Geo cartridge game compatibility based on developer testing.

## Installation

1. Download the RBF file from the Releases section.
2. Copy it into the `_Console` folder on your MiSTer.
3. Launch the core.

## Memory Layouts

The core features five selectable memory layouts, allowing users to accommodate different combinations of small, medium and large Neo Geo games.

All memory allocations are in MB.

| Layout | Slot 1 | Slot 2 | Slot 3 | Slot 4 |
|---|---:|---:|---:|---:|
| 1 | 32 | 32 | 32 | 32 |
| 2 | 64 | 32 | 16 | 16 |
| 3 | 96 | 16 | 8 | 8 |
| 4 | 56 | 56 | 8 | 8 |
| 5 | 40 | 40 | 40 | 8 |

Each layout utilizes 128 MB of SDRAM.

All Neo Geo cartridge games can be played by selecting an appropriate memory layout. However, not every combination of four games will fit simultaneously. Larger games require slots with greater memory capacity.

**IMPORTANT:** Changing the memory layout automatically clears previously loaded cartridge slots. No reboot or reset is required, but games must be reloaded.

## Loading Games

1. Open the MiSTer core menu.
2. Select your preferred **Memory Layout**.
3. Set **Cartridge Load Slot** to Slot 1.
4. Select **Load ROM** and choose your game.
5. Change Cartridge Load Slot to Slot 2 and load another game.
6. Repeat for Slots 3 and 4 as desired.

Make sure each game fits within the memory allocated to its respective cartridge slot.

You do not need to populate all four slots to use the multi-slot functionality.

## Switching Games

Open the MiSTer controller configuration and assign the **Select Game** function to any button of your choice.

Pressing this button cycles through successfully loaded cartridges, automatically skipping empty slots and games that exceed their allocated memory capacity.

This recreates the game-selection experience of an original multi-slot Neo Geo MVS arcade cabinet.

## Recommended BIOS

For the best multi-slot experience, **UniBIOS is strongly recommended**.

The original Neo Geo BIOS displays a green startup screen that introduces a delay when switching between games.

For faster and more seamless game switching:

1. Use UniBIOS.
2. Hold the A, B and C buttons simultaneously during ROM startup to enter the UniBIOS configuration menu.
3. Disable the splash screen.

This provides a faster, more authentic arcade-style game-switching experience.

## Game Compatibility

All Neo Geo cartridge games have been tested by the developer.

The primary limitation is available SDRAM capacity and the combination of games loaded simultaneously, rather than individual game compatibility.

Choose the memory layout that best accommodates your preferred combination of games.

## Development Status

Version 0.1 is the initial public release of the Neo Geo MVS Multi-Slot core.

All other standard Neo Geo core settings remain unchanged. Further improvements may be introduced in future releases.

## Credits

Multi-slot modifications developed by Mungrin.

Special thanks to the original Neo Geo MiSTer core developers and the MiSTer FPGA community for making this project possible.

---

## Original Neo Geo Core Documentation


# [SNK Neo Geo](https://en.wikipedia.org/wiki/Neo_Geo_(system)) for [MiSTer Platform](https://github.com/MiSTer-devel/Main_MiSTer/wiki) 

This is an FPGA implementation of the NEO GEO/MVS system by [Furrtek](https://www.patreon.com/furrtek/posts)

## Features
* Supports memory card saving
* MVS, AES, and CD system support
* Compatible with Darksoft ROM sets using provided XML
* Compatible with decrypted MAME ROM sets using your own XML
* Compatible with decrypted .neo ROM sets
* Compatible with gog.com ROMs using provided XML
* Support for Universe BIOS

Note: This core does not support encrypted ROMs. Make sure the ROM has no encrypted parts before using. MAME ROM pack includes many encrypted ROMs so it's not recommended for inexperienced users. Using the .neo conversion tool with a MAME ROM set will result in some ROMs still being encrypted. There is an alternate .neo conversion tool for the Darksoft ROM set that will give you a fully decrypted set.

* [MAME to .neo conversion tool (by Matt Greer)](https://github.com/city41/neosdconv)
* [MAME to .neo conversion tool (by Rupert Carmichael)](https://github.com/carmiker/neoconv)
* [Darksoft to .neo conversion tool](https://gitlab.com/loic.petit/darksoft-to-neosd/)

## Installation
Copy the NeoGeo_\*.rbf file to the 'Console' or 'Arcade' folder (your choice) on the SD card. ROMs should go in the 'games\NeoGeo' folder. For ease of use, it is strongly suggested that people use the Darksoft ROM pack. These can be either zipped or unzipped with minimal loading speed difference. Several things must be observed:
* When using an unzipped Darksoft ROM set, each game's ROM files must be in their own folder and the folders containing the ROM sets must be named to match the XML (MAME standard names)
* ROMs can be placed inside sub-folders for organization
* Zipped ROMs must **not** contain folders.

In addition, several bios files must be placed in the 'games\NeoGeo' folder for the core to function properly:
* 000-lo.lo
* sfix.sfix
* sp-s2.sp1 (MVS)
* neo-epo.sp1 (AES)
* uni-bios.rom

These bios files must be placed in the 'games\NeoGeo-CD' folder:
*	top-sp1.bin (CD)
*	neocd.bin (CDZ)
*	uni-bioscd.rom (CD and CDZ)

Sometimes these files may be named slightly different depending on where they are obtained, but they must be renamed to match the filenames above to work with MiSTer. You may choose between using the original system BIOS (sp-s2.sp1/neo-epo.sp1) or UniBios (uni-bios.rom). Using UniBios is recommended, and can be obtained [here](http://unibios.free.fr/).

Lastly, **romsets.xml** from the release folder must also be placed in the directory. The provided XML is for Darksoft ROMs only, you must make your own for MAME ROMs. This file describes to the core where the ROM sets are located and how to load them. **gog-romsets.xml** can be used (renamed to **romsets.xml**) for games purchased from gog.com (which also include all the needed bios files), see comments in gog-romsets.xml .

## Saving and Loading
In AES mode, all saves are to the memory card only. In MVS mode, some games and UniBios save their settings to a special area of battery backed ram built into the system, while game data can still be saved to a memory card.

## RAM and Game Sizes
Neo Geo uses very large ROMs. About 84% of the library will fit onto a 32 megabyte SDRAM module. Another 12% will fit onto a 64 megabyte SDRAM module. The remaining 8 games require a 128 megabyte module. For more information about which games can be loaded with which sized RAM, open romsets.xml in your favorite text editor or github. The games are organized by size.
