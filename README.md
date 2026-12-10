# Ferrite Studio

**[Windows x64 ZIP](https://github.com/JavaPerformance/ferrite-releases/releases/download/v1.0.0-rc.3/Ferrite-Windows-x86_64.zip)** · **[Mac – Apple silicon ZIP](https://github.com/JavaPerformance/ferrite-releases/releases/download/v1.0.0-rc.3/Ferrite-macOS-arm64.zip)** · **[Mac – Intel ZIP](https://github.com/JavaPerformance/ferrite-releases/releases/download/v1.0.0-rc.3/Ferrite-macOS-x86_64.zip)** · **[Linux x86-64 tar.gz](https://github.com/JavaPerformance/ferrite-releases/releases/download/v1.0.0-rc.3/Ferrite-Linux-x86_64.tar.gz)**

The links above go live when **1.0.0-rc.3** is published. [All releases and checksums](https://github.com/JavaPerformance/ferrite-releases/releases)

Boot a ZX Spectrum, write a game in BASIC, C or Z80 assembly, and step through it in the debugger. Ferrite includes a C compiler for the Z80 and a Game Kit for all three languages. Across 24 typed BASIC benchmarks on the emulated 48K, Ferrite BASIC’s generated code ran **3.67× as fast as Boriel zxbc** (geometric mean, zxbc 1.19.0 at `-O2`).

[![A freshly booted ZX Spectrum 128K in Ferrite Studio, with the Sinclair ROM menu and live Z80 disassembly](docs/screenshots/studio-startup.png)](docs/screenshots/studio-startup.png)

*The 128K after power-on. The debugger shows the ROM instructions running while the machine waits for a menu selection.*

## Getting started

Extract the whole archive. On Windows, open `ferrite.exe`. On macOS, open `Ferrite.app`. On Linux, run `./ferrite`. The package includes the compiler, Game Kit, twenty editable games and offline guides for Studio, C, BASIC and the Kit.

To play a tape or snapshot, choose **File → Open**. To build your first game, copy the packaged `games` folder somewhere writable. In Studio, choose **File → Open project…**, select `games/anthology/wick-and-wicker/ferrite-game.toml` in your copy, then choose **Build & Run**. Click the Spectrum picture and press **Space** to start.

## Inside the Studio

**Code and play.** Cinder Convoy runs on the emulated 48K while its C source is open in the editor. The project tree on the left also contains the assembly routines used by the game.

[![Ferrite’s project tree, Cinder Convoy running on the 48K, and its C source open side by side](docs/screenshots/cinder-convoy-studio.png)](docs/screenshots/cinder-convoy-studio.png)

**Game Library.** Browse a folder of tapes and snapshots by their Spectrum screens. Select a title to play it.

[![Eight games in the Library grid, including Cogwhistle’s isometric room and Tideway’s road](docs/screenshots/game-library.png)](docs/screenshots/game-library.png)

**Graphics.** Place platforms, ladders and hazards in a tile map, then try the room on the Spectrum.

[![The Rooms tile editor and Spectrum preview show the same brick hall, ladder and platforms](docs/screenshots/graphics-rooms.png)](docs/screenshots/graphics-rooms.png)

**Music.** Play a tracker pattern and inspect the three AY voices, frequency spectrum and spectrogram.

[![A piano keyboard above the three AY waveforms, frequency spectrum and spectrogram in Music Studio](docs/screenshots/music-scopes.png)](docs/screenshots/music-scopes.png)
