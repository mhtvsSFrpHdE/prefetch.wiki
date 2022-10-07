# Frequently asked questions

## Can I use source code for...

Start from 1.3 (not include 1.3), source code publish under "JDBM License" together with AGPL.  
See https://github.com/mhtvsSFrpHdE/jdbm-license/blob/main/LICENSE_JDBM  
You can either choose AGPL version or convert JDBM to compatible with what you are using.

## This is file based, how to selective cache virtual machine disk file or database?

For virtual machine, deploy prefetch instance inside each of it.  
For database, good luck with some SSHD solutions.

## Any good tips for using SSHD?

Turn off Windows prefetch can bring better SSHD cache hit:  
Windows prefetch is a black box and very not configurable.

With prefetch turn on, until disk idle, 7 GB were read from HDD.  
With prefetch turn off, only 2.8 GB were read.  
Less total read often let SSHD algorithm runs better for what data are really commonly used.

By my experience, Windows prefetch just fill RAM cache with some trash that I never used.  
For example, my Firefox program never being cached by prefetch:  
Even this is the most commonly open-close-open-close program on my computer.  
Each time I feel I need Firefox, Windows always read it from HDD and slow.

You may improve cache hit rate from 60% to 89% by turn it off   
on a 60 GB used space partition with 12 GB SSD cache.  
To do this, simply disable "SysMain" Windows service.  
I don't see any side effect on my gaming PC even two months has passed.

## HDD ultimate performance guide

It has been years, and I'm sure no other people have summarized how one can make the HDD go faster.  
For HDD, it's always good to get "less random read". There is no magic, but simply:

- Enable file system compress to reduce total read amount
- Defrag file system fragment to make file more continuously

However, misuse the tools do can bring bad overall effect to make one to questioning its role.

### Compress

To go fast, less read is a good idea, so NTFS compress become a common opinion.  
That is, in single user PC, pay CPU performance to exchange disk performance.  
However, due to the actual implementation, NTFS compress not perform good by default,  
and brings a lot of misuse, for example, the terrible idea to compress the entire system drive.

To use a tool good, first to know the tool.  
NTFS compress use `Lempel-Ziv` by default read/write compress.  
Recently, `XPRESS4K (fastest and default value)`, `XPRESS8K`, `XPRESS16K` and `LZX (most compact)` were introduced  
for "CompactOs", the new fancy stuff, but these new algorithms not support in-place modification.  
That means if a file is modified, you need to run compact command again on that file,  
or it remains uncompressed.

Most of the software today are updated frequently,  
so unless the new stuff adds in-place modification support,  
default `Lempel-Ziv` is the only choice.  
This algorithm split file to 4K block to do compression,  
during the process, a whole file is heavy fragmented.  
And NTFS compress won't clean the mess, if you use the file directly,  
it can be a nightmare for your HDD to work.  
That is why people clarify NTFS compression go slower instead of fast.  
See defrag section to know how to fix this.

Before defrag, a newly compressed file continuously read is limited to about 12~25 MB/Sec.  
After defrag, read increased to 175 MB/Sec, but write still limited.  
Ultradefrag report the file is 24030 fragmented.  
If you have a ram disk image, or some file modifies commonly,  
no compress on the file is faster.  
The file never going to modify is good to compress like Qt and boost library.

To measure you are actually benefit from compression,  
do compress and defrag, clear the standby ram and do test,  
can either copy to another disk, or open software.  
Look at the task manager, if disk utilize go to 100%, you are good to go.  
If disk utilize not go to 100%, then it's the disk to wait CPU,  
in this case, your CPU is weak, do not enable compression.

I have a fancy idea that is do `XPRESS4K (fastest and default value)` to each file,  
once they got a modification, they will be uncompressed,  
and never compress anymore to avoid future write fragment.  
But this idea is not yet tested.

For more information about new compress algorithm, see:  
https://github.com/IridiumIO/CompactGUI/wiki/Important-Information  
You may also find the software is useful:  
https://github.com/IridiumIO/CompactGUI

### Defrag

Good modern defrag algorithm will move files under same folder along together.  
The means files not just more continuously, but also more "neighbor".  
Assume one software install to one folder, when HDD working on the software,  
after reading a file at "home", 2nd file no need to grab from two miles away,   
then back to home to grab the 3rd one.  
After defrag, disk read/write head only need to work in a limited space, so milliseconds were saved.

A typical defrag process is expensive, either time and best to pause doing things.  
Lucky, you can find software Diskeeper, which is:

- Defrag only few files a time
- Defrag from time to time
- Only defrag when system is idle

The one not designed to completely remove fragment, you also need UltraDefrag 7,  
first, use Diskeeper "Action\Perform manual operation" to defrag,  
then use UltraDefrag "Defragment only (F6)" to clean up the rest of the fragments.

### Test result

The prefetch software has a timer, on defragmented, no compression drive,  
Firefox takes about 50 second to load, after compression and **DEFRAG**,  
timer says `Idle, Time: 28.27 Sec`.

## Compare to other solutions

### For SSHD software like (sort by name)

- AMD StoreMI/FuzeDrive
- Intel CAS
- PrimoCache

Disadvantages:

- These software count disk usage frequency by sector,<br>
  and usually you can't specify what to hold in cache: this process rely on algorithm.<br>
  Some are good, others just act like a joke.<br>
- For Intel CAS, it won't cache Windows system files, so startup time is still slow.<br>
  There is no way to bypass the limitation.
- Price.

Advantages:

- The good is they can load data from SSD, which is much faster than HDD,<br>
  may allow system startup faster, or may not, depending on how you use them.

### For RAMDisk software like (sort by name)

- AMD Radeon RAMDisk
- virtimus/imdisk (Open source)
- prsyahmi/GpuRamDrive (Open source)

Disadvantages:

- These software take fixed amount of RAM/GRAM to create a virtual partition even if empty.
- If install software inside it (save as image mode), once have to dismount for any reason,<br>
  can't access files until mount again.
- If not install software inside it (browser cache), you still open them from slow HDD.
- Price if you choose a commercial one.

### Special - Diskeeper DRAM caching

Disadvantages:

- No SSHD support, only RAM cache.
- Max cache size limit to 12 GB for unknown reason,<br>
  their customer support provided useless solution (say to reset default settings).
- Price.

Advantages:

- Although this one use "by sector" algorithm,<br>
  it can preload files you specified by command line.

### Special - eBoostr

Disadvantages:

- Bad cache algorithm works only 10% of the time.<br>
  For example, very prefer to cache picture jpg files, why?
- Price.

Advantages:

- SSHD support.
- Allow custom cache priority (not fully customizable...)

### Finally - mhtvsSFrpHdE/prefetch

Disadvantages:

- No SSHD support, only RAM cache.
- No algorithm, rely on manually user config.
- Not a driver level solution, rely on operating system cache mechanism.<br>
  Depending on platform, effect can differ.
- Not work well with Diskeeper DRAM caching when RAM usage \> 80%.
- Official build only support Windows platform.

Advantages:

- By use fully customized user config, indeed speed up Firefox startup.
- Work on user level so can integrate with any other SSHD solutions.<br>
  Or called custom what to cache to benefit from SSHD.
- Source code use Qt instead of platform specified API, cross-platform is possible.
- Price.
