Refer to the TLVC Networking Guide Wiki for a practical introduction to networking on TLVC.

## TLVC NIC driver development

_[By Helge Skrivervik/@mellvik 2024]_

TLVC inherited the general driver API from ELKS, which remains unchanged. However, there is more to a driver interface than the API itself - in particular in a system this compact: Global variables, assumptions about the environment, configuration options etc. This document discusses these 'environmental issues' - and is subject to change as the environment evolves.

Some NIC drivers have a ASM-component with functionality that partly overlap. In order to optimize and not the least to increase portability, these components are going away over time, being replaced by C code or being merged into kernel libraries. The exception being the `ne2k` driver which has significant parts implemented in ASM code and most likely will remain that way for efficiency reasons.

Default configuration settings - irq, ioport, … - for NIC interfaces (and other interfaces) are set in `tlvc/include/arch/ports.h`. These settings populate the `netif_parms`-array in `init/main.c` and are overridden by per-NIC settings from `/bootopts` at boot time. `ports.h` is not needed but the drivers.

```
struct netif_parms netif_parms[MAX_ETHS] = {
    /* NOTE:  The order must match the defines in netstat.h */
    { NE2K_IRQ, NE2K_PORT, 0, NE2K_FLAGS },
    { WD_IRQ, WD_PORT, WD_RAM, WD_FLAGS },
    { EL3_IRQ, EL3_PORT, 0, EL3_FLAGS },
    { EE16_IRQ, EE16_PORT, EE16_RAM, EE16_FLAGS },
    { LANCE_IRQ, LANCE_PORT, 0, LANCE_FLAGS },
};
```
`tlvc/include/linuxmt/netstat.h` defines the structs and macros needed by the drivers. Additionally, some drivers have their own header files for constants and macros.

Inside the driver proper, the global data are conveniently accessed via these macros:
```
extern struct eth eths[];

/* runtime configuration set in /bootopts or defaults in ports.h */
#define net_irq     (netif_parms[ETH_EE16].irq)
#define net_port    (netif_parms[ETH_EE16].port)
#define net_ram     (netif_parms[ETH_EE16].ram)
#define net_flags   (netif_parms[ETH_EE16].flags)

static struct netif_stat netif_stat;
static char model_name[] = "ee16";
static char dev_name[] = "ee0";
```

The `eths` array is defined in `tlvc/arch/i86/drivers/char/eth.c` and holds the file_operations pointers for each driver, plus a pointer to the `netif_stat` structure, which contains the interface's MAC address and statistics collected by the driver (primarily error stats). 

The `model_name` and `dev_name` are more consistently used by the networks drivers than elsewhere in the system. `dev_name` is the device name as found in the dev directory and is always the same for a given driver. The `model_name` may vary, depending on what the `_probe` routine finds during initialization. For example, the `ne2k` may report either `ne2k` or `ne1k` as the name, the `wd` driver may report `wd8003` or `wd8013` etc.

`dev_name` is also the name used for per-device configuration in `/bootopts` and may conveniently be made part of the `netif_params` struct, saving some string space.
```
…
               if (!strncmp(line,"ne0=", 4)) {
                        parse_nic(line+4, &netif_parms[ETH_NE2K]);
                        continue;
                }
                if (!strncmp(line,"wd0=", 4)) {
                        parse_nic(line+4, &netif_parms[ETH_WD]);
                        continue;
                }
…
```

### Buffer configuration for TLVC Ethernet NICs

NIC buffering is experimental in TLVC, and currently implemented only in the `ne2k` NIC driver. Given its experimental nature there are several configuration options available, allowing test/evaluation of what works and what does not. There is of course a dynamic here in that what works depends on other components of the system. The more asynchronous the IO system in general becomes, the more useful NIC-buffering becomes as it can take advantage of overlapping IO.

As of July 2024, there is little if any benefit in allocating _transmit_ buffers for NICs. Extensive testing confirms that given the typical speed/performance of the systems involved and the nature of today's networks, a transmitted packet will exit the NIC (and generate a transmit complete interrupt) almost before the write-packet routine has returned to its caller. This means (among other things) that allocating 4 on-NIC tx-buffers, as we do in the `ee16`-driver with 32k RAM, is really a waste.

The exception is really slow system, i.e. XT class systems. On such systems even the transmit buffer becomes useful thanks to the interrupt driven nature of the NIC drivers in general and the `ne2k`-driver in particular. Anything that can be offloaded to run asynchronously helps general performance. So, given the availability of memory, allocating 1 or 2 transmit buffers and 2-4 receive buffers is a good thing. The latter will augment whatever buffer space the NIC itself has and reduce the chances of NIC overruns.

The current buffer implementation offers 3 buffer strategies:
* No buffers: The driver is moving data directly to/from the requester
(via far mem-move), i.e. `ktcp`.
* Static buffers: The number of send and receive buffers specified in the
NET_OBUFCNT and NET_IBUFCNT defines are allocated statically at
compile time. The BUFCNT numbers may be 0, in which case the driver
will run as if NO_BUFS was set (except the extra code is compiled in).
* Heap allocation: Buffer space is allocated from the kernel heap, which 
is slightly different from static allocation in that memory is 
allocated only if the network is running. Memory consumption will be 
slightly higher because of the headers in the heap allocation.

When HEAP allocation is used, the # of buffers may be set in `/bootopts` via
the `netbufs=` directive. `netbufs=2,1` means 2 receive buffers, 1 transmit
buffer. The kernel will not do sanity checking on the `netbufs=` numbers,
so it's entirely possible to make the system unbootable by requesting too many
buffers. 2,0 or 2,1 are reasonable choices for regular usage, the default (set in `tlvc/arch/i86/drivers/net/netbuf.h`) is `2.0`. Again, zero is
a valid selection and will turn off buffers entirely.
When using heap allocation, a header strucure per buffer is also 
allocated from the heap, 6 bytes per buffer.

AGAIN: zero buffers is always a valid choice - which complicates the driver 
somewhat but makes benchmarking much more convenient.