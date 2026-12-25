While QEMU is the most available and generally easiest to use emulator for TLVC, the system works well with many different x86 emulators. Here are some experiences, tricks, tips and advice about some of them.

# QEMU

QEMU is a monster and a wonder combined in the same package. Having been in continuous development for more than 2 decades, it covers an incredibly wide base of hardware, architectures, systems and options, it's an easy choice as the default for TLVC. A script (`qemu.sh`) for boot QEMU with a TLVC image file is included in the distribution and may run out of the box. You may need to configure it somewhat though, to suit your setup and needs. The script is heavily documented and hopefully mostly self-explanatory.

Make sure your QEMU instance is reasonably up to date. Run `qemu-system-i386 -version` to check. Version 10 or newer is fine. Older will likely work too, but newer is better - and options evolve over time and become deprecated.

The script is set up for MacOS and will likely work on Linux if SLIRP networking is enabled (or networking disabled). As shipped, the script assumes ´shared networking´ on MacOS (unless the OS is older than Catalina, in which case SLIRP will be chosen automatically). It's better, simpler and more flexible than SLIRP, but it does require some preparation on the host side. Which means that the first time you run the script after installation, it will most likely fail - with a warning.

While there are several ways to set up your Mac host for shared networking, using `socket_vmnet` is the simplest.

Start by ensuring you have the latest version of QEMU. If installed via `homebrew` (recommended), update QEMU by issuing the `brew update qemu` command. Second, install `homebrew`'s `socket_vmnet` service, which enables access to shared networking without running QEMU with extra privileges:
```
brew install socket_vmnet
sudo brew services start socket_vmnet
```

Then, install a privileged service to handle vmnet access on the Mac, like this (copy and paste the entire section):
```
BREW_PREFIX="$(brew --prefix)"

sudo tee "/Library/LaunchDaemons/io.github.lima-vm.socket_vmnet.shared.10.plist" >/dev/null <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://apple.com">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>io.github.lima-vm.socket_vmnet.shared.10</string>
  <key>ProgramArguments</key>
  <array>
    <string>${BREW_PREFIX}/opt/socket_vmnet/bin/socket_vmnet</string>
    <string>--vmnet-mode=shared</string>
    <string>--vmnet-gateway=10.0.2.1</string>
    <string>--vmnet-dhcp-end=10.0.2.100</string>
    <string>--vmnet-mask=255.255.255.0</string>
    <string>${BREW_PREFIX}/var/run/socket_vmnet.shared.10</string>
  </array>
  <key>RunAtLoad</key>
  <true/>
  <key>KeepAlive</key>
  <true/>
</dict>
</plist>
EOF
```

Here we've chosen to use the same address range as is the default when using SLIRP. You can choose whatever private IP segment you like. This choice is convenient because the TLVC host is already set up to use this address range. When TLVC gets DHCP, it doesn't matter that much. 

Then start the service:
```
sudo launchctl bootstrap system "/Library/LaunchDaemons/io.github.lima-vm.socket_vmnet.shared.10.plist"
```

That's it. You never have to worry about it again. It restarts with the system when you boot. If you should need to stop the service, us this command:
```
sudo launchctl bootout system "/Library/LaunchDaemons/io.github.lima-vm.socket_vmnet.shared.10.plist"
```
To delete the entire service, this is how:
```
sudo rm "/Library/LaunchDaemons/io.github.lima-vm.socket_vmnet.shared.10.plist"
```

Again, read the configuration details in the `qemu.sh` script itself to get a configuration that fits with your needs.

And finally, there are bugs in QEMU like in all software. It's a huge software system and bugs to pop up, even when running relatively simple workloads like TLVC. Such bugs are incredibly hard to pin down because there are so many layers of software involved. During the development of ELKS and TLVC we have 'met with' some of them, and built workarounds. For an example, check TLVC issue #76. 

Why build workarounds, why not just get them fixed? That would be ideal. It's also a longshot. Creating a workaround means 'eliminating the trigger', IOW ensuring that the situation causing the problem does not occur. The exact bug may - and in complicated cases will - remain unknown. A however, require knowledge of exactly what the bug is, how it is triggered and more. For a software system the size of QEMU, this is a huge project in itself - even after spending weeks or months finding the problem and creating the workaround.


