### Computer Systems & Virtualization
## The Extraction Layer
The hardware abstraction layer sits between the physical hardware and the operating system kernel. It's the interface that allows the OS to communicate with and control the hardware.

The CPU by itself can't do anything-it requires firmware to perform even basic tasks. Without an operating system, a PC is essentially non-functional.

## RAM: The Foundation of System Performance
RAM is fundamental to computing. Without it, your PC cannot function. What makes RAM particularly interesting is that Linux can run entirely from RAM-you can boot a complete operating system from a USB drive or, historically, a floppy disk, without any hard drive. Because the OS runs directly in memory, operations execute extremely quickly.

This is how routers and switches work. They don't have SSD drives-their firmware is stored in non-volatile memory and loaded into RAM at boot. That's why they're so fast: there's no disk I/O bottleneck. However, many modern firewalls and switches include a graphical user interface, which adds complexity. These devices may use a small SSD to hold configuration data that needs to be upgraded or persisted.

## Power-On Self-Test (POST)
When your computer boots and the monitor isn't attached or the keyboard isn't detected, you'll hear beep codes. One beep might indicate no monitor detected; two beeps might indicate no RAM. This is the POST-Power-On Self-Test.

This is where things get interesting from a cybersecurity perspective. The POST checks for required hardware, and once it finds everything, the boot process continues.

## BIOS and UEFI
The POST is managed by the BIOS (Basic Input/Output System)-a small chip on the motherboard with a small amount of persistent storage. You can change monitor settings and other basic configurations, but there's limited storage space. Modern systems have largely replaced BIOS with UEFI (Unified Extensible Firmware Interface). While most people still colloquially say "BIOS," UEFI is the current standard.

## The Boot Process
The POST checks hardware-RAM, hard drive, processor, keyboard, etc.-and then the BIOS looks for the boot device. It can boot from a USB drive, CD-ROM/DVD drive, or over the network using protocols like PXE.

The critical step is locating the Master Boot Record (MBR)-a 512-byte executable program on the hard drive that tells the system where to find the operating system. The MBR is executable, which means if you can modify it, you can execute arbitrary code.

## Boot Sector Viruses
# This is a significant security concern. Boot sector viruses work by injecting themselves into the Master Boot Record. When the system boots, the MBR # # executes-and anything running at this level operates in kernel mode (also called privileged mode). These terms are synonymous; it represents the # highest privilege level on the system. Code running in kernel mode has unrestricted access to all hardware and system resources.

## Critical System Processes
# As the boot process continues, the system loads the Boot Manager (bootmgr.exe). Start documenting these file names-you'll need to learn which processes # are normal and which are not. This is foundational to incident response, forensics, and malware analysis.

# Threat actors exploit this knowledge by using the same commands you use every day. cmd.exe is a well-known tool used by attackers, but it exists in one # location only: C:\Windows\System32. If you see the command prompt running from any other directory, that's a red flag.

# Other critical processes include:

ntoskrnl.exe - The Windows kernel. When we refer to Windows, Linux, or macOS, we're ultimately talking about the kernel-it's the core of the operating system, responsible for communicating with the processor and managing all system activity.
smss.exe - The Session Manager Subsystem. It manages user sessions and is essential to the boot process.
.sys files - Device drivers.

## Device Drivers and Path Injection
Device drivers are loaded during boot with the highest level of privileges. The operating system searches for specific drivers, but they don't all need to exist-if you don't have the corresponding hardware, the driver won't be present.

This creates a vulnerability: if the OS is looking for a driver file and it's not found, an attacker can place a malicious file in that search path. Since the driver loads with system-level privileges, the malicious code executes at the highest privilege level. This is a path injection vulnerability.

The boot process can be logged to capture every step in sequence. If you see a file being loaded from an unexpected location with system-level privileges, that's a critical finding.

## System Privileges and Context
The SYSTEM account is not a user-it's a security context that controls all aspects of the computer. There are operations that even an administrator cannot perform, such as certain operations with the Volume Shadow Copy Service, which creates backups of critical system files. Those operations require SYSTEM-level privileges.

If you can find the right file to load in the right context, you can take over a system. Once loaded, the malicious code can connect back to a C2 (Command and Control) server-the attacker's command infrastructure.

## Command and Control (C2) Servers
A C2 server is the attacker's "mothership"-the centralized infrastructure they use to control agents installed on compromised systems. The term "agent" is a sanitized way of referring to malware. C2 communication happens over many channels: HTTP, HTTPS, DNS, encrypted tunnels, and countless other methods. [Note: The speaker mentioned teaching ethical hacking students to build C2 servers-this is a common exercise in offensive security education.]

## BIOS vs. UEFI (Revisited)
The original BIOS interface is still found on many computers, but UEFI is the modern replacement. UEFI supports GPT (GUID Partition Table) partitioning, which handles larger drives than the MBR scheme used by legacy BIOS. [Note: The speaker said UEFI "supports larger drives"-more precisely, UEFI systems use GPT partitioning rather than MBR, which enables support for drives larger than 2 TiB.]

## Hexadecimal Notation
You don't need to work in binary unless you're designing CPUs or working in chip fabrication. However, you must learn to identify hexadecimal notation. Hex uses characters 0–9 and A–F (or a–f). If you see a sequence of characters in that range, it's hex.

Hex is how computers store data and how humans read memory. Everything on your hard drive is loaded into RAM. When the OS needs more space, it can swap data from RAM to disk-but that's slow and undesirable.

## Key observations about hex notation:

The prefix 0x denotes hex in most programming contexts (e.g., 0x1A3F)
In HTTP/web contexts, percent signs are used instead (e.g., %20 for a space character)
One hex character represents 4 bits-half a byte
Half a byte is called a nibble
Storage Units
You'll commonly encounter bytes, words, and long words in your career. These are fundamental storage units, though in practice, you'll rarely hear someone say "long word"-you'll simply know the terms. The same applies to "nibble"-it's a concept you should understand but won't use in everyday conversation.

The most important takeaway is recognizing hex notation ~ 0x