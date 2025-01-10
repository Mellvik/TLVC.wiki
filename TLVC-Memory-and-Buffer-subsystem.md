_By Helge Skrivervik/@mellvik, January 2025_

# Memory Structure - a detailed look

This Wiki discusses how TLVC uses memory, how the IO buffer system works and the tools you have at hand to view and tune this precious system resource. Since you're reading this, you know a thing or two about PC memory already, so we'll skip the intro and dive right into it.

Bird's-eye view: TLVC knows about two 'types' of memory (RAM): Conventional memory and XMS. Conventional stretches from address zero to 640k, XMS from 1M and up. XMS is used for disk buffers only - on some 286 and most 386+ systems - if enabled in the kernel configuration. More about this in the buffer system section below. 

The area between 640K and 1M 'belongs' to the hardware installed on the system and may be partly empty. BIOS code, buffers, memory mapped devices and more, usually residing on expansion boards, are used by device drivers when necessary and are outside the scope of this post. UMB, Upper Memory Blocks, RAM occupying available space in this region is not supported by TLVC.

Note about XMS: If the system hangs after boot, before mounting the root file system, disable XMS and retry. XMS may be disabled even if configured, by setting the `xmsbuf=` to zero. This however, does not mean that the two settings do exactly the same thing. More about this in the XMS buffers section below.

To TLVC, conventional memory has 3 distinct parts: System memory, kernel memory and main memory, sometimes called application memory. Simple and straightforward - so far.

