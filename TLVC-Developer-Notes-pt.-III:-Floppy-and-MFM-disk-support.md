_[By Helge Skrivervik/@mellvik 2023]_

# The Direct Floppy Driver
 
The direct floppy driver in TLVC was originally written by Linux Torvalds in the early 90s. If that sounds like a good thing, it's not. The only good thing about it is that it's old - like the machines TLVC is targeted to. 

It's a complicates story to say the least. Created with the best of intentions, and at times quite forward looking in the sense that it includes all kinds of bells and whistles to make it fit into a larger system later. Unfortunately, that 'larger system' is a 32 bit system. Early 90s means that the 386 was out, with virtual memory and large address space, like many other processors had had for many years at that time.

All good except that TLVC is a 16 bit IA16 (8086 architecture) based system, and every codeline counts - for space and speed. 

Also, the driver - as it came to TLVC via ELKS - had not been compiled for aeons and depended on mechanisms and features not only deprecated but sometimes deleted decennia ago. Further, it had been fixed and updated by a number of people during the early 90s which probably made it work at the time, but created classic spaghetti code. It's (or was) a complicated piece of code. Plenty of operations were repeated (routines called) from many places for the same reason doing the same thing, creating the opposite of what was intended: A slow driver.

That said, things aren't all bad. The floppy driver is possibly the ultimate example of event-driven programming, long before the concept was even considered and the term coined. It's unique in the sense that there is nothing like it - for the simple reason that the floppy - any floppy - is VERY slow compared to just about any other component in even the oldest of PCs. It's also a complicated device to deal with: Motor startup delays, head load/unload delays, seek delays, rotational delays etc. A driver cannot wait for those or the system becomes unbearably slow. [Side note: This is what OSes using the BIOS interface for floppy IO do - they wait ...]

So most functions in the driver are asynchronous: They kick off an action and exit, leaving the next step to be triggered by either a timer or an interrupt. For example, when the driver initiates a read or write operation, it prepares the FDC (controller chip) and the DMA controller, preps the interrupt handler and exits. Then, when the operation is complete, the FDC will field an interrupt and the selected handler will be called to take the next step. 

In other cases, like turning the spindle motor on or off, the driver initiates the action, sets a timer for the expected number of milliseconds and exits. Then the timer expires and the OS calls the callback handler to continue. In the meanwhile the OS has had complete control to do all kinds of other stuff.

## Floppy types and autoprobe
If the system class is AT+ and has a CMOS holding the type of floppy drive(s) installed, that's what the driver is using. The CMOS drive type codes are defined like this:
```
#define CMOS_360k   1
#define CMOS_1200k  2
#define CMOS_720k   3
#define CMOS_1400k  4
#define CMOS_2880k  5
```
Implicitly, the former two are 5.25in drives, the rest are 3.5in. The 2880k type is not supported by TLVC (code disabled) because such drives are extremely rare. If needed, like in an emulator, the code may easily be reactivated.

Some floppy drive types can handle several floppy densities and the driver will probe to find which one matched the currently inserted floppy disk. The probe mechanism has been through may generations of refinement over the years, the current one (2025) seems very reliable yet simple, and goes like this:
```
/* floppy probes to try per CMOS floppy type */
static unsigned char p360k[] =  { FT_360k_PC, FT_360k_PC, 0 };  /* DO NOT change */
static unsigned char p1200k[] = { FT_1200k,   FT_360k_AT, 0 };
static unsigned char p720k[] =  { FT_720k,    FT_720k,    0 };
static unsigned char p1440k[] = { FT_1440k,   FT_720k,    0 };  /* add 2880 here if needed */
```
If the primary type fails 3 times with a 'sector not found' error, the next is tried. Currently there are only two per drive type as the table above indicates. If neither type succeeds, the probe gives up and reports the error to the console.

If probing for some reason doesn't work right, there is a way to force the density using the minor device number. The 'basic' floppy devices are `/dev/df0` and `/dev/df1`, major device 2, minor devices 0 and 1 respectively:
```
tlvc15# ls -l /dev/df*
brw-r--r--  1 root     root       2,   0  Jan 12  2025 df0
brw-r--r--  1 root     root       2,   1  Jan 12  2025 df1
tlvc15#
```
Leaving the two rightmost bits of the minor device untouched, adding an index from the following table will force the type:
```
#define FT_360k_PC  1           /* 360kB PC diskettes */
#define FT_1200k    2           /* 1.2 MB AT-diskettes */
#define FT_720k     3           /* 3.5" 720kB diskette */
#define FT_360k_AT  4           /* 360kB in 1.2MB drive */
#define FT_720k_AT  5           /* 720kB in 1.44MB drive */
#define FT_1440k    6           /* 3.5" 1.44MB diskette */
```
This means that minor 0x10 is device 0, density 4 = FT_360k_AT (0x0|(0x4<<2)), minor 0x15 is device 1, type 5 = FT_720k_AT (0x01|(0x5<<2)). 

This is all good, but it doesn't work for XT class systems because they don't have a CMOS to store floppy types and there is no way to reliably probe XT class floppies because there is only one density (note that the very early 320k type is not supported). Not a problem since all systems from that time had 5.25in/360k drives as it was the only game in town. That was then. With the newer 3.5in drives came the 720k format which technically is identical to the 260k format except the number of tracks has doubled. Theoretically it should be possible to send a seek command to a track above 40 to figure out the type, but a seek command does not report errors, just 'seek complete'. The error will only be detected when there is a read or write operation, which would complicate the probe mechanism dramatically.

The much simpler solution is to take advantage of the fact that TLVC has a flexible runtime configuration mechanism via the `bootopts` file, and add a new setting `xtflpy=` which does for XTs what the CMOS does for ATs. `xtflpy=3,1` mans that floppy A is a 720k drive, floppy B is a 360k drive. Which is a very practical setup: Using a 720k drive (any 1.44MB 3.5in drive will work) for boot and root makes a decent (workable) system in terms of capacity. If there is no `xtflpy=` setting in `bootopts`, the driver assumes 2 360k 5.25in drives. Notice that using `xtflpy=`, the number of drives is implicitly set. Leaving out the second number or setting it to 0 means there is no floppy B.

## Floppy Performance - the gory details

TBD

## The `fdtest` tool

TBD

# The MFM (xd) Driver

TBD