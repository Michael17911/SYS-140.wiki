# Storage and File Systems: Hard Drives, Metadata, and File Deletion
## How Data Is Physically Stored
When you save a file, the data has to live somewhere physical. On a traditional hard disk drive (HDD), data is stored on spinning magnetic platters. Even though we now use solid-state drives (SSDs) with no moving parts, the concepts of sectors, blocks, and addressing still apply.
## Platters and Heads
A platter is a circular disk coated with magnetic material. Data is stored as magnetic patterns on the surface. Each platter has two sides (top and bottom), and each side is read by a separate read/write head. Platters spin at high speed, typically 5,400 or 7,200 RPM. Some high-performance drives spin at 10,000 or 15,000 RPM.

All the heads are attached to a single robotic arm that moves left to right across the platter. When the arm moves to a new position, all the heads move together. The drive can read from all platters at the same position without moving the arm again. The head floats just above the platter surface, separated by a gap measured in nanometers. If the head touches the platter (a head crash), it can cause data loss.
## Tracks and Cylinders
Each platter surface is divided into concentric circular rings called tracks. Track 0 is the outermost track, and the numbers increase toward the center. A typical drive has tens of thousands of tracks.

A cylinder is the set of all tracks that align vertically across all platters. Since all heads move together on the same arm, reading a cylinder is fast: the arm doesn't need to move, and the drive can read data from multiple platters simultaneously by switching between heads electronically.
## Sectors: The Smallest Unit
Each track is divided into small segments called sectors. A sector is the smallest unit a drive can read or write. Traditionally each sector holds 512 bytes. Modern drives often use 4K (4,096-byte) sectors, called Advanced Format.

If you save a 100-byte file, the drive still allocates one full sector (512 bytes or 4,096 bytes). Your file uses part of the sector. The rest is wasted space.
## CHS and LBA Addressing
To find data, the OS traditionally used CHS addressing (Cylinder, Head, Sector). A CHS address like Cylinder 50, Head 2, Sector 4 tells the drive: move the arm to cylinder 50, select head 2, wait for sector 4 to rotate under the head.

CHS had a problem: the numbers that could be represented were limited. Early systems could only address about 504 megabytes. The solution was LBA (Logical Block Addressing), which treats the entire disk as a linear sequence of blocks numbered 0, 1, 2, and so on. The OS says "read block 15,000" and the drive firmware handles the physical translation. All modern systems use LBA.
## SSDs: Different Mechanism, Same Concepts
SSDs use flash memory chips instead of spinning platters. There are no moving parts, which makes them faster, quieter, and more durable. But they're still divided into blocks and pages. Writing data requires erasing an entire block first, which is why SSDs need wear leveling to distribute writes evenly.

