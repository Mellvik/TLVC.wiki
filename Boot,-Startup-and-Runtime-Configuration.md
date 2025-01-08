# Boot

It's an exciting moment. The system is ready to boot - maybe for the first time. From floppy most likely - as described in the [Configure and Build TLVC](https://github.com/Mellvik/TLVC/wiki/Configure-and-Build-TLVC) wiki page.

At this point, getting anything at all on the screen is a major milestone. The boot process goes like this:
1. System power-on or reset will eventually attempt to load the boot sector from the device specified in your BIOS configuration. Or - if the system is old - it will try floppy A first, then the hard disk known as 'C'. 
2. The boot-loader assumes a PC-compatible BIOS is available to access the boot device, and calls the BIOS to read the root directory to find the kernel, a file named 'linux'.
3. If found, the 'linux' file is read and dots printed on the screen, one per block. Anything other than dots means trouble, but not necessarily serious trouble. More about that later.
4. If the kernel load succeeds, the boot program will jump to it and the kernel will start initializing itself and the system, while printing informational messages to the console. These messages are important: Not only do they tell you what's working, they also provide valuable information about why if something fails. 
5. If everything goes well (you may have to make adjustments to the configuration before you get to this point), you'll end up with a `login: ` prompt, which is another milestone.

## The primary bootloader


## Secondary boot

## Boot errors

# Kernel startup

[TBD]

## Runtime Configuration: Understanding and using `bootopts`

