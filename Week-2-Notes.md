# Computer Systems & Virtualization

## Recap: BIOS and Boot Process
Last week we covered the BIOS and its Power-On Self-Test (POST). The POST checks that you have the requisite hardware—primarily the CPU and RAM. On older systems, it also checked for the mouse and monitor. If any required component is missing or fails, the system produces a series of beeps corresponding to that error.

The original BIOS interface is still found on many computers today, though modern systems use UEFI (Unified Extensible Firmware Interface). Most people still refer to UEFI as "BIOS" colloquially. UEFI systems typically use GPT (GUID Partition Table) partitioning, which supports drives larger than the 2 TiB limit of the older MBR scheme. [Note: It is GPT partitioning—not UEFI itself—that enables support for larger drives.]

We walked through the boot process and identified which files are loaded during startup. I'll post that resource again—I forgot to link it last time. I highly recommend reviewing it and documenting what you find. Understanding which files are normal and where they exist is something you'll use throughout your career.

Once the kernel loads, that's where the boot process ends—the kernel controls everything. That brings us to this week's topics.

## Hexadecimal Notation
We left off at hexadecimal. Throughout your career, you'll primarily work with hex at the byte level—rarely at the bit or nibble level.

When you take Network 150, they'll teach you subnetting. They may show the manual method using bits and bytes, but in practice, everyone uses a calculator. It's worth knowing the manual approach—it's a useful conceptual exercise—but you'll rarely need it on the job. You'll encounter hex most often for memory addresses and low-level data inspection.

One note on hex notation: on the web, hex is represented with percent signs rather than the 0x prefix. If you see 0x followed by characters 0–9 and A–F, that's standard hex notation. If you see percent signs with the same character structure, that's HTTP percent-encoding (also called URL encoding). Each hex character represents half a byte (one nibble). For example, 0x20 is the ASCII code for a space character.

## CPU Architecture
Let's talk about the CPU. Then we'll return to our regular schedule of installing Windows and Linux.

For a processor to function, it simply needs to exist. It has small, fast storage locations called caches: L1, L2, and L3. The most frequently accessed data sits in L1 because it's the fastest—it's located directly on the CPU die. The CPU does have some on-chip storage, but it's limited and doesn't persist across restarts. Any computation your CPU performs repeatedly gets cached so it doesn't have to redo the same work. Accessing cache takes nanoseconds, but accessing main memory (RAM) is slower because the data must travel off-chip.

This is similar to how browser cookies work—both cache frequently used data locally to avoid repeated requests.

Even though your screen may show dozens of running applications and virtual machines, each CPU core processes only one instruction at a time. The cores execute so rapidly that the switching is imperceptible. That's what we'll examine now.

## Context Switching
Consider two programs: "Hello World" and "Hello To The World." When each program loads, the operating system places it into main memory—textbooks call it "main memory," but in practice everyone says RAM—and assigns it a memory address.

The output shows hex addresses and assembly language instructions. Assembly is the lowest level humans typically write—below it is machine code (binary opcodes), which is what the CPU actually executes but is impractical for humans to author directly. Assembly uses mnemonics like MOV, ADD, and JMP to represent those binary instructions. It's valuable for reverse engineering: with a disassembler, you can break down a compiled program and determine what it does. These days, AI tools can also help interpret assembly output.

When a program begins executing, the operating system's scheduler—managed by the kernel—determines how much CPU time each process receives. The CPU has built-in timer circuits. When a program is running (moving data between registers, for example), a timer interrupt fires and the first program is paused. The second program then receives CPU time. This is called a context switch.

During a context switch, the operating system saves the state of the paused process in a data structure called the Process Control Block (PCB). The PCB stores the program counter, CPU registers, stack pointers, and other state information so the process can resume exactly where it left off. In Windows specifically, the process object is the Executive Process Block (_EPROCESS), which holds security tokens, memory descriptors, thread lists, and the process name. The scheduler-level sub-structure embedded within it is the Kernel Process Block (_KPROCESS), which maps to the traditional PCB concept.

After the context switch, the second program executes with its own memory address and instruction sequence. Then, via another interrupt, the first program regains CPU time and completes its operation. All of this occurs in nanoseconds.

Why doesn't the system simply finish one program before starting another?

Some programs run for a long time. If one process monopolizes the CPU, the system becomes unresponsive and may crash. Context switching ensures every process gets a fair share of CPU time.

You can adjust a process's priority to give it more CPU time. We'll examine that on Thursday.

Another concern is the infinite loop—a programming bug where a process consumes CPU time indefinitely and can crash the system. Context switching (also called time slicing) prevents this.

## Parallel Computing and Threading
What is a qubit?

A qubit, unlike a classical bit (which is either 0 or 1), can exist in multiple states simultaneously, enabling exponential gains in certain computational tasks. That particular topic is outside the scope of this course, though a student is pursuing a capstone project on quantum computing.

With parallel computing, context switching becomes less necessary because multiple CPU cores execute tasks simultaneously. On a multi-core system, four processes can run concurrently—one per core.

Isn't there a thing called threading?

Threading (or multi-threading) is distinct from multi-core hardware. When you write multi-threaded code, you're instructing the program to distribute work across multiple CPU cores. Languages like Python support this natively, and it's commonly referred to as threading in programming contexts.

## Physical CPU Handling
The CPU is a small silicon chip. AMD processors typically use a flat wafer design; Intel's are similar. On the underside of the chip, you'll find pins (or contact pads on newer models). These pins communicate with other hardware—RAM, storage, and peripherals. Touching them transfers oils from your skin that can cause damage, and bent or broken pins prevent the CPU from functioning. Always hold a processor by its edges, never by the contact surface.

The CPU also contains the MMU (Memory Management Unit) for address translation and the ALU (Arithmetic Logic Unit) for mathematical operations.