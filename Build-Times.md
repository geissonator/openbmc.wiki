## Overview

Track build time on different computers. 

Using 5c95472e85e0cb4ab78983d12b58469a7516b59d

Building witherspoon

### Home Computer

**lscpu**
Architecture:                    x86_64
CPU op-mode(s):                  32-bit, 64-bit
Byte Order:                      Little Endian
Address sizes:                   43 bits physical, 48 bits virtual
CPU(s):                          24
On-line CPU(s) list:             0-23
Thread(s) per core:              2
Core(s) per socket:              12
Socket(s):                       1
NUMA node(s):                    1
Vendor ID:                       AuthenticAMD
CPU family:                      23
Model:                           113
Model name:                      AMD Ryzen 9 3900X 12-Core Processor

**lsmem**
Memory block size:       128M
Total online memory:      64G
Total offline memory:      0B

**Disk model: Samsung SSD 860**

#### Build from Scratch
18.35user 2.60system 29:10.22elapsed 1%CPU (0avgtext+0avgdata 37224maxresident)k
1480inputs+5704outputs (7major+19237minor)pagefaults 0swaps


#### Build with download cache, no sstate
11.44user 1.44system 26:40.16elapsed 0%CPU (0avgtext+0avgdata 33572maxresident)k
5712inputs+3080outputs (11major+10676minor)pagefaults 0swaps

