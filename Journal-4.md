Contiguous allocation: A method that basic file systems use to place files onto the physical medium, such as the tracks and sectors of an HDD. Find a file’s maximum size, the largest it can ever grow, and then allocates that much space for it in storage.
Linked-list allocation: In this storage method, each file block on disk is associated with a pointer to the next block.”
Linked-list allocation has an advantage in the form of its incremental allocation of blocks - it allows files to grow dynamically.
However, accessing the files sequentially or randomly is very difficult.
It’s also unreliable because if the pointer goes missing, that can lead to the files the pointer led to being lost.
Segment-based allocation: This method uses a segment table to allocate several regions of contiguous blocks. File headers that use this will point to a table of pairs of begin-blocks and end-blocks.
The segment-based method is flexible in that it can break up allocation into a number of contiguous disk regions, while still permitting contiguous allocation to reduce disk seek time.
However, as the disk becomes more fragmented, segment-based allocation needs a bigger table to locate piece-wise contiguous blocks.
Disk structure: Disks provide a majority of secondary storage. Disks come in the form of multi-platter disk “packs” and their structure is as follows:
Each platter has several tracks.
Each track has several sectors.
There’s two surfaces on each platter.
A cylinder is a set of tracks which are at the same track position on all the surfaces on the disk.
Disk performance parameters: Two of them are highlighted, access time and disk bandwidth.
Access time is simply how long it takes for the files to be accessed from the disk.
Disk bandwidth is more complicated. It is the total number of bytes transferred, divided by the total time between the first service request and the last transfer’s completion.
Storage Devices Overview: Storage devices are important because they hold the data we care about. Anything that we want to save onto our computers is put onto a storage device. Some people use data storage servers at their company, especially if they travel frequently. Others put their data “on the cloud,” meaning that they use a storage device accessed through the Internet.
HDD Overview: The hard drive is a popular way to store data. It can be contained inside of a computer case, or plugged into an external USB port. They store more data than flash drives, and move data faster than tape drives. Modern hard drives are upgraded frequently and can have data capacities of up to several terabytes. They operate on a series of magnetic disks.
SSD Overview: The solid-state drive is a new, more modern approach to storing data than a hard disk drive. The older ones use DRAM, while the newer ones use non-volatile flash memory. The number-one cause of hard drive failure was all the moving parts, and using an SSD fixes that issue. SSDs are quiet and produce little heat, but even more importantly they are secure, long-lasting, and fast. Compared to an HDD, an SSD is more expensive.
Hard Drive Interfaces Overview: In order to operate, a hard drive needs a set of rules. Rules that specify how many heads are on the drive, what commands the drive responds to, what cables are used with the drive, how many data bits the drive is allowed to transfer, and so on. This collection of rules makes up a standard called an interface.
Hard Drive Preparation Overview: A cluster is the smallest amount of space reserved for one file. A sector is part of a cluster of which a specific amount make up for it. And a cylinder is a set of tracks that are on the same track position on all of a disk’s surfaces.
Fault Tolerance: A drive array involves using multiple hard drives that are configured for speed, redundancy, or both. RAID, standing for redundant array of independent disks, allows for reading and writing on multiple drives for better performance, fault tolerance, and a larger storage area. Fault tolerance is a general ability to continue functioning after a software or hardware failure. A RAID array can be implemented with either software or hardware, and hardware RAID is configured through the BIOS or UEFI.

Based on the storage management handout, do you think contiguous, chained, or indexed allocation is the best method for allocating hard drive space?
I believe that contiguous allocation is the best method, at least in the world of modern computers where each computer can hold several terabytes of information, and where over-allocating for a specific file isn’t much of an issue. With that question answered, I’m curious about what kind of storage management method is used by my laptop.

Have you used cloud storage in the past? Do you prefer local or cloud storage of your data? Explain your answer.
In the past, I have used cloud storage often. In fact, this very document is being stored on cloud storage, in Google Drive. However, I largely prefer using local storage over cloud storage. This is because local storage allows me to access my files over the Internet, and I do a lot of offline work.
