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

# Runtime Configuration: Understanding and using `bootopts`

There are two main mechanisms available to configure a TLVC system. The first - and most basic - is `menuconfig`, the configuration system that uses the `make` command to build compile time parameters for the system. `menuconfig` not only configures system/kernel settings and which modules/drivers etc to include or exclude, it also defines the environment, the boot disks, which applications to include and more. Check out the [Configure and Build TLVC](https://github.com/Mellvik/TLVC/wiki/Configure-and-Build-TLVC) Wiki for more on `menuconfig`.

The second mechanism is the `/bootopts` file, the kernel boot-time configuration text-file containing settings that defines the runtime system. While a TLVC system may be built without `bootopts`-support or the `bootopts`-file may be missing, it is almost unthinkable not having this extremely convenient tool available. As the number of settings have increased over the years, the more indispensable the file has become.

### Syntax

The `/bootopts` file may be up to 1023 bytes in size and MUST start with the two characters '##'. If larger - or starting with something else - the file will be ignored, and a message to that effect will be displayed. That message however, is likely to scroll off the screen (unless the system has been `menuconfig`ured to use serial console). So, if the system seems to be ignoring the file, pay close attention to the boot messages on the console (or film them so you can scroll back). 

[Practical hint] A safe 'trick' to make a missing `bootopts`-file easy to detect is to make sure a `HOSTNAME=` statement is part of the file. The hostname, when set, will be part of the shell prompt in the running system (as in `tlvc15# `). If it's missing (the shell prompt is just a hash character `#`), then something is wrong and `bootopts` did not get read. Check the size of the file, and whether the mandatory lead-in characters were accidentally deleted.

The `bootopts`-file has 3 types of settings: Regular parameters, environment settings and `init`-arguments. The regular parameters have the form name=value[,value…], like `root=dhda1` or `comirq=4,3,7,10`.  Environment settings look mostly the same but by convention, most of them have uppercase names - like the `HOSTNAME=` setting just mentioned, or `LOCALIP=10.0.2.15`. 'Mostly' because there are exceptions both ways: `net=ne0` and `sync=30` are both environment settings, an efficient way to pass settings from `bootopts` to the runtime system (which means `/bin/init`). And - in the opposite direction so to speak, there is `TZ=`, which is a regular parameter, not an environment setting. You will recognize the environment settings from `bootopts` by issuing the `printenv` command to the singleuser shell:
```
# printenv
HOSTNAME=tlvc15
QEMU=1
LOCALIP=10.0.2.15
net=ne0
PATH=/bin
sync=30
GATEWAY=10.0.2.1
HISTPAGE=20
TZ=GMT0
HISTORY=30
# 
```
There is a meaning to this 'mess': While the lowercase environment settings (like `net=ne0`) are passed to the first process to run on the system after boot, usually `/bin/init`, in some cases `/bin/sh` or `/bin/sash`, they are not passed on in a multiuser setting. The uppercase settings on the other hand, are passed on. This distinction provides a very flexible means for the developer and user to customize the system in a lot of ways without having to make low level changes.

Finally, there is the `#`-character: Like on most Linux and Unix systems, the hash starts a comment which extends to the end of the line.

The available `bootopts` settings are described in detail below (check out the example file towards the bottom). Because there are so many, they've been roughly grouped by functionality which hopefully will make it easier to find what you're looking for. Keep in mind that while the default `bootopts` file that comes with the system provides many examples, space is limited: Not all of them fit in, and their formats may not be obvious. Thus this rather elaborate document.

### Kernel tuning
**`debug=0`** If debug has been enabled for any of the subsystems in the kernel (see `include/linuxmt/debug.h`), this value determines the level of verbosity for the output. Zero means 'turn off'. This mechanism obviously depends on the programmer to actually use the prototypes defined for its use. The number may be anything, but above 5 is rarely meaningful. Details in the Kernel Debugging Wiki.

**`sync=20`** Tells the kernel to sync dirty buffers to disk/floppy with this interval (in seconds). 15-30 is reasonable. If not present, there will be no syncing, which is risky and will lead to data loss if the system crashes. If the system has a large number of xms buffers, syncing may cause noticeable 'lagging' at times. This is an environment setting picked up by the `/bin/init` command, which is taking care of the actual syncing. Check the [TLVC Memory and Buffer subsystem](https://github.com/Mellvik/TLVC/wiki/TLVC-Memory-and-Buffer-subsystem) for details.

**`cache=8`** Sets the size (in k bytes) of the level 1 (L1) buffer cache. The default is 8, numbers between 6 and 12 are reasonable. If the system  has no L2 buffers (see below), a higher number (12-20) is advisable to get reasonable performance. Space for the cache is allocated from the kernel heap. The system will not work without a L1 cache. Refer to the [TLVC Memory and Buffer subsystem](https://github.com/Mellvik/TLVC/wiki/TLVC-Memory-and-Buffer-subsystem) Wiki for details.

**`bufs=40`** If the system is configured to use external buffers, this parameter sets the number of second level (L2) buffers for the system (a buffer is always 1k in size). Buffer space is allocated outside the kernel data segment and up to 64 buffers may be allocated. 32 to 64 are reasonable values given enough memory. Note that if the system is configured for - and is capable of - xms-buffers and the `xmsbufs=` parameter is >0, the `bufs=` setting will be ignored. Values lower than 4 are unsmart and may lead to 'thrashing'. Zero is not allowed. If set to zero, the system default (from `menuconfig`) will be used. More info in the [TLVC Memory and Buffer subsystem](https://github.com/Mellvik/TLVC/wiki/TLVC-Memory-and-Buffer-subsystem) Wiki.

**`tasks=16`** Tasks (or 'processes') in TLVC are managed by the kernel via a 'task structure array' which occupies a significant 822 bytes per task, and thus represent a significant 'static' memory 'load'. This parameter tells the kernel how many such entries to allocate at startup time, which becomes the max number of processes the system can run at any one time. The smallest possible number is 3, and requires that the systems boots into a shell /single user) instead of starting `/bin/init`(see the `init` parameter below). The max number is currently 20. The default is 16. Note that there is no sanity check on the value, setting a wild number (i.e. <3, >20) will wither prevent the system from booting or make it unstable.

**`files=64`** Sets the number of files that may be open concurrently on the system. The default is 64, which is reasonable if the number of tasks is 16. A task needs at least 3 open files to run, adding 1 per task delivers this number: Too small for some applications, too large for others - which averages out reasonably. 

**`inodes=96`** The size of the kernel inode-table, the number of inodes that may be active on the system at any time. In addition to an inode-entry per open file, the inode table also holds inodes for every open directory, device and mount, thus the extra capacity compared to the open-file table. Refer to the Developer Notes on the Minix File system (TBD) for details.

**`heap=32`** By default the kernel data segment is always extended to its max size, 64k bytes (refer to the [TLVC Memory and Buffer Subsystem](https://github.com/Mellvik/TLVC/wiki/TLVC-Memory-and-Buffer-subsystem) Wiki for details). The data segment has 3 parts: kernel initialized data ('kernel data'), uninitialized data ('kernel bss') and the kernel heap. The former two have fixed sizes set when the kernel is compiled and linked. The kernel heap normally takes the rest of the segment: 64k minus the sum of kerne data and kernel bss. If this is not desirable, the 'heap=' parameter may be used to reduce the size of the heap appropriately. Use the kernel boot messages and the actual heap usage (using the `meminfo` tool) to tune the heap setting. Beware that a too low value will cause system startup to fail.

**`memsize=512`** Sets the size of conventional memory on the system. While normally set correctly by querying the BIOS at startup time, there are cases when the BIOS value may be wrong or the size needs to be adjusted for debugging. 

**`xmsbufs=1250`** Set the number of xms-buffers on the system. Reasonable values are 100-2975. Read about xms-buffers in the [TLVC Memory and Buffer Subsystem](https://github.com/Mellvik/TLVC/wiki/TLVC-Memory-and-Buffer-subsystem) Wiki.

**`strace`** Enables process stack tracing if compiled into the system. Refer to the TLVC Kernel Debugging Wiki for details.

**`kstack`** Enables kernel stack tracing if compiled into the system. Read more in the TLVC Kernel Debugging  wiki.

### Block IO
**`hdparms=306,4,17,128,614,4,17,-1`** Defines the CHSW values for the first 2 IDE or MFM drives on the system. CHSW = Cylinders, Heads, Sectors, Write-precomp. Write-precomp is relevant only for the older of MFM drives. While IDE/ATA drives have CHS values that will be read from the drives during boot, these may not always be what you want (refer to the [TLVC Developer Notes pt. I](https://github.com/Mellvik/TLVC/wiki/TLVC-Developer-Notes-pt.-I-%E2%80%90-Hard-Disks:-IDE,-CHS,-XT%E2%80%90IDE-and-more) for lots of details). For MFM (the XD driver, XT class systems only) this setting is required unless the drive is a standard 10MB PC/XT drive (306/4/17/128 parameters). 

**`fdcache=5`** Sets the size of the floppy disk sector cache and requires that memory for the cache has been allocated in the kernel configuration (the default config reserves 7k bytes for this purpose). This cache is useful for slow systems (286 and down) only, and is automatically turned off for faster systems (386+). Check the [TLVC Developer notes pt. III](https://github.com/Mellvik/TLVC/wiki/TLVC-Developer-Notes-pt.-III:-Floppy-and-MFM-disk-support) for details. 

**`xtide=0x300,5,1,0x320,0,0`** This setting is required if running IDE hard disks via an XT-IDE or XT-CF card, and tells the standard IDE driver to behave in certain ways depending on the configuration. Two controllers (with up to 2 drives each) may be configured via this setting. The parameters are 'IOport (hex), IRQ (decimal), flags'. Fields may be empty or missing: `xtide=0x300,5,1,,,` and `xtide=0x300,3,2`are both valid. The 'flags' field is important: 0 means 'standard XT-IDE, 1 means XT-CF Lite, 2 means XT-IDE HighSpeed PIO. Refer to the detail rundown in Developer Notes pt. I.

**`xtflpy=3,1`** Applies only to XT class systems that don't have NVRAM/CMOS for system parameter storage. Only useful if the system has floppy drive(s) different from the default 360k 5.25in drives. The numbers have the same meaning as on newer (AT+) systems with CMOS, '3' in the example meaning 720k/3.5in drive.

### Networking
**`net=wd0`** If present, tells the system to start networking automatically at boot time, and defines the default interface for the `net` command to use.

**`netbufs=0,0`** Currently applies to the `ne0` interface only and specifies the number of receive and transmit buffers (respectively) to allocate. The feature is considered experimental and does not currently have significant performance effect unless the system is very heavily loaded. Reasonable settings are 2,0 or 2,2. 2,0 is the default, set in tlvc/arch/i86/driver/net/netbuf.h`. Refer to the [TLVC Developer Notes pt. II: Networking](https://github.com/Mellvik/TLVC/wiki/TLVC-Developer-Notes-pt.-II:-Networking) section for details. Also, there is a section devoted to this option in particular in the Wiki document [TLVC Networking Guide](https://github.com/Mellvik/TLVC/wiki/TLVC-Networking-Guide).

**`ne0=`, `wd0=`, `ee0=` , `3c0=` , `le0= `** These are settings for each individual network interface type. Remember that the system supports only one active network interface at any time. You may, however, install many physical NICs in the system as long as they con't 'collide' in terms of port addresses. 

With several NICs installed (and initialized correctly during startup, check the boot messages on the console), you can switch between them on a running system using the `net stop` and `net start` command. The parameters for all NICs are IRQ (decimal), base IO port (hex), shared memory address (hex), flags (hex), like `wd0=11,0x320,0xCC00,0x80`. 

Some interfaces does not have shared memory and that field is ignored. Again refer to the TLVC Developer Notes Wiki for details. A physically installed interface may be disabled by setting the port address to 0.

### System environment variables
**`net=`** See networking above

**`LOCALIP=`** Set the system's IP address. DHCP is not implemented.

**`GATEWAY=`** Set the system's default router address.

**`HOSTNAME=`** Set the system's hostname. Should match `/etc/hosts`.

### `/bin/init` parameters
These are command line parameters to the `/bin/init` program, normally the first program started by the kernel when the startup process has completed (unless overridden by the `init=` parameter, see below).

**`n`** - Don't run the `/etc/rc.sys` script, which means no automatic network startup and not auto-mounting of extra file systems (in addition to root).

**`3`** (runlevel) - This is the runlevel `init` uses when parsing the `/etc/inittab` table. Introduced in Unix System III, `inittab` provides an easy way to switch between runtime settings, typically singleuser and multiuser. Read the comments at the top of `/etc/inittab` for details about the 1-6 levels available. The default is 1.

### boot/startup parameters
**`root=`** This option is extremely useful during development, in particular storage driver development. It allows for the root device to be different from the boot device. For example, you may be booting off of a floppy drive (`/dev/df0`) and mount root on `/dev/df1` by setting `root=df1`. This is particularly valuable since `df1` is not bootable. Likewise you may boot from hard disk, say `/dev/dhds` and mount root from `/dev/dhdc3`. And so on.

**`ro`** Mount the root filesystem ReadOnly.

**`rw`** Mount the root filesystem ReadWrite, This is the default.

**`TZ=`** Set the timezone for this machine. The default is GMT, which is the CMOS clock setting unless configured otherwise via `menuconfig`.

**`console=tty1`** Use this to redirect the system console to a device different from the default PC screen/keyboard (may also be redirected via `menuconfig`). The syntax is `console=ttyS0,57600` - 'device, speed'. `tty2,0` is a valid choice and will redirect the console output to the second virtual screen on the PC (ALT-2). The default is `tty1`.

**`comirq=4,3,,`** Sets the IRQ lines to use with the serial lines, match match the hardware settings. The default is `4,3,5,7`. Be aware the IRQ 5 does not work (is not generally available) on many newer systems. `comirq=,,7,10` works well if you have 4 ports and configure them correspondingly.

**`init=/bin/init`** Allows the system to boot into a different program than `/bin/init` which is the default. Using `init=/bin/sh` og `init=/bin/sash` are viable choices for a single user system with severe memory constraints. `/bin/sash` is the 'standalone shell', which is significantly smaller than the regular shell, and functionally constrained, but very fast.

Below is a typical (the current default) `bootopts` file.

```
## boot options max 1023 bytes, see wiki for details
console=ttyS0,57600 3	# serial console and init-level (3)
debug=0
net=ne0 		# start netw on boot w/this interface
#root=df0
#TZ=MDT7
LOCALIP=10.0.2.15
GATEWAY=10.0.2.1
HOSTNAME=tlvc15
ne0=12,0x300,,0x80
wd0=2,0x280,0xCC00,0x80
#3c0=11,0x330,,0x80
ee0=11,0x360,,0x80
comirq=,,7,10		# IRQ for com ports, up to 4
#cache=6			# L1 cache
#bufs=40			# L2 buffers
xmsbufs=0		# if supported
tasks=6 bufs=2 cache=12 files=20 inodes=24 n
#files=64 inodes=96
hdparms=306,4,17,128,614,4,17,-1 # CHSW values for 2 drives, overrides CMOS and drive values
netbufs=2,0	# netw buffers, recv/trans, ne2k only
#tasks=14	# max tasks, default 16, max 20
sync=30		# autosync secs
#xtflpy=3,1	# meaningful for XT systems w/720k drive(s) (type3)
fdcache=5	# floppy sector cache, for slow systems <= 286
#xtide=0x300,,,,, # Set addr, IRQ, flgs for 2 XT-IDE controllers
#init=/bin/init 3 n	# multiuser serial no /etc/rc.sys
#init=/bin/sh		# singleuser shell
```
