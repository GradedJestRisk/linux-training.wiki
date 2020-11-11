List 
- pretty-print system overview : <code>inxi -SM </code> (**S**ystem **M**achine)

<pre>
System:    Host: OCTO-TOPI Kernel: 5.9.6-050906-generic x86_64 bits: 64 Desktop: N/A Distro: Ubuntu 20.10 (Groovy Gorilla) 
Machine:   Type: Laptop System: HP product: HP EliteBook 850 G5 v: N/A serial: <superuser/root required> 
           Mobo: HP model: 83B2 v: KBC Version 04.53.00 serial: <superuser/root required> UEFI: HP v: Q78 Ver. 01.03.00 
           date: 07/18/2018 
</pre>

- list devices (internal & external) : <code>sudo lshw -short></code> (**L**i**s**ter **H**ard**w**are)
<pre>
H/W path               Device           Class          Description
==================================================================
                                        system         HP EliteBook 850 G5 (3JX18EA#ABF)
/0                                      bus            83B2
/0/1                                    memory         64KiB BIOS
/0/7                                    memory         16GiB System Memory
/0/7/0                                  memory         8GiB SODIMM DDR4 Synchronous Unbuffered (Unregistered) 2400 MHz (0,4 ns)
/0/7/1                                  memory         8GiB SODIMM DDR4 Synchronous Unbuffered (Unregistered) 2400 MHz (0,4 ns)
/0/d                                    memory         256KiB L1 cache
/0/e                                    memory         1MiB L2 cache
/0/f                                    memory         8MiB L3 cache
/0/10                                   processor      Intel(R) Core(TM) i7-8550U CPU @ 1.80GHz
/0/100                                  bridge         Xeon E3-1200 v6/7th Gen Core Processor Host Bridge/DRAM Registers
(...)
/0/100/14/0/1/4/2                       multimedia     Audioengine HD3
(...)
</pre>