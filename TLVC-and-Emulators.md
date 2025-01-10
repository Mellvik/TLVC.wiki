TLVC works well with many different x86 emulators. Here are some experiences, trick, tips and advice about some of them.


# VirtualBox

VirtualBox works well with TLVC - unless you need ethernet, which unfortunately is limited to the AMD Lance interface, currently not supported on TLVC. That may however change in the foreseeable future: A Lance ethernet driver is in the works!

In the meanwhile, SLIP networking is possible (I don't have a setup for that yet, but there is no reason it should not work). And if you can make do without networking, VirtualBox is just great. 

General advice:
* Configure VirtualBox for 'Other/Netware' in the operating system setting. Disable sound, keep the display memory low (I use 16MB), system memory low (I use 64MB), and disable networking for now.
* Do not enable XMS buffers in TLVC, that will cause the system to hang just after boot before mounting the root file systems. This is possibly a bug in TLVC and will be investigated as such.
* Serial login works fine, up to 4 serial lines may be active. Configure Virtual Box serial like this:
<img width="609" alt="Skjermbilde 2024-12-13 kl  14 41 02" src="https://github.com/user-attachments/assets/54ed1eff-6746-4244-83d7-9b84a10ac880" />

* Choose a different port for each serial line. When the system is up, use the nc command (telnet does not work well) like this `stty raw; nc localhost 2323; stty sane`. Unfortunately there is no way to terminate the connection other than halting TLVC or killing the nc process locally.

* It's possible to run wild with disks in VirtualBox and like configure 4 drives. If you do that (it works fine), you will need to add entires for the 4rd and 4th drive in the `dev` directory - block devices and raw devices. Use the `mknod` command like this:
```
# mknod /dev/dhdc b 5 64
# mknod /dev/dhdc1 b 5 65
...
# mknod /dev/dhdd b 5 96
# mknod /dev/dhdd1 b 5 97
...
# mknod /dev/rdhdc c 5 64
# mknod /dev/rdhdd c 5 96
# mknod /dev/rdhdd1 c 5 97
...
```
## 86Box

86Box is a comprehensive x86 emulator covering a wide range of specific hardware components and systems. Its level of hardware specificity distinguishes it from most other platforms which makes is well suited as a development environment. The price to pay is complexity. Getting the various components - CPUs, sockets, main boards, interfaces, peripherals and more to work together may be challenging. IOW - you have to know what you're doing unless you're using a prepackaged configuration - or are willing to spend time trying and failing.

86Box emulates the selected systems extremely well, including realistic speed. E.g. if you choose Compaq Portable III as your system and select built-in graphics, you'll get an amber screen that looks exactly like the real thing, including the screen font and the (very slow) memory test as you power it up. Actually, at least when running on a Mac, the speed is significantly slower than the real thing, so choose a higher clock speed than you would otherwise do unless you have a really big coffee pot around. Also be aware that the speed factor is not consistent among emulated systems: An emulated IBM AT (286) is much faster than an emulated Compatible Portable III with the same processor. IOW - your milage will vary!

86Box has a decent GUI which speeds up testing various configurations tremendously. What it doesn't do is warn you if you're making selections that are physically impossible or just bad choices. Also, and easy to forget: Configuring the emulator does not mean that the emulated system has been configured. Many configurations (such as floppy types, disk, CHS values and more) need to be configured twice - and match.

Note that while serial (COM) ports may be configured in the GUI, there is **NO** support for using these ports, except for serial mice. If real serial support is required, `PCE` is a better choice.

While many different floppy types and sizes are supported, there is no auto detection in 86Box. Make sure you configure the system (and the emulated hardware) to exactly match the floppy image you're using.

Beware that in some configurations, there is no blinking text cursor on the screen (probably a bug). 86Box also gets confused some times about whether you're using caps-lock or not. Using the shift button to get lower case for a while is painful but works, and suddenly the issue goes away. 

TLVC works well with many different 86Box combos. It emulates several of the Ethernet NICs supported by TLVC so the system can communicate with the host and the outside world via `SLiRP`. It keeps a configuration file in its home (installation) directory (`86Box.cfg`), and editing the config-file directly may some times be faster than via the GUI - when you know what you're doing: Don't edit the file while 86Box is running and keep a copy of a working config around just in case.

Some of the emulated systems have semi-modern BIOSes (such as AMI) that allow 'hardware' configuration at startup. Use this as you would on a real system. The BIOS configuration will override the 86Box configuration. E.g. if your BIOS says two 1.44MB floppies and the `86Box.cfg` file says one 1.2M 5.25in drive, the former rules.

Here are two configuration that works with TLVC, the first is a Compaq Portable III, the second a PC/AT with AMI BIOS. You will notice that the config file will keep entries for devices you no longer use, a useful feature when you at times may want to revert to a previous configuration or just check where you're coming from.

```
[General]
vid_renderer = qt_software
confirm_save = 0
confirm_exit = 0
confirm_reset = 0

[Machine]
machine = portableiii
cpu_family = 286
cpu_speed = 25000000
cpu_multi = 1
cpu_use_dynarec = 0
time_sync = local
cpu = 6
mem_size = 640

[Video]
gfxcard = internal

[Input devices]
mouse_type = none

[Storage controllers]
hdc = st506_xt_dtc5150x
cassette_enabled = 0
cassette_mode = load

[Novell NE2000]
base = 0300
irq = 11
bios_addr = 00000
mac = 90:e0:22

[Sound]
sound_type = int16

[Network]
net_card = ne2k
net_host_device = en0

[Ports (COM & LPT)]
lpt1_enabled = 0

[Floppy and CD-ROM drives]
fdd_01_turbo = 1
fdd_02_type = 525_2hd_dualrpm
fdd_02_turbo = 1
fdd_01_type = 35_2hd
fdd_01_fn = /Users/helge/tmp/fd1440.img

[Hard disks]
hdd_01_parameters = 17, 5, 979, 0, mfm
hdd_01_fn = /Users/helge/tmp/venix.raw.disk.oct2020.img
hdd_01_mfm_channel = 0

[SLiRP Port Forwarding]
0_external = 8080
0_internal = 80
1_protocol = udp
1_external = 5555
2_protocol = tcp
2_external = 8323
2_internal = 23
3_protocol = tcp
3_external = 8321
3_internal = 21

[Compaq Plasma]
display_type = 0
composite_type = 0
rgb_type = 0

[Trident TVGA 8900B]
memory = 256

[CGA]
display_type = 0
composite_type = 0
rgb_type = 0
snow_enabled = 1

[Cirrus Logic GD5426 (ISA)]
memory = 512

[WD1004A-WX1 MFM Fixed Disk Adapter]
bios_addr = C8000
base = 0320
irq = 5

[DTC 5150X MFM Fixed Disk Adapter]
bios_addr = C8000

```
This is the AMI PC/AT configuration with all extras deleted:
```
[General]
vid_renderer = qt_software
confirm_save = 0
confirm_exit = 0
confirm_reset = 0

[Machine]
machine = ibmatami
cpu_family = 286
cpu_speed = 8000000
cpu_multi = 1
cpu_use_dynarec = 0
time_sync = local
cpu = 1
mem_size = 640

[Video]
gfxcard = ega

[Input devices]
mouse_type = none

[Storage controllers]
hdc = ide_isa
cassette_enabled = 0
cassette_mode = load

[Novell NE2000]
base = 0300
irq = 11
bios_addr = 00000
mac = 90:e0:22

[Sound]
sound_type = int16

[Network]
net_host_device = en0
net_type = slirp
net_card = ne2k

[Ports (COM & LPT)]
lpt1_enabled = 0

[Floppy and CD-ROM drives]
fdd_01_turbo = 1
fdd_02_type = 525_2hd_dualrpm
fdd_02_turbo = 1
fdd_01_type = 35_2hd

[Hard disks]
hdd_01_parameters = 63, 16, 993, 0, ide
hdd_01_fn = /Users/helge/tmp/hd32m.new.img
hdd_01_ide_channel = 0:0

[SLiRP Port Forwarding]
0_external = 8080
0_internal = 80
1_protocol = udp
1_external = 5555
2_protocol = tcp
2_external = 8323
2_internal = 23
3_protocol = tcp
3_external = 8321
3_internal = 21

[Trident TVGA 8900B]
memory = 256
```

The boot screen on the emulated Compaq looks like this:

<img width="648" alt="Skjermbilde 2022-09-06 kl  14 09 13" src="https://user-images.githubusercontent.com/3629880/188632379-e94d254a-1e6a-438c-be17-c2819225c81a.png">

In the Compaq example, the HD is configured as a MFM disk. It might as well be configured as IDE, using the XTIDE controller option.

**For TLVC, the AMI AT is probably a better choice** than the Compaq, because of its ability to define any disk geometry (CHS values) explicitly in the BIOS setup and the emulator. That said, using the `hdparm=` setting in `bootopts` will do exactly the same. Either way, the standard TLVC images (generated by the build) may be used 'out of the box'. Also notice that the storage controller settings include a speed option: You can tell the emulator to set the disk speed to 'full' - as in RAM-disk - or a number of physical variants. Very valuable when you need 'real life' performance.

<img width="828" alt="Skjermbilde 2022-09-11 kl  11 13 23" src="https://user-images.githubusercontent.com/3629880/189520163-e1fc715f-ae6d-49c8-8cf3-7944e8d674e9.png">


If you want a fast system, there are plenty of options - such as these two, still ISA-based so you can use the rest of the setup from the AMI/AT above. Add as much memory as desired, but more than 4MB is a waste, and unless you use XMS buffers, only 1MB is useful.


<img width="514" alt="Skjermbilde 2022-09-12 kl  15 10 35" src="https://user-images.githubusercontent.com/3629880/189663765-0f4b2b0c-e998-43e8-ab33-586e99d40954.png">

<img width="518" alt="Skjermbilde 2022-09-12 kl  15 10 08" src="https://user-images.githubusercontent.com/3629880/189663828-745defc9-5832-412e-a81a-fc204c942d1c.png">


### Network configuration

`86Box` supports networking via an emulated `ne2k` (or a different NIC type, there are several to choose from) interface and the SLiRP mechanism, just like QEMU. Configure the virtual machines like this - and ensure the configuration in TLVC matches the settings.

<img width="648" alt="Skjermbilde 2022-09-12 kl  14 32 59" src="https://user-images.githubusercontent.com/3629880/189654802-2253465c-13f5-4b58-b5c4-60d55c1598b3.png">

The detailed port configuration is not available via the GUI, so you'll have to edit the config-file (`86Box.cfg`) with a text editor. Take a close look at the configuration files above for suggested port settings.

Depending on your TLVC setup, you may have to start networking manually (like `net start`). After that, things work out of the box so to speak. You can `telnet` and `ftp` to outside addresses (literal addresses only, there is no name resolution) right away. For `ftp`, only passive (the default) mode works.

Connecting from the outside and in, works similarly. Connect to `localhost` port 8323 for `telnet`, port 8321 for `ftp`. Note however that inbound `ftp` (to TLVC) will require additional configuration steps yet to be documented in order to work (akin to what has been done in the QEMU setting).

At the time of this writing, TLVC networking in 86Box is barely functional. The slow speed of the emulated machine and the delays introduced by the SLiRP mechanism cause TLVC's `ktcp` to assume high packet loss and retransmit lots of packets, making the effective bandwidth minimal.


## PCE
PCE is a lot simpler than most of the alternatives. It emulates numerous platforms - MacPlus, AtariST and more - in addition to the IBM PC. X86 emulation is limited to the oldest variants: 8086/88, 80186/88 - which for all practical purposes means the original PC (5150) and PC/XT (5160). 

Within these limitations, the emulator is quite capable, not the least thanks to 'custom' BIOS enhancements that may be loaded at boot time to add support for XMS and EMS - for example.

Like 86Box, PCE uses BIOS-roms from the original systems, many variants of which are included in the 'package'. The 'package' being either the source code or a selection of ready-to-run configurations, complete with binaries, hard disks and floppy disk images. The complete systems are made for Windows, but as it turns out, they are great starting points regardless of platform.

Thus if your platform is Windows, just choose one of the complete systems, add in an TLVC floppy or hard drive and you're up and running. If you're on MacOS or Linux, you'll have to download and compile the system first. The following instructions are for MacOS:

- Make sure you have `sdl` and `sdl2` installed (run `brew sdl` and `brew sdl2` -- assuming you have `homebrew` installed).
- Of course, Apple Xcode w/command line tools must also be present on the system.
- Download the latest PCE source from http://www.hampa.ch/pub/pce/pre/
- Run the usual `./config; make; make install` - your installation directory becomes `/usr/local`, binaries in `bin`, configs etc. in `etc`and more.
- Download and uncompress the system package of choice, recommended is Minix2: http://www.hampa.ch/pub/pce/pce-0.2.2-xt-minix-2.0.2.zip
- `cd` to the package directory. Since we're not running windows, delete or rename the bin directory and add a symbolic link to your own binaries: `ln -s /usr/local/bin bin`.
- Copy and edit the `.bat`  file to something that suits you, such as run.sh, which may look like this:
```
#!/bin/bash
bin/pce-ibmpc -v -c pce-5160.cfg -l pce.log -g cga
```
- You will notice the `-r` option gone compared to the `.bat` file, which means that upon startup you'll get the text GUI of PCE, which is very useful for experimentation and debugging.
- The config-file holds the magic of the emulator. You should read it carefully to become acquainted with it for later experimentation. Maybe change processor from 8088 to 8086 and speed factor to something decent unless slow speed is important right away. The default config file (in `/usr/local/etc/pce/pce-ibmpc.cfg`) has much more documentation about the various choices than the one included with the package. Use it to understand disk configurations in particular. For example: The disk controllers (there are 3-4 different to choose from) have switch settings indicating the disk 'type' connected, which means 'geometry' or CHS-values. (Remember - the emulated systems originated before NVram and BIOS configuration was 'invented'). 

Quite confusing and here's the thing: When you specify a disk image in the config file, you can specify its c=, h= and s= values, which will be recognized by the emulator but not by the controller, which will report the CHS values form the switches. (There is something called 'visual_c', 'visual_h', 'visual_s' which may fix this, it remains untested and is sparsely documented. The disk types (i.e. sizes) supported by each controller are listed in the master config file.

PCE supports serial connectivity to our through the host system. Through by connection to a physical port on the machine and to in various ways, such as for interactive use via `telnet`. The serial connection may also be used for simple file transfers by connecting the serial port to a local host file in the configuration. And finally, there is a `ppp` option which may eventually enable TLVC to communicate externally via `ktcp` and `TCP/IP`. Again the master config file has examples. See also the commented out options in the sample config file below.

- The ROM files included in this config works for TLVC, many others (such as the Minix1 package) don't.
- The beauty of the UI is that it enables easy configuration changes - and debugging, even breakpoints. The important commands for initial testing are
```
di file drive --> ´di ../../tmp/fd144.img 0'   <--- 0 is floppy 0, 1 is floppy 1, 128 is hd0, 129 is hd1 etc.
boot 0    <----- set which drive to boot from, see above
g         <----- go, run start whatever
h         <----- Help
```
- Type `control option` to release the cursor from the terminal window
- Type `ESC Q` in the terminal window to exit
- There are many important commands and functions for testing and debugging, these are needed to get started.
- As a first run - with the setup above, just type 'g' to boot Minix 2, see how it runs. Then quit, change the floppy manually and boot from a TLVC floppy.
<img width="642" alt="Skjermbilde 2022-09-06 kl  16 01 33" src="https://user-images.githubusercontent.com/3629880/188655313-1c42739b-7666-4646-8397-efbea477f53c.png">

A working config file for TLVC (booting from floppy):
```
# pce-5160.cfg

path = "."
path = "rom"

system {
	model = "5160"

	boot = 0
	rtc  = 1
	memtest = 0
	floppy_disk_drives = 2
	patch_bios_init  = 1
	patch_bios_int19 = 1
}

cpu {
	model = "8086"
	speed = 4
}
ram {
	address = 0
	#size    = 704K
	size    = 640K
}
load {
	format  = "binary"
	address = 0xf0000
	file    = "ibm-xt-1986-05-09.rom"
}
load {
	format  = "binary"
	address = 0xc8000
	file	= "sms-hdc-1986.rom"
	#file	= "ibm-hdc-1985-10-28.rom"
	#file    = "dtc-hdc-1988-05-31.rom"
}
rom {
	address = 0xf0000
	size    = 64K
}
rom {
	address = 0xc8000
	size    = 32K
}
terminal {
	driver = "sdl"

#	escape = "CtrlRight"

	scale      = 1
	border     = 0
	fullscreen = 0
		
	mouse_mul_x = 1
	mouse_div_x = 1
	mouse_mul_y = 1
	mouse_div_y = 1
}
terminal {
	driver = "x11"
#	escape = "CtrlRight"
	scale = 1
	mouse_mul_x = 1
	mouse_div_x = 1
	mouse_mul_y = 1
	mouse_div_y = 1
}
terminal {
	driver = "null"
}
video {
	device = "cga"
	font   = 0
	blink  = 30
}
video {
	device = "mda"
	color  = "green"
	blink  = 30
}
speaker {
	volume      = 250
	lowpass     = 8000
	sample_rate = 44100
#	driver      = "oss:dev=/dev/dsp:lowpass=0:wav=speaker.wav:wavfilter=0"
	driver      = "sdl:lowpass=0"
}
serial {
	uart      = "8250"
	address   = 0x3f8
	irq       = 4
	multichar = 1

#	driver = "null"
#	driver = "posix:file=ser1.out:read=ser1.out:write=ser1.out"
#	driver = "pty:symlink=ser1"
	driver = "stdio:file=ser1.out:flush=1"
#	driver = "tcp:port=5556"
#       driver = "tcp:port=5555:telnet=1:telnetinit=1:usectl=1"
#	driver = "tios:file=/dev/ttyS0"
#	driver = "ppp:if=tun0:host-ip=192.168.2.1:guest-ip=192.168.2.10"

}
serial {
	uart      = "8250"
	address   = 0x2f8
	irq       = 3
	multichar = 1

	driver = "stdio:file=ser2.out:flush=1"
}
parport {
	address = 0x378
	driver  = "stdio:file=par1.out:flush=1"
}
parport {
	address = 0x278
	driver  = "stdio:file=par2.out:flush=1"
}
fdc {
	address  = 0x3f0
	irq      = 6

	drive0   = 0x00
	drive1   = 0x01
	drive2   = 0x02
	drive3   = 0x03

	accurate = 1
}
hdc {
	address = 0x320
	irq     = 5

	drive0  = 0x80
	drive1  = 0x81

	switches  = 0xf
# 0x0f is good for SMS 10MB 305/4/17 (type 15)
	switches  = 0x0
# 0 is good for the IBM HDC BIOS
	#switches  = 0x61
# 61 set drive 0 to type 4 with the DTC HDC BIOS
	#switches  = 0xa5
}
disk {
	drive    = 0x00
	type     = "auto"
	file	 = "../../tmp/fd1440.img"
	file     = "fd0.pfdc"
	file     = "fd0.img"
	optional = 1
}
disk {
	drive    = 0x01
	type     = "auto"
	file     = "fd1.pfdc"
	file     = "fd1.img"
	optional = 1
}

disk {
	drive    = 0x02
	type     = "auto"
	file     = "fd2.pfdc"
	file     = "fd2.img"
	optional = 1
}

disk {
	drive    = 0x80
	type     = "image"
	file = "../../tmp/venix.raw.disk.oct2020.img"
	c = 980
	h = 5
	s = 17
	#file     = "hd0.pimg"
	#file     = "hd0.qed"
	#file     = "hd0.img"
	#cow      = "hd0.cow"
	optional = 1
}

disk {
	drive    = 0x81
	type     = "auto"
	file     = "hd1.pimg"
	file     = "hd1.qed"
	file     = "hd1.img"
#	cow      = "hd1.cow"
	optional = 1
}

```