- *System memory*, also known as 'low memory' because that's what it is, holds interrupt vectors for the OS, some data-structures for the BIOS (aka BDA) and some special buffers. Since TLVC doesn't use the BIOS for anything, the BDA is unimportant, but kept for compatibility (and because it's small) - and for configurations which uses BIOS block IO.

- *Kernel memory* is just that, kernel code, data, buffers, size depending on the compile time configuration, runtime configuration (`bootopts`) and buffer allocations. This includes so-called 'external kernel memory', more about that below.

- Likewise, *main memory* is memory available for running applications and - depending on configuration - buffers allocated by the kernel, as will be discussed below. On a typical system with 640K RAM, approximately 140k will be used by the kernel, leaving ca. 500k for applications. A minimal system can boot and run on a 256K system, but would not be usable for much because of the limited application memory. And it would also be quite slow because of the low amount of IO buffers that can be allocated. IOW - 512K is a realistic minimum RAM configuration for TLVC.

`meminfo` is a very powerful tool to not only see what's going on with memory on the system, but also to understand it. The program has many powerful options enabling you to narrow down on areas of interest - the big picture, the kernel heap, main memory allocations and more. The `-M` and `-P` options paint a semi-graphic picture of conventional memory layout. We'll come back to these as we discuss the various part os memory below.

## Low Memory
Low memory stretches from address 0000 to the start of the kernel code segment. The size is configuration and runtime dependent and may vary from a few K bytes to about 15k bytes.

The layout looks like this:
```
 | kernel text     |
 +-----------------+ Kernel CS = REL_SYSSEG = (XD_BOUNCESEG + (XD_BOUNCESEGSZ>>4))
 | Other bounce    |  Optional, 1k
 | (MFM, Lance)    |
 +-----------------+ XD_BOUNCESEG = REL_INITSEG + (HAS_FDCACHE ? (FD_CACHESEGSZ>>4):0x10)
 | Floppy cache    |  Optional, variable, max 6.5 + 0.5k
 | setup data      |  Mandatory, 512B
 +-----------------+ 0x90 REL_INITSEG = FD_CACHESEG = DMASEG
 | Floppy bounce   |  1k
 | bootopts buffer |
 +-----------------+ 0x50 DEF_OPTSEG FD_BOUNCESEG
 | IRQ vectors/BDA |
 +-----------------+ 000
```
The individual blocks are described below along with their sizes and whether they are optional or mandatory.

- *IRQ vectors/BDA* (1280/0x50 bytes, mandatory): The IRQ vectors always occupy the first 1k of memory - a design 'feature' of the x86 processor family in Real Mode. They are installed by TLVC on startup and sends hardware interrupts to the appropriate drivers for handling. The following 256 bytes are assigned to the BDA, mentioned above and not important to TLVC.

- *bootopts buffer/Floppy bounce buffer* (1k/0x400 bytes, mandatory): During system boot, the `/bootopts` file (max 1k in size) is read into this buffer. When the kernel starts, the data is copied into the kernel data segment for processing and this buffer becomes the 'floppy bounce buffer', a 1k buffer required for doing floppy IO to/from XMS buffers and to/from buffers that span 64k physical boundaries. The latter is a well known DMA limitation in the original PC architecture (read more in the [TLVC Developer Notes pt. III: DMA, PIO, Polling & Interrupts](https://github.com/Mellvik/TLVC/wiki/TLVC-Developer-Notes-pt.-III:-DMA,-PIO,-Polling-&-Interrupts) Wiki).

- *Setup data* (512/0x200 bytes, mandatory): A data area used by TLVC during boot and early startup. This area is released for use as general memory after the system is up and running. 

- *Floppy cache* (variable size, optional): Discussed in detail in the Floppy Disk Performance wiki document, the floppy cache enhances read speed on slow systems. The size is configurable - first in the kernel configuration which determines the physical size of the cache, and then in the `/bootopts`-setting `fdcache=` which determines the actual size. The maximum size of the cache is 7K, the optimal size is system dependent, 5K is a very reasonable compromise. For fast systems (386+ processors), this cache turns out to be a liability and is automatically turned off (again, refer to the floppy performance document for details). Any unused part of the floppy cache will be combined with the setup data block (above) and released during system startup.

- *Other bounce* (optional): Any device using DMA needs a bounce buffer - as discussed above. Fortunately, there are few such devices. In fact, in addition to floppy devices, there are only two of them: The original PC/XT MFM disk drives/controllers and the slightly more modern AMD Lance Ethernet interfaces. While both need a bounce buffer, they are unlikely to exist on the same system. So unlikely that TLVC excludes that possibility. An XT-class system has the original 8bit ISA bus and the Lance card/driver does not support that. Likewise, while a PC/AT class system can run old MFM disk interfaces, there is little reason to do so given the systems more or less builtin support for more modern IDE/ATA disks. Thus the 'other bounce' buffer will be configured into the system if either a Lance or an XD (MFM) interface is in the configuration.

Because of their rare occurrence, neither device is part of the default TLVC configuration. Configuring them into a system - even both at the same time - is not a problem except for the kernel memory they needlessly occupy. Their idle presence will not break anything. If both XD and IDE type hard disks are configured, the system will automatically choose the correct root device during boot (remember that the root device may also be specified in `bootopts` and may thus be different from the boot device.

## Kernel memory
Kernel memory starts just above the low memory segments, and consists of two, three or four parts: First the 'kernel text' segment, the kernel's 'near' executable code, 'near' referring to the memory model. Next up is the kernel data segment, always 64k in size, described below. Then, if configured, a kernel fartext segment, holding parts of the kernel text that don't fit into the near text segment. And finally, if configured, XMS memory - not a 'segment' as such, but memory available outside (above) what we normally call 'conventional memory' and 'high memory', which means 'above the 1M limit' accessible by the IA16 processors.

- The size of the **kernel text** segment depends on the kernel configuration and may vary from ~40k and all the way up to 64k. A fully configured (default configuration) kernel will exceed this limit and will not link properly unless fartext (see below) is enabled. If fartext cannot be used, remove FAT file system support and possibly networking support or find something else that is not absolutely necessary to get a kernel small enough to fit in a 64k segment.

- The **kernel fartext** segment, when configured, effectively doubles the maximum code size in the kernel. However, only designated parts of the kernel may reside in the fartext segment - for a number of good reasons, performance being one of them. Currently there are two such designated 'parts'. One is FAT (aka MSDOS) file system implementation (code-marked 'FATPROC'), the other is 'initialization code' - code that is run only during system boot/initialization/startup (code-marked 'INITPROC'). The INITPROC code memory is released after startup and added to the main memory pool, leaving the size of the fartext segment on a running system between 0 (if no FAT filesystem support) and 4.5k bytes. More about the fartext segment when we discuss 'external' memory below.

- The **kernel data** segment has tree parts: Initialized data, usually referred to as 'kernel data', uninitialized data, usually referred to as 'kernel bss' and finally 'kernel heap'. The size of the first two is determined at compile time, the heap occupies whatever is available above the first two, up to a full segment, 64k bytes. The heap size may be reduced using the `heap=` option in the `bootopts` file. Not normally desirable, but in cases where more memory must be squeezed out to accommodate some hungry application, this is one of the tools at hand. Obviously, setting the `heap=` value too low will render the system unbootable. Check - via the boot messages - how much `heap` is actually used before reducing it, and remember that the usage is dynamic: Starting and stopping processes and services change heap usage continuously. More about the kernel heap below. Also refer to the Wiki on `bootopts` parameters for more details.

While the kernel data contains 'preloaded' data like text strings, data structures and tables, the kernel bss holds reserved but uninitialized memory. Not completely uninitialized though: At startup, the entire area is filled with with zeros - an important point from a kernel programmer's perspective: S/he can safely assume that a variable, array or anything else uninitialized contains zeroes.

Part of the kernel bss is a 1k buffer holding the `/bootopts` configuration file while being parsed at startup. Like the INITPROC code mentioned above, this buffer is no longer useful after startup, and is conveniently released to become part of the kernel heap. Separate from the main heap (as in not contiguous), but still very useful - as will be discussed below.

The kernel heap is the kernel's scratchpad, a pool of memory from which the kernel allocates and releases blocks of memory while running. A significant part of the kernel heap is being allocated at startup for buffers, buffer headers, task and IO structures and device driver data structures. Other parts are more dynamic, such as network terminal buffers and so-called SEG descriptors. The latter are 16 byte structures that keep track of main memory usage - allocated and deallocated as programs are started and terminated. 

The wide range of sizes in heap allocations creates a fragmentation issue on a running system. As small and large blocks are allocated and released, and while allocations attempt to optimize usage, the dynamic nature of allocations will break the heap into a number of smaller segments. Eventually new allocations may fail - not because there isn't enough space but there isn't enough contiguous space. The smaller the heap is, obviously the larger the problem. 

In practice though, this problem is smaller than it may seem - and the release of the `bootopts` buffer to the heap turns out to be a real blessing. Its small size - 1k bytes - combined with the algorithm allocating heap requests - will attract small allocations to this part of the heap, leaving the larger part less cluttered and more available for larger allocations. Further, on systems which for some reasons do not use `bootopts` and don't have it configured, a mechanism inside the heap allocator will keep small allocations in the high end of the heap, again leaving the main part for the larger allocations.

Again, the `meminfo` program is a very useful tool to understand more about how TLVC uses memory. Without options the tool lists the kernel heap and the main memory usage and which process is using what. The `-m` option limits the output to main memory segments only and sorts the display in a very understandable way. In both cases it's important to keep in mind that there may be several parts of both the general memory and the heap - i.e. the memory space they occupy may not be continuous.

Use the `-M` and `-P` options to get a semi-graphic presentation of memory usage - the former with a list of each memory segment that make up the kernel heap and general memory respectively. The latter expands the display by including which processes are located where in memory. Note that there are 2 segments per process, a data segment and a code segment. When several instances of the same program run concurrently, they share the same code segment.

## External kernel memory
The kernel fartext segment discussed above is 'outside' the kernel proper - the kernel data and text segments. If configured (via `menuconfig`, which is the default), the fartext segment holds designated kernel code that would otherwise be part of the kernel text segment. This is useful even if the kernel text segment still has space available: As discussed above, the INITPROC code - which will always be part of the fartext segment if present - will be released to the pool of application memory as soon as the kernel initialization is done. This will not happen if this code is part of the kernel text segment. Depending on which drivers are configured into the kernel, the size of the INITPROC code may be up to 10 kbytes, which is a significant 'contribution' to available application memory - as visualised by the 'graphic' from `meminfo -P` below. IOW, with the current setup, **using the kernel fartext segment is always beneficial**, even when there is space available in the kernel text segment!

Kernel fartext is not the only 'external' part of the kernel. External buffers - up to 64k of them - is another part, discussed in detail below. A third part is 'external buffer headers', also discussed below.

This may sound like a lot - and it is. However, in a system with maxed out (640K) RAM, there is still about 500k available after the kernel is running and 40 external buffers have been allocated. 

```
tlvc15# meminfo -P

9FC0:0 +--------------------+ Top of conv. memory
       | Main memory        | 494K Arena 1
       |                    |
  5DAC | D ktcp             | 57K
  5C9C | D meminfo          | 4.1K
  5909 | D ftpd             | 14K
  5577 | C meminfo          | 6.7K
  4ACE | C ktcp             | 18K
  4971 | C /bin/getty       | 5.2K
  460A | C ftpd             | 13K
  44A8 | D telnetd          | 5.5K
  31C8 | D -/bin/sh         | 24K
  2691 | C -/bin/sh         | 44K
  2591 | C telnetd          | 4.0K
  2423 | D /bin/init        | 5.7K
       |                    |
2423:0 +--------------------+ Kernel DS end
       |                    |
       | Main kernel heap   | 44K 
       |                    |
 +4CC2 +- - - - - - - - - - + 
       | Kernel (bss)       | 2.5K 
 +426E +- - - - - - - - - - + BSS continues
       | [bootopts buffer]  | 1.0K Heap block 2
 +3E6E +- - - - - - - - - - + 
       | Kernel bss         | 3.9K 
 +2EC2 +- - - - - - - - - - + BSS start
       | Kernel data        | 11K 
1423:0 +--------------------+ Kernel DS start
       | [INITPROC code]    | 10K Main memory arena 2
  1355 | D /bin/getty       | 2.8K
  119C | C /bin/init        | 6.8K
119C:0 +- - - - - - - - - - + 
       | Kernel fartext     | 6.9K 
0FDE:0 +--------------------+ 
       |                    |
       |                    |
       | Kernel text        | 60K 
       |                    |
       |                    |
00B0:0 +--------------------+ 
       | [setup-data]       | 0.5K Main memory arena 3
0090:0 +--------------------+ 
       | OPTSEG/FD_BOUNCE   | 1.0K 
0050:0 +--------------------+ 
       | IRQ vectors/BDA    | 1.2K 
0000:0 +--------------------+ 

Memory:  505KB total,  254KB used,  251KB free

tlvc15# 
```


## Main memory
The main memory or 'application memory' has been described quite a bit already: This is where applications are run after the system is up and running. This is also where the kernel allocates buffers and/or buffer headers, depending on the system configuration (refer to the [Configure and Build TLVC](https://github.com/Mellvik/TLVC/wiki/Configure-and-Build-TLVC) and [Boot, Startup and Runtime Configuration](https://github.com/Mellvik/TLVC/wiki/Boot,-Startup-and-Runtime-Configuration) Wikis for details.) 

Use `meminfo -m` or `meminfo -M` to get an overview of main memory and how it is used. In the example below, note in particular the 'Ext buffers' box at the top. This is the block of external buffers allocated by the kernel at startup as instructed by the `bufs=40` parameter in the `bootopts` file. You will find this buffer in the `meminfo -m` listing looking like this:
`  C452   MEM     16   95C0   BUF    40960    1`
```
tlvc15# meminfo -M
Kernel heap (DS-base 1423):
	   SEG   OFFS   SIZE
 Block 1: 18EF   4CC2  45885 bytes
 Block 2: 1809   3E6E   1024 bytes
 Kernel heap total:    46909 bytes

Main memory:
 Arena 1: 2423 - 9FC0 (506320 bytes, 494K)
 Arena 2: 119C - 1423 ( 10352 bytes, 10K)
 Arena 3: 0090 - 00B0 (   512 bytes, 0.5K)
 Ext buf: 95C0 - 9FC0 ( 40960 bytes, 40K)

9FC0:0 +--------------------+ Top of conv. memory
       |                    |
       | Ext buffers        | 40K 
 +95C0 +- - - - - - - - - - + 
       |                    |
       |                    |
       |                    |
       | Main memory        | 494K Arena 1
       |                    |
       |                    |
2423:0 +--------------------+ Kernel DS end
       |                    |
       | Main kernel heap   | 44K 
       |                    |
 +4CC2 +- - - - - - - - - - + 
       | Kernel (bss)       | 2.5K 
 +426E +- - - - - - - - - - + BSS continues
       | [bootopts buffer]  | 1.0K Heap block 2
 +3E6E +- - - - - - - - - - + 
       | Kernel bss         | 3.9K 
 +2EC2 +- - - - - - - - - - + BSS start
       | Kernel data        | 11K 
1423:0 +--------------------+ Kernel DS start
       | [INITPROC code]    | 10K Main memory arena 2
119C:0 +- - - - - - - - - - + 
       | Kernel fartext     | 6.9K 
0FDE:0 +--------------------+ 
       |                    |
       |                    |
       | Kernel text        | 60K 
       |                    |
       |                    |
00B0:0 +--------------------+ 
       | [setup-data]       | 0.5K Main memory arena 3
0090:0 +--------------------+ 
       | OPTSEG/FD_BOUNCE   | 1.0K 
0050:0 +--------------------+ 
       | IRQ vectors/BDA    | 1.2K 
0000:0 +--------------------+ 

Memory:  505KB total,  254KB used,  251KB free

tlvc15#
```

Notice from the picture above that main memory in this case has 3 arenas. It may have less, again depending on system configuration. From the picture in the previous paragraph you will notice that each application has two entries, one marked D, one marked C. These are the Code and Data segments that make up the application. Both are fixed, but the data segment may be changed before the application is run. How this works is discussed in the Application Structure section below.

Also notice from the pictures (and from a `meminfo -m` command listing) that when more than one copy of a command is running, typically `/bin/getty` and `-/bin/sh`, there will be only one C-segment. This is because they share the same code segment, while each instance obviously needs its own data segment.

It is unavoidable that main memory gets fragmented over time. You may see 200+K available memory, but the `vi` command or `ktcp` will not run because they need contagious memory, and a lot of it. Use the `chmem` command to see the memory requirements for a given command, like `chmem /bin/vi`. There is no other cure when this happens than to terminate running applications and try again. Or - if you want to spend the time, you can use `meminfo` and find exactly which applications need to be killed to get what you want.

### Application structure
Just like the kernel, applications have an internal memory structure - the size of which determines its resource requirements when run. There are the usual two main pieces - code (aka 'text') and data, which as discussed above make up the two 'visible' segments in memory. The data segment in turn, has 4 parts: Data (initialised data), BSS (uninitialized data), heap and stack. There is even a third piece, again just like the kernel, a 'fartext' segment which allows an application to have more than 64k of code (this is the so-called medium memory model, which may be enabled via `menuconfig` ([Configure and Build TLVC](https://github.com/Mellvik/TLVC/wiki/Configure-and-Build-TLVC) ). There are currently no application in TLVC that uses or needs fartext.

The `chmem` command shows these details like this:
```
tlvc15# chmem /bin/vi
 TEXT  FTEXT   DATA    BSS   HEAP  STACK  TOTDATA  TOTAL
59936      0   6512  26176      0      0    40880 100816 /bin/vi
tlvc15# chmem /bin/ktcp
 TEXT  FTEXT   DATA    BSS   HEAP  STACK  TOTDATA  TOTAL
18464      0   2160  19648  33772   3072    58652  77116 /bin/ktcp
tlvc15#
```

You will notice that `/bin/vi` seems to have zero heap and stack. That's obviously not the case, the zeros mean ´default', which is set to 4k bytes each. Too much for many, too little for some, and fixing this is the main purpose of the `chmem` command, as the name also indicates. `chmem -s 8192 /bin/vi` will change vi's stack size to 8k. `chmemn -h` will make similar adjustment to the heap. This is useful for experimentation and testing. When the optimal size is found, change the settings in the appropriate `Makefile` on the development host.

If you run the command `chmem /bin/*` you will see that many commands have lower values than the default. This applies in particular to programs that are run often or always running (deamons, like `telnetd` and `ftpd`). This is an easy way to save memory and -optimally - all applications should be adjusted for that particular purpose. On the other hand, if a program is relatively small and not run very often, it's not worth the effort.

While the STACK allocation is obvious, what is the HEAP? It's the application's scratchpad memory, again just like the kernel. If the application uses `malloc()` and `free()` to get and release memory while running, this is the space it gets it from. Not optimal from a systems perspective - it would have been much better to have a common system pool to allocate from. But with the x86 segmented architecture, that's not an option (with a reasonable price).


# Caches, buffers and buffer structures.

The IO buffer system is an important component in any operating system, TLVC included. Without it, performance will never be acceptable. The more 'traditional' storage components (floppy drives, old hard disks) are involved, the more important caches and buffers become. The buffer system in TLVC and its sibling ELKS has received a lot of attention in recent years and has become very flexible and quite smart. Flexible in the sense that there are many configuration options allowing the user/developer to tweak the system for optimal performance, and smart in the sense that the use of resources is optimized - a well thought out balance between resource consumption and speed.

A key challenge in a segmented architecture like the x86 is that the kernel's data segment is fixed and relatively small at 64k bytes. Accesses outside this segment are possible - and used all the time, but costly. A few buffers fit easily inside the kernel data segment, but always compete with other data structures required to keep the system going smoothly. Such as per-process data structures, open file/inode data structures, device driver data structures, network buffers and more.

### The L1 cache
Thusly, the buffer space allocated in the kernel's 'near' data space is kept to a minimum - a 'buffer cache', aka the L1 (level one) cache. If this is the only IO cache on the system (no L2 cache, see below), this cache does all the heavy lifting in file system IO. If there is a L2 cache, the first level is used mostly when the kernel needs to manipulate file system data, like changing filenames, updating inodes, updating dates and sizes. 

The L1 cache is required for the system to operate, but it may be small - like 6-10 buffers (buffers are always 1k bytes each). If there is no L2-cache, it should be larger, see below. The size of the L1 cache is set via the `cache=` setting in `/bootopts`. If this file (or setting) is missing, a default value (from `linuxmt/limits.h - NR_MAPBUFS`, typically 6) is used.

In a setting with very limited total memory, the system may be run on  L1 cache only, with no L2 buffers, but it's going to be quite slow. In such a case it is wise to increase the cache size to 12 or even 20, and possibly reduce the max number of processes instead (set the `tasks=` setting to - say - 10 or even lower. If running off of floppy disks, this is going to be very slow.

### External buffers: The L2 Cache

The more general and much larger cache, known as L2 - or 'level 2' - buffers, is a collection of buffers residing outside the kernel data segment, which is why they are also known as 'external buffers'. Since more buffers generally means better performance, the L2 cache is very important for the overall speed of a TLVC system. When present, all filesystem IO goes through L2 buffers - in most cases directly to/from the applications, only occasionally touching the L1 cache. 

As with the L1 cache, the number of L2 buffers can be set in `/bootopts` (the `bufs=` setting). Allocate as many buffers as you can afford, the max is 64 (one full segment, 64k bytes) unless you use XMS buffers, see below. 64 is actually a good choice unless you run tight on memory. If running off of a solid state disk (like a CF card), a lower number (like 40) is fine, allowing more space for other data structures, like more concurrent tasks on the system.

### XMS buffers
While not configured in the standard TLVC kernel, the system is capable of using XMS memory to hold IO buffers. Some 286-based and most 386+ based systems with XMS memory are supported via either BIOS INT15 transfers or so-called unreal mode. The latter is a safe bet for 386 based systems, the Compaq Portable 386 being a known exception. This Compaq model - and the Portable III, a 286 based system, need the BIOS INT15 mechanism which is slightly slower but works well. The type of mechanism is selected via `make menuconfig`.

If enough XMS memory is available (1k per buffer), up to 2975 buffers may be configured. The number provided via `menuconfig` will be used unless the `bootopts` parameter `xmsbufs=` has a different number. If available (and the `xmsbufs=` parameter is above 0) xms-buffers will be chosen over external buffers if both are configured. This means that xms-buffers can be turned on or off via the `xmsbufs=` setting. Be ware though that when xms-buffers are compiled in, the system will always use far buffer headers - even when running on external buffers. To avoid this combination, recompile the kernel without XMS support.

The system becomes very fast when a large number of XMS buffers are in use. In fact, the buffer system becomes like an extra RAM-disk, huge compared to a floppy or a regular Ramdisk. Be aware though that there are disadvantages to this huge collection of buffers: While speeding up the system dramatically by delaying disk writes, the 'dirty' buffers must eventually be written - either because the buffer is needed by another process or for safety, in case of system crashes. The latter is controlled by the `bootopts` configuration option `sync=30`, where the number means seconds between buffer flushes. A low number is safer, a high number means less load. This is all fine - and quite obvious, but if the number of dirty buffers is high, like several hundred, maybe even thousands, it's going to take a while to flush them all. While this flush is going on, the system will appear sluggish, sometimes almost dead to the user. How bad this is depends on the physical IO system. If using BIOS floppy/HD IO, completely dead is the right term. If using native (aka 'direct') floppy and HD, the experience will be better, but still very noticeable. [This problem is being worked on and may eventually go away.]

IOW, unless the system activity is very 'read mostly', keeping the number of XMS buffers low, like less than 200, is a good idea. The value of XMS buffers is still really big: Saving a full 64k of main memory and having twice (or trice) as many buffers is a great deal.

Keep in mind though that each buffer requires a buffer header in main memory, which may seem insignificant but isn't if the number of buffers is high. More about this in the Buffer Header section below.

### Using XMS buffers 
If the system has XMS memory - and the hardware is compatible with TLVC'a xms support (refer to the XMS Buffers chapter above for details), moving the L2 cache to XMS is a great way to free up conventional memory for other uses - or to increase the number of buffers dramatically. Up to 2975 buffers may be configured if sufficient XMS memory is available. 

### Buffer headers
There is more to the buffer system than just a collection of 1k data-blocks: Each block needs a header in order for the kernel to be able to track and manipulate them, and the headers also take up space. Although a header data structure of 22 bytes may seem insignificant, they add up fast. Suddenly the 2975 limit on XMS buffers makes sense: This is the number of headers that fit into a 64k segment.

In a L1 cache only system, the headers reside in the kernel data segment (heap) along with the buffers themselves. Use the `meminfo` command to see where they are located and how much memory they occupy. Look for heap and seg-types 'BUF' and 'BUFH'.

When external (L2) buffers are used, the headers remain in the kernel data segment (the kernel heap), while the buffers themselves move to their own segment (the L1 cache stays in the kernel data segment).

If XMS buffers are configured, the headers get their own segment, freeing up even more of the precious kernel data space. Again, viewing the details via the `meminfo` utility is very useful to understand the details. Be aware though - and this may be confusing: When the system is configured to use XMS buffers and these buffers are turned off using `xmsbufs=0` in `/bootopts`, the system will allocate external L2 buffers instead using the default buffer count or the count specified in `bootopts` (`bufs=`). But, since XMS support is compiled in, the buffer headers will be placed in external memory as if XMS was still used. This is different from the case with L2 buffers described above.

However confusing, this may also be useful. If you for some reason want the buffer headers out of the kernel data segment and don't have (or use) XMS, you can configure xms and not use it. Beware though, that some 286 and early 386 systems may not respond well to the kernel's attempt to initialize xms, and hang during boot.

# The Floppy Cache
... is discussed in detail in the Wiki document [TLVC Developer Notes pt. III](https://github.com/Mellvik/TLVC/wiki/TLVC-Developer-Notes-pt.-III:-Floppy-and-MFM-disk-support).
