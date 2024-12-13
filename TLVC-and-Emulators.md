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
