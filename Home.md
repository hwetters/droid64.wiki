# Welcome to the DroiD64 wiki!

## What DroiD64 can do

DroiD64 is a graphical file manager for D64, D67, D71, D80, D81, D82, D88, T64 and LNX files.
This is a file manager for disk-images suitable for the Commodore 64 and others. These disk-images are usually stored as .D64 files having a size of 174848 bytes. The idea with DroiD64 is to make life easier for Commodore 64 fans, especially for those using Mac and Linux systems as there are tools available for Windows anyway.

Supported image file formats:
- D64 - C1541
- D67 - C2040
- D71 - C1571
- D80 - C8050
- D81 - C1581
- D82 - C8250
- D88 - C8280
- D90 - D9060/D9090 hard drive
- T64 - C1530
- CP/M read only on D64, D71 and D81
- All formats above as gzipped
- Zip files
- LNX

## Features
![image](https://github.com/hwetters/droid64/assets/39957566/33c7047f-803a-4f75-b0f3-d9cfa11bf89e)



### Disk operations

- New disk
- Open disk
- Show BAM of disk
- Rename disk
- Show hexdump of disk block
- Print hexdump of disk block
- Validate disk image
- Make partition (D81 only)

### File operations

-  Insert PRG file into disk
- Extract PRG file from disk
- Rename file on disk
- Copy PRG file to another disk
- View and print hexdump of files
- View and print Koala Paint pictures
- View and print BASIC programs

### Other features

- Use MySQL or PostgreSQL database for making D64 images searchable
- Interaction with other programs (for example: cbm4linux and Vice)
- Reorder and sort files on disk image
- Browse local file system

## What it can't do

DroiD64 cannot transfer disk images to real floppy hardware.
There are other programs for that purpose like StarCommander and [OpenCBM](http://spiro.trikaliotis.net/opencbm). DroiD64 can to some extent use these and other command line tools. If there was a GPL java API for the ZoomFloppy I might actually consider making DroiD64 support ZoomFloppy.

## System requirements

Java 11 runtime or newer. Download OpenJDK at http://adoptopenjdk.net/ or download Oracle's Java runtime environments at http://java.oracle.com/.

DroiD64 is mainly developed and tested with Java 17 on Linux, but has also been tested successfully with several other versions and platforms.
Older versions of DroiD64 may work with older Java runtimes. Java 8 has reached end of life, therefore [DroiD64 version 0.17b](https://sourceforge.net/projects/droid64/files/droiD64/0.17b/) is the last version to work with a Java 8 runtime. DroiD64 0.5 and later require Java 11 or later.

As DroiD64 is written in Java, it should run on every platform Java runs on (for example Linux, MacOS X, OS/2, Unix, VMS and Windows) :)

## Working with DroiD64

Things to keep in mind

**Important**: Please keep in mind that this program is still in testing phase.
Please work with backups of your files and please send feedback if something go wrong.

If you have any odd Commodore hardware which is not really supported by DroiD64 even though it seems possible.
Please, contact me and I will see what can be done.

### Recommended third party software

- [Vice](http://vice-emu.sourceforge.net/)
The Commodore 64 emulator. There are other emulators than Vice, but this is the one I use, and many of the other emulators are based on Vice code. See the built in manual for information about plugins to autostart Vice directly from DroiD64.
- [OpenCBM](https://sourceforge.net/projects/opencbm/)
Kernel driver providing support for serial Commodore devices connected to the PC's parallel port with a XM1541 or XA1541 cable or the [ZoomFloppy](http://store.go4retro.com/zoomfloppy/). See the built in manual for information about plugins using OpenCBM directly within DroiD64.

## Copyright

This program is free software; you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation; either version 2 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
See the GNU General Public License for more details.