The biggest forensic difference is TRIM. When a file is deleted on an SSD, the OS sends a TRIM command telling the drive the data is no longer needed. The drive can erase those blocks during idle time. This makes deleted data much harder to recover on SSDs compared to HDDs.
The Myth of SSD data can’t be deleted.
1. Logical Deletion (Instant)
When you hit "delete," the computer simply removes the file's name from the index and marks the storage space as "Free,” just liked with HDDs.
Result: The data is invisible to your computer and apps immediately. It is gone forever from a user’s perspective.
2. Physical Erasure (Scheduled)
The SSD controller then waits for a convenient moment (like when you aren't writing new files) to physically wipe the cells using electricity. This process is called Garbage Collection.
Result: The actual bits are erased, making recovery impossible.
## The Myth Debunked
Myth: "Data on SSDs can't be deleted; the data just hides forever." Reality: Data on an SSD is permanently deleted. The confusion only existed because there is a tiny delay between marking space as free (instant) and physically wiping it (scheduled). Once that scheduled wipe happens, the data is destroyed just like on any other drive.


## How the OS Tracks Files: Filesystem Metadata
A hard drive or SSD stores data as a continuous stream of bytes. There are no natural boundaries between files. When you look at raw disk data, you see an endless stream of ones and zeros with no markers telling you where one file ends and another begins.

The OS knows where files are because of filesystem metadata. When you create a file, the OS updates a data structure that records where the file's data lives on disk and how big it is.
Inodes and MFT Entries
Different operating systems use different names, but the concept is the same.

Linux and macOS use inodes (index nodes). Each file has an inode that stores:

File size (in bytes)
Disk block addresses where the data lives
Permissions (who can read, write, and execute)
Timestamps (creation, modification, access)
Owner and group information

Windows NTFS uses the Master File Table (MFT). Each file has an MFT entry storing the same kinds of information: filename, size, block addresses, permissions, and timestamps.

The inode or MFT entry is separate from the actual file data. The metadata lives in one place on the disk, and the file content lives in another.
## How the OS Reads a File
When you open a file:

Look up the metadata. The OS finds the inode or MFT entry.
Get the block addresses. The metadata says exactly which disk blocks hold the data.
Read the blocks sequentially. Starting block through the last block.
Stop at the byte count. The metadata says how many bytes the file contains.

The OS knows where to stop before it reads a single byte. It never looks for a special "end of file" marker in the data itself.
## There Is No End Marker
A file could end with any sequence of bytes. There is no universal "end of file" byte. The data is just bytes. The metadata is what gives those bytes meaning. Without the metadata, the OS would have no way to figure out where one file ends and another begins.
## Slack Space
When a file is saved, it must occupy whole sectors. If your file is 300 bytes, the drive allocates one full sector (512 bytes). Your file uses the first 300 bytes. The remaining 212 bytes are slack space.

Slack space might contain leftover data from whatever was previously stored in that sector. The OS doesn't clear this space when writing a new file. Fragments of old files can persist in the slack space of newer files. Forensic analysts examine slack space because it sometimes contains evidence the user thought was deleted.
## When Metadata Is Wrong
If the inode or MFT entry gets damaged, the OS loses track of the file. The data might still be on disk, but the OS can't find it. Common symptoms of metadata corruption:

The file appears to be zero bytes
The file won't open
The file contains garbage data
The file appears in two places at once

Metadata corruption can happen from power outages, disk errors, or malware. Tools like chkdsk (Windows) and fsck (Linux) scan for and repair these issues.
## Timestamps: A Trail of Evidence
Every inode and MFT entry stores timestamps:

Creation time: When the file was first created
Modification time: When the content was last changed
Access time: When the file was last read

These timestamps create a timeline of activity. Forensic analysts use them to reconstruct what happened on a system. Sophisticated attackers can modify timestamps using tools called "timestomping," but doing so consistently across all metadata structures is difficult and often leaves detectable traces.
# File Deletion: Why Deleted Files Aren't Actually Gone
## What Happens When You Delete a File
When you delete a file in Windows, the data does not disappear. The operating system removes the pointer to the data and marks that space as available for new files.

Every file has an entry in the Master File Table (MFT). This entry contains the filename, file size, and disk addresses. When you press Delete, Windows sets a "deleted" flag and clears the filename pointer. The size and block addresses stay in the MFT but are marked as available.

The actual data on disk looks exactly the same after deletion. No bytes are changed. No special markers are written. The binary content is identical to what it was before.

The Recycle Bin is a holding area. When you delete a file normally, Windows moves it to the Recycle Bin and keeps the MFT entry intact. When you empty the Recycle Bin, Windows clears the filename pointer but still doesn't touch the data itself.
## Why Deleted Files Can Be Recovered
Recovery tools scan the disk for data clusters that aren't linked to any active MFT entry. They look for file headers (like the JPEG header FF D8 or the PDF header %PDF), then reconstruct where the file starts and how long it is.

The process:

Scan for orphaned data (clusters not referenced by any active MFT entry)
Identify file signatures (magic bytes at the start of common file types)
Reconstruct the file from the identified start point for the estimated size
Save the recovered file to a different location

Tools like Recuva, PhotoRec, and Foremost do exactly this. They don't need the original filename. They work from raw data on disk.
## When Data Actually Changes
The data on disk only changes in three situations:

Overwrite by new files. When Windows needs space, it reuses clusters marked as available. The old data gets overwritten.
Secure deletion tools. Programs like cipher /w, sdelete, or Eraser write zeros (0x00) or random patterns over old data. This is the only way to truly erase a file.
TRIM on SSDs. SSDs automatically erase blocks no longer in use, making recovery much harder than on traditional drives.
## Secure Deletion: Truly Erasing Data
Regular deletion is not enough to prevent recovery. You need secure deletion tools.

On Windows, the built-in command is cipher /w:C:\. This writes zeros over all unused space on the drive. It doesn't delete the files themselves, but it overwrites the space where deleted files used to live.

Full-disk encryption is another approach. If the entire drive is encrypted from the start (BitLocker, LUKS, VeraCrypt), deleted files are unreadable without the encryption key. The data is still there, but scrambled.
## There Is No Magic Hex Code
A common misconception is that Windows marks deleted files with a special hex code like 0xFF. This is false. Deletion is a metadata operation. The MFT entry is flagged, but the file's binary content on disk looks identical to before.

This matters for forensics. Without a deletion marker, investigators have to analyze MFT entries, timestamps, and orphaned clusters to figure out what happened.
# Why This Matters for Cybersecurity and Forensics
## Deleted data is recoverable
Criminals delete files to cover their tracks: browser history, documents, chat logs, the Recycle Bin. But deletion doesn't remove the data. Forensic tools can recover it.
## Incident responders need to preserve evidence
When a security breach happens, investigators need to recover whatever the attacker deleted: malware binaries, configuration files, exfiltrated data. Understanding how deletion works tells responders what's recoverable and what isn't.
## Data disposal requires secure deletion
Companies disposing of old computers can't just delete files. Data recovery services can retrieve deleted files from improperly sanitized drives. Organizations use secure deletion tools and disk encryption before decommissioning hardware.
## SSDs change the timeline
On traditional hard drives, deleted data can persist for months or years. On SSDs, TRIM may erase deleted data within minutes or hours. Forensic recovery on SSDs is much harder and time-sensitive.
## Metadata tells the story
The MFT stores creation, modification, and access times. Forensic analysts use these timestamps to reconstruct a timeline of activity. Did the user create the document before or after the incident? When was it deleted? These timestamps are harder to fake than people think.
## Metadata manipulation is detectable
Attackers sometimes try to modify timestamps to make files look older or newer. But filesystems store redundant timestamp information, and inconsistencies between different metadata fields can reveal tampering.
## Metadata reveals hidden files
Some malware hides using alternate data streams (on NTFS) or extended attributes that don't appear in normal file listings. Examining the raw metadata structure can reveal files the operating system is hiding.
## Slack space contains hidden evidence
Forensic analysts examine slack space because it can contain:

Fragments of deleted files
Temporary data never saved as a file
Pieces of other files that shared the same sectors
Evidence the user thought was gone
## Practical Takeaways
Deleting a file does not remove the data. It only removes the pointer.
Emptying the Recycle Bin does not erase data. It just clears the filename.
Metadata is separate from file data. The OS reads metadata first to know where files are and how big they are.
There is no "end of file" marker in the data. The OS stops reading based on the byte count in the metadata.
Slack space can contain leftover data. Forensic analysts examine it for hidden evidence.
Timestamps create a timeline of activity. They are valuable evidence in investigations.
Recovery is possible until data is overwritten. On HDDs this can take months or years. On SSDs, TRIM can erase it quickly.
Secure deletion tools are necessary for true data removal. Use cipher /w or full-disk encryption.
Forensic examiners can recover files you thought were gone. This is why proper data handling matters in cybersecurity.

# GPUs: What They Do and Why They Matter
## What a GPU Actually Is
GPU stands for Graphics Processing Unit. It started as a chip dedicated to rendering images on your screen, but that description stopped being accurate years ago. Modern GPUs are parallel processors. They handle graphics, but they also handle anything that requires doing the same simple calculation thousands of times at once.

Your CPU has 4 to 16 powerful cores. Each core can handle complex logic, branching decisions, and sequential tasks very well. A GPU has thousands of smaller cores. Each one is simpler than a CPU core, but there are so many of them that the GPU can process massive amounts of data in parallel.

This is not a upgrade path. CPUs and GPUs solve different problems. A CPU is better at tasks that require complex decision-making. A GPU is better at tasks that require doing the same thing to a lot of data.
## CPU vs GPU Architecture
A CPU core is like a skilled chef. Give that chef a complex recipe with 20 steps, and they handle it efficiently. But ask that chef to make 1,000 sandwiches, and they still make them one at a time.

A GPU core is like a line cook who only knows how to make sandwiches. One sandwich? Not impressive. But put 500 line cooks in a kitchen, and you have 500 sandwiches done in the time it takes the chef to finish one.

This is why GPUs transformed certain industries. Machine learning, video rendering, scientific simulation, and cryptographic analysis all involve repeating simple operations across enormous datasets. The GPU was built for exactly that.
## What GPU Cores Actually Do
Each GPU core executes the same instruction on different data. This is called SIMT (Single Instruction, Multiple Threads). The GPU reads one instruction, then applies it to hundreds of data points at the same time.

A CPU can do this too (SIMD instructions), but it does it with 4, 8, or 16 data points at a time. A GPU does it with thousands.

For tasks like matrix multiplication, which is the foundation of machine learning, a GPU can be 10 to 100 times faster than a CPU. For tasks like sorting a list or running conditional logic (if this, then that), the GPU offers little or no advantage.
Instant Ray Tracing
When you play a game with realistic lighting (like Cyberpunk 2077), the GPU's thousands of cores work like a massive team of painters - each one handles a different part of the screen at the same time. They all follow the same instruction ("calculate where light bounces") but apply it to their assigned pixel. A CPU could do this too, but it's like one painter trying to light an entire room alone - technically possible, but way too slow for real-time gaming.
Why Game Logic Stutters
Imagine the game needs to decide what 50 different characters do in a conversation, where each one has unique personality traits and reacts differently. The GPU's strength becomes a weakness here: all those cores want to follow one shared instruction, but each character needs a different decision. The GPU has to pause, figure out which cores go down which path, run one path while disabling the others, then switch - like a teacher trying to run 50 different lesson plans simultaneously with one set of instructions. A CPU handles this better because it's built to juggle many different tasks, even if it processes fewer at once.
## VRAM: The GPU's Own Memory
GPUs have their own dedicated memory called VRAM (Video RAM). This is separate from your system RAM. VRAM sits on the graphics card, right next to the GPU cores. It is much faster for the GPU to access than system RAM.

When you run a task on the GPU, the data has to be in VRAM. If the dataset is larger than the VRAM, you lose the speed advantage because the GPU has to keep fetching data from system RAM.

Current VRAM amounts on consumer cards:

8 GB on mid-range cards (RTX 4060, RX 7600)
12 GB on upper mid-range (RTX 4070)
16 GB on high-end (RTX 4080)
24 GB on enthusiast cards (RTX 4090)

For cybersecurity work, 8 GB handles most tasks. If you are doing large-scale forensic analysis or running multiple GPU-accelerated tools at once, 12 GB gives you more headroom.
## CUDA vs OpenCL vs ROCm
NVIDIA GPUs use CUDA, which is a parallel computing platform and programming model. CUDA is proprietary to NVIDIA. Most GPU-accelerated security tools are built for CUDA first because NVIDIA dominates the professional and research markets.

AMD GPUs use ROCm, which is AMD's open-source alternative. It works, but software support is thinner. Many tools that work on NVIDIA out of the box require extra configuration on AMD.

OpenCL is an open standard that works on both NVIDIA and AMD. It is less common in modern security tools because CUDA has better library support and documentation.

If you are buying a GPU for security work, NVIDIA is the safer choice right now. The software ecosystem is larger, the documentation is better, and most tools assume CUDA support.
## GPUs in Cybersecurity and Forensics
Password cracking is the most visible example. Tools like Hashcat run on GPUs to test billions of password hashes per second. A single high-end GPU can crack NTLM hashes at over 100 billion attempts per second. The same task on a CPU might manage 50 million attempts per second. That is a 2,000x difference.

Malware analysis uses GPUs for signature scanning across large file sets. Instead of checking files one at a time, the GPU checks hundreds simultaneously. This matters when you need to scan an entire hard drive or a collection of malware samples.

Memory forensics tools like Volatility focus on CPU-based analysis. Volatility itself does not use GPU acceleration. However, the passwords and hashes found in memory dumps can then be cracked using GPU-accelerated tools like Hashcat, which is where the GPU advantage comes in for forensic workflows.

Network intrusion detection systems use GPUs to match packet payloads against signature databases in real time. When you are monitoring a 10 Gbps network link, checking every packet against thousands of signatures requires the parallel throughput that only a GPU provides.
## What to Look For When Buying
Three specs matter most: core count, VRAM, and driver support.

Core count determines parallel throughput. More cores means more simultaneous operations. For NVIDIA, look at CUDA core count. For AMD, look at stream processors. A card with 3,000+ CUDA cores handles most security workloads.

VRAM determines how much data fits on the GPU at once. 8 GB is the practical minimum for security work. 12 GB is comfortable. 24 GB is overkill unless you are running large machine learning models alongside your security tools.

Driver support determines whether your tools actually work. NVIDIA has the best support across security tools. AMD is catching up but requires more setup.

Price tiers for reference:

$250 to $350: Mid-range cards with 8 GB VRAM. Handles most student and professional security work.
$500 to $700: Upper mid-range with 12 GB VRAM. Better for heavy forensic analysis.
$1,200 to $1,600: High-end with 24 GB VRAM. For researchers and professionals running multiple GPU workloads.

For a student building a first workstation, the mid-range card is the right call. You get enough parallel processing for password cracking, malware scanning, and forensic analysis without paying for performance you will not use yet.
## Thermal Considerations
GPUs run hot under sustained load. When you are cracking passwords or scanning files for hours, the GPU draws maximum power and generates significant heat. This is normal, but you need adequate cooling.

Most graphics cards include their own cooling solution (fans and heatsinks). Make sure your case has good airflow. If you are running the GPU at full load for extended periods, a case with front intake fans and a rear exhaust fan keeps temperatures in check.

Thermal throttling is what happens when the GPU gets too hot. It automatically reduces its clock speed to cool down, which cuts your performance. If your GPU is throttling during a long scan, either improve your case airflow or reduce the workload.
## Integrated vs Discrete GPUs
Many laptops and desktop CPUs include integrated graphics. These share system RAM with the CPU and have far fewer cores. Integrated GPUs handle screen output and video playback fine, but they are not useful for GPU-accelerated security work. The parallel throughput is too low.

A discrete GPU is a separate card with its own VRAM and cooling. This is what you need for password cracking, malware scanning, and forensic analysis. If you are buying a computer for security work, make sure it has a discrete GPU.

Some laptops combine both: integrated graphics for everyday tasks and a discrete GPU for heavy workloads. This is a good compromise for students who also want battery life for note-taking and web browsing.