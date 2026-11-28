## Intro
Since mid-2026 TLVC has - in addition to everything else - been a software development platform. An OS and a platform with a complete set of  'standard Unix' development tools: Compilers, linker, library tools and 'auxiliary' tools like make, yacc, awk, etc. This availability changes the character and the usage of TLVC. How this change came about is documented elsewhere. This Wiki is a user manual for the TLVC development tools.  
  
**The caveats**  
While the toolset is complete as in 'equivalent to a Unix V7 system', there is an important caveat to be aware of: The C compiler is K&R 'standard', not ANSI. This means a number of constructs and capabilities we take for granted are not available. Like 'void' types, like in-line function argument declarations, like '//' comments, like 'defined()' and more preprocessor constructs. This is an unfortunate fact of the tools' origin. It's also a dynamic: It will change over time. As the first version of this document is prepared, a tool is in development to handle some of these 'deficiencies'. This tool will never be 'complete' as in making the toolkit ANSI compatible, but it will auto-convert an increasing number of ANSI extension and it will flag others, making porting easier.  
  
More about the tool later in this Wiki.  
  
There are other age-related differences to be aware of too. Tools like `make`, `yacc` and `lex` have evolved tremendously over the years. Today's versions have capabilities that were totally out of reach back in the 70s and early 80s, making today's source files incompatible with the old tools. For some tools this incompatibility goes both ways. Bison, which replaced `lex` long ago, does not understand much of a `lex` input file. Etc.   
  
Being aware of these differences is important as you start using the tools: While the differences may seem like major weaknesses initially, they are in fact enablers. Keep in mind why TLVC and similar low end 16 bit systems have never had such tools: They are too resource strained. There is not enough memory, CPU capacity etc. Because today's tools are naturally bloated. The limitations of yesteryear is the environment in which the Unix V7 toolkit was created. Now they are available here - on TLVC. It's great.  
  
### About this Wiki  
This Wiki is a user manual, not a man page. The latter lists and explains all options, error messages and usage of individual tools in short form, a fast reference. The user manual is the 'how to'. It puts the tools into context, explains what works, what does not and why, provides recommendations and in some cases technical discussion, examples etc. It get's you started - literally.  