# UTM - Universal Turing Machine
A truly incredible app for MacOS and IoS, one that can completely replace Parallels, VMWare, VirtualBox and more. Check out [getutm.app](https://getutm.app) for details. Run full-blown Linux and Windows 11 with full graphics and GUI support on the Mac, faster and simpler than most of the commercial alternatives. And certainly more flexible.

In our setting, just running TLVC, UTM may seem like an overkill but it does come with some advantages that makes it an attractive alternative to running barebones QEMU. GUI configuration is one of them. Using shared networking without the extra setup discussed above is one. Ease of testing various hardware configurations is another. All of these mostly because the UTM app creates the QEMU subcommands and the environment needed.

Here are some practical tips getting TLVC going with UTM:
- Create a virtual machine from the 'other' button in the startup menu (no Linux, macOS, windows)
- Choose the ancient type of hardware ('pc'), small memory (16M is fine, 32M is excessive ): i440FX etc. - architecture 386. Standard network settings and give it a TLVC disk or floppy image.
- It boots, but there is no input. Stop the image, go to the UTM window. Rightclick on the virtual machine instance in the left panel and click edit.
- Under the QEMU tab on the left in the popup, deselect everything, then select 'Force PS/2 controller' to get the keyboard working
- Move to the 'input' tab and deselect USB.
- Save and restart the instance. The keyboard should now be working ok.
The network may still not be working though. Check these settings:
- Keep in mind that there is still only one ISA network interface available on QEMU, the `ne2k`. The UTM menu is confusing in that regard by listing all available interface types, but not which bus they support. 
- The QEMU default settings for the `ne2k` are 0x300/9 for address and IRQ respectively. If any of them are different on your TLVC image, either change the `/bootopts` setting on the instance or go to the command line additions setting in UTM:
    - Click the last option on the QEMU menu - 'Use Custom Arguments' (instance cannot be running).
    - That opens up a dialog that 1) shows the entire command line for starting qemu with the current settings, and 2) an option to add stuff to that command line. Click the mentioned option, then move to the 'Arguments' item that suddenly showed up under QEMU in the left sidebar.
    - Note that the docs calls this a 'debug feature' that may not exist in the future.
    - Add the required settings for the ne2k interface, like `-global ne2k_isa.irq=12` or `-global ne2k_isa.ioaddr=0x300`.
    - Close and save. 

The default network setting is SLIRP, not ´shared networking´. You may want to change that for the reasons discussed under QEMU above, and UTM makes that relatively easy for you. It's really easy. In the network settings, change from 'Emulated VLAN' to 'Shared Networking'. That's it. The TLVC instance will now have the network 192.168.64.0/24 available to it and full access inn and out, no port forwarding. If TLVC has DHCP (not yet), this would be fine. Now however, we need to change the scripts inside TLVC (`/etc/net.cnf`) from the default 10.0.2.x network to this Mac-specific network. Not a big deal, you can oot it once and it sticks - until you pull a new release or version of the system from GitHub.

A different and more flexible approach is to change the default network. There are two ways to do this. One 'global', which entails changing the MacOS settings once and all is good. Or - if that's too dramatic (there may be other subsystems on the machine with dependencies on the shared networking facility), the change can be made 'inside' UTM.

For the first alternative, this is the script:
```
sudo defaults write /Library/Preferences/SystemConfiguration/com.apple.vmnet Shared_Net_Address -string "10.0.2.2"
sudo defaults write /Library/Preferences/SystemConfiguration/com.apple.vmnet Shared_Net_Mask -string "255.255.255.0"
sudo defaults write /Library/Preferences/SystemConfiguration/com.apple.vmnet DHCP_End_Address -string "10.0.2.254"
```
The network mask isn't strictly required since it's the same as before, but included for completeness.

To revert back to Apple's defaults later, simply delete that plist with `sudo rm /Library/Preferences/SystemConfiguration/com.apple.vmnet.plist` while no VMs are running.

The per-instance variant - which may be preferable since it does not touch the system's general settings - means removing the network interface from the UTM GUI and adding the network parameters (command line) 'manually', like we did with the NIC settings above:

- Remove any `-global` NIC settings from above if any
- Add this to the argument list as described above (you may not need the irq-setting):
```
    -device ne2k_isa,irq=12,mac=7A:CF:8F:F6:0A:A2,netdev=net0
    -netdev vmnet-shared,id=net0,start-address=10.0.2.2,end-address=10.0.2.254,subnet-mask=255.255.255.0
```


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