### Documentation
While most of the Venix/86 specific documentation is lost, the complete set of manuals for the DEC/Pro version of Venix is [available](https://oldvcr.blogspot.com/2025/03/more-pro-for-dec-professional-380.html). Most of the content in this manual set applies to Venix/86. Also, there are many specific references to 'Rainbow/Venix' which for all practical purposes means 'Venix/86' (the DEC/Rainbow was an 8088 based machine).

No on-line man-pages are available for any Venix variant, but some have been converted from the mentioned manual set. These are located in the `/usr/vman` directory in the distribution and may be rendered using the Venix `man`-command, not the TLVC `man`-command (because these man-pages need `nroff`). Note that the Venix `man`-command does not include a pager, you need to add that manually.
  
## Getting started  
Venix/86 compatibility is the enabler for the development tools. As of late 2026 such compatibility is optional in TLVC, a menuconfig option. That is not likely to last. The 'load' imposed by the Venix/86 (V7 for short) shim layer is a mere 2.8kbytes, likely less than 2.5k when tuned.  
  
When enabled (CONFIG_COMPAT_V7), the kernel will include compatibility and the HD images created by the build process will include the V7 tools: Binaries, libraries, include files, configurations, tools, some source files and more. Floppy images are not affected.   
  
When logging in as root on the system, PATH settings are already set up for the new environment. All files are located in the /usr directory tree, mostly in the same places as on a Venix or V7 system. Exceptions are `/bin/ld` and `/bin/as`, both hardcoded to `/bin` in the `cc` command.  
  
## Compiling C code  
The C compiler tools will appear very familiar to any developer - both components and usage. Check the man-page for details.  
- `cc` - the front end  
- `cpp` - the preprocessor  
- `c0` - the compiler itself, as opposed to it's predecessors it's a one-pass compiler  
- `copt` - the optimizer  
- `as` - the assembler with a somewhat weird, but understandable syntax  
- `ld` - the linker  

Less known to younger developers is `lint`, which is also included. `lint` does a more thorough check on C sources than the C compiler and is really useful in this environment. The functionality of `lint` has long since been folded into the C compiler itself.
  
Then there are the libraries in `/lib` and `/usr/lib`, and the include files in the usual places.  
  
The basic command line options are equally familiar:  
- `-c` to save the object file, skip linking  
- `-O` to invoke the optimizer - no number/level, there are no 'optimization levels'  
- `-o` to specify the name for the linked binary  
- `-S` to create an assembly file  
- `-l` for additional libraries  
- `-D` and `-U` for command line (un)defines  
- `-I` (cap-i) for additional include paths  
- `-P` for leaving the preprocessed output in a .i file  
- `-f` to generate 8087 instruction, the default is to use forward floating point in link the math library  
  
All pretty much standard stuff, and this is where the interesting part begins. As discussed elsewhere ([Vintage Computing: Dissecting Venix/86](https://medium.com/@mindset3/vintage-computing-dissecting-venix-86-f8a9467e0a40)), 5 different 'binary-types' or 'memory-models' are supported. Reading the available manuals/manual pages does not paint the complete picture - or provide any recommendations. Further and equally important, TLVC has capabilities and limitations not present on a Venix system. First, the basics, using command line examples:  
- `cc -o hello hello.c` will create the `hello` program in a single segment (tiny model) with 8k stack located at the top of the segment growing down. The heap can grow till it meets the stack and the OS will terminate the program if that happens. Stack safe. At runtime a full 64k will be allocated. The `chmem` program may be used to change the size of both stack and heap, just like native gcc-built binaries, except there is only one segment.  
- `cc -i -o hello hello.c` will create a split I&D binary, layout exactly like a standard native binary, except that the stack default size is 8k and the heap is whatever is left between the top of data (bss) and the bottom of the stack, just like the tiny model above. Again `chmem` may be used to set the stack and heap size after linking. If the program is too big to be 'tiny', small is selected automatically.  
- `cc -z -o hello hello.c` will build a tiny model binary with 8k stack located low, below the text stretching to zero. Stack checks will be added to every function call, which will trigger a trap (and subsequent program termination) if the stack level is lower than 128 bytes. Again, stack safe. The stack size cannot be changed - not at compile time and not later. In order to change the stack size, manual linking is required, see below. The heap can grow to the end of the segment unless reduced using the `chmem` command. The default memory footprint is 64k - a full segment.  
- `cc -z -i -o hello hello.c` changes the above to split I&D (small memory model). Otherwise the build is the same, including the fixed stack size located at the bottom of the data segment, the stack guard code and the ability to change the stack size with manual linking.  
- `cc -m -o hellobig hellobig.c` will - if the generated code exceeds 64k - build a code mapped (described in [Vintage Computing: Dissecting Venix/86](https://medium.com/@mindset3/vintage-computing-dissecting-venix-86-f8a9467e0a40)) binary with split I&D. If `-m` is used for a smaller binary, the compiler will complain. If not present and required, it will also complain. If linking separately, the `-m` option is required by the linker too. Otherwise the binary behaves like other split I&D programs with regad til stack placements and the use of `chmem` for seize tuning.  
  
All these variants, which one to use when? While there are no strict rules, there are some more or less obvious factors to take into account.  
- The code mapped variant is really a no choice situation. Heap and stack choices follow the guides below.  
- Tiny model means no shared text. Use only if the program is small enough and the chances there will be more than one instance running at any one time is small.   
- Otherwise use small (split I&D). When combined with `chmem` tuning, there is no resource benefit to using the tiny model. For fast turnaround (no `chmem`), using tiny is smaller, never exceeding 64k.  
- Which stack model to use is more interesting. All Venix utilities use low stack (only a few include the stack guard, see below how that's done). Venix does this because the system doesn't preallocate heap. With the stack out of the way (as in 'not above the heap'), the data segment is open-ended, and heap allocated if/when needed. If the requested memory is not available, Venix uses 'expansion swap' to fix it. TLVC doesn't have that (yet) and preallocation is required. This means that stack location doesn't matter all that much. But, since low stack means the stack size is fixed at link time, while high stack means size can be adjusted at any time, like 'native' binaries, the latter makes life easier. Keep in mind though that this eliminates the ability to use the stack trap feature, which is more reliable than using heap expansion to catch stack growth.  

### The Optimizer
The code optimizer (`/lib/copt`) is one of the largest pieces of code in the Venix. Not documented anywhere, its working remains a mystery - until someone takes the time to compare unoptimized and optimized code. It is assumed to be a peephole optimizer - and probably is, but its size and speed (actually slowness) indicates there is more. Invoking it increases the compile time for a medium size program by a factor of 5.3 on average, which means 'avoid until done testing'. Example: Running `make` on V7 `troff` without optimization on QEMU takes 42 seconds, with optimization 3:55, almost 4 minutes. 

While a large program, the optimizer makes very limited use of the heap (nominally 5k bytes), which is typical for most V7 programs. They use disk files instead, reducing memory-footprint to a minimum. This explains at least part of the slow speed.

How efficient it is remains to be seen (test results coming). In terms of code size, a 10% reduction seems to be about average.
  
### Linker tricks  
The linker (`ld`) is hiding behind `cc` most of the time. But there are occasions in which using the linker directly is needed. The most obvious case is related to the low stack option:  
- When using the `-z` option to get low stack as described in the examples above, the stack is fixed at 8k and the stack guard code is automatically included.  
- When manually linked (compile to object file using the `-c` option), the low stack can be set to any size and the stack guard code can be omitted:  
    - Compile without the `-z` option, and there is no stack guard code. 
    - You can still use `-z` to tell the linker to place the stack low, and - if desired - set the stack size using `-z#` where `#` is the stack size. 
    - If there is no `#`, the default 8k stack size is used. 
- The linker has options that allow the base address for text, data and bss regions to be specified. It's not obvious in which cases this may be useful.   
- The `cc` front end works as a 'pure' linking command if there is nothing on the command line that needs compilation. This means that while `cc -z4096` to get 4096 bytes of low stack will fail if the compiler (`c0`) is involved, it will succeed otherwise. Using `cc` like this is much easier than using `ld` because you don't have to worry about standard/default libraries.

These and more options are detailed in the man-page.
  
## The assembler  
The Venix/86 assembler was never properly documented. The syntax is a mix of AT&T (gcc) and Intel (obviously inherited from the PDP-11 with minimal adjustments), and quite a few instructions are simply not available (meaning 'use .data and hex code instead'). Which is what some of the low-level Venix/86 drivers do. The assembler takes no options.  

The man-page offers a minimum of insight into the assembler syntax and 'peculiarities', check it out for more details. in the meanwhile, here's an excerpt (from the Venix/PRO as manual page ('Rainbow/Venix' is the same as 'Venix/86')). Note that the operand order is Intel, not gcc - dst first, src after:  
```  
Compiler additional assembler documentation is not provided for  
RAINBOW/VENIX. The following brief notes are provided for users  
who insist in writing assembly code; further details must be gleaned from  
assembler listings produced by the C compiler.  

The basic RAINBOW/VENIX assembler syntax is: 
 
label: op[b] [dst/src][,src] | comments  
where *dst/src* take the form:  
reg:		ax,bx,cx,dx,bp,si,di,sp and also h,l for x  
constant:       * for byte or # for word with normal C constants  
memory:	        label  
index:	        * number (reg) or # number (reg)  
indirect:	(reg) except no (bp)  
  
Several relevant pseudo ops:  

| .text  |                   | text or code space |
| .data  |                   | data space         |
| .comm  | name, size        | BSS space          |
| .globl | name              |                    |
| .word  | constant [, ... ] |                    |
| .byte  | constant [, ... ] |                    |
  
The input and output instructions are:  
*IN*           reads a byte from port address specified in DX register into AL register.  
*IN portaddr*  reads a byte from specified port address into AL register.  
*OUT*          writes a byte from the AL register to the port address specified into the DX register.  
*OUT portaddr* writes a byte from the specified port address into the DX register.  
```
  
  
## Utilities  - using the tools
Using `make`,  `ar`, `nm` and more  

Because of the differences in memory management between TLVC and Venix (discussed elsewhere), Venix binaries 'out of the box' are memory hogs. The data segment always occupies 64k bytes. This means that running `make`, which may run another `make`, which runs `cc` which in turn runs one of `cpp`, `copt` etc. amounts to a lot of memory. On top of that, if the `makefile` contains wildcards ('*'), the shell will be invoked to expand them. The TLVC shell (`ash`) is 73K alone.

This means that with networking running and buffers located in main memory, a `make` may fail - immediately or eventually. 
Adjusting heap allocations helps a lot. `cc` uses no heap, and can safely be adjusted to 2k heap. `copt` uses typically 5120 bytes of heap but occasionally more, use 10k to be on the safe side. Similarly, `make` uses 5120 bytes, safely adjusted to 6k. The binaries distributed with the system are adjusted accordingly. Here's the list:

- `cc`: heap 2k, save 51k
- `make`: heap 6k, save 22k
- `copt`: heap typically 5k, occasionally more, set to 10k, save 9k
- `sh`: heap 8k (defined in the source as max), save 48k. `/usr/bin/sh` is interesting in this context because it's much smaller than the native `sh`. So changing the PATH so `make` uses the Bourne shell instead of `ash` is a viable option.
- `c0`: Uses all the memory it can get
- `as`: Uses all the memory it can get
- `cpp` has been ported, it's a native TLVC app clocking in at 42k bytes total. (The Venix `cpp` with heap reduced to 4k, default 8k stack clock in at 66k.)
- `lint`: TBD

With these adjustments and a maxed out memory configuration (UMB, HMA kernel, XMS etc.) running two parallel `make`s and networking concurrently works fine - even with the native shell. 

The difference in size between the ported and Venix-native `cpp` is interesting: 24k up is 50% up, but it's not a reliable metric for compiler 'quality'. The major part of the difference is in bss-size (20k vs 36k), which means that the Venix version uses static allocations more than (the typical V7) disk buffers for processing. The difference in code size is still significant though, 10.5k vs. 14.7k, making porting applications when possible and low-threshold attractive. `make` itself (from V7) is a candidate in that regard, but needs a rewrite to handle modern (ascii-based) archive headers instead of the original (V7) binary ar-headers. This rewrite has already been done with `ar` as part of the Venix syscall-layer development - not a big deal. The difference in sizes are about the same - 8k vs. 13.5k for the text.

## Compiling Fortran77 code  
No documentation is available specifically for the Venix/86 Fortran compiler. What we have is the DEC/PRO man-page (included in the distribution, use with caution) and (limited) practical experience.

The `f77` Fortran compiler front-end works pretty much like `cc`, including most arguments, including `-O` and `-f`. Some notable exceptions:
- `-z` will tell the linker to place the stack low, but will not add stack traps to the code.
- `-C` will include code that checks array boundaries.

If given a C-language (.c) on the command line, `f77` will run the C compiler as if it were `cc`, typical Unix style behaviour. `f77` will also handle `ratfor` and some other variants implicitly, check the man-page. 

`f77` is a two-pass compiler and requires significant memory to run (pass1 is a code mapped binary). The entire f77-library becomes part of the binary, which means the text size will always exceed 22k. 


## Using Basic  

Venix Basic is a slightly scaled down version of the at the time famous Basic interpreter from the University of British Columbia. It is ANSI compatible, has no graphics, somewhat limited PRINT USING capabilities, but other than that seems to run just fine.

Being older than the Basic interpreter already included with TLVC, which its based on Robin Edwards' ArduinoBASIC and includes (some) graphic capabilities, it is likely not very useful. It does run the `Eliza.bas` program included with Edwards' Basic.

Documentations is sparse, but being ANSI compatible, that's OK. There is a 9 page man page in the Venix/PRO manual and there is a complete language manual available at [UBC](https://www.cs.ubc.ca/sites/default/files/tr/1975/TM-75-06.pdf).

<img width="695" height="911" alt="Skjermbilde 2026-10-13 kl  13 59 04" src="https://github.com/user-attachments/assets/dc5b9051-af10-41a8-a44b-53ea823febd6" />

A `basic.help` file is included in the `/usr/lib` directory:
```
Help information for UBC Basic:

!       cmd     issue system command "cmd" (e.g. !who)
auto    L1,L2   provide line numbers starting at L1, increment of L2
bye             exit from basic
catalog         list files in user's catalog (directory)
clear           clear stack + clear vars
clear   stack   clear execution stack
clear   vars    clear variable symbol table
del     L1,L2   delete lines between L1 and L2
dump            print out current variable names
edit            use system editor on program
help            print out help file
list    L1,L2   list program between lines L1 and L2
load    file    load the program from "file"
merge   file    merge "file" with existing program
old     file    load the program from "file"
renumber L1,L2  renumber program starting at L1 with increment L2
run     L1      start program running (at L1)
save    file    save the current program in "file"
scr             scratch the program, variables etc.
timeoff         turn off run command timing
timeon          turn on run command timing
unsave  file    remove the file 
vars            print variable names and values
vi              use visual editor on program
```

The timing commands don't work in TLVC. The ability to easily switch to `vi` for editing is very convenient.