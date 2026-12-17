<br>
<br>
<br>

*********************************************
*********************************************


# Linux - Theory

#### Author: Sander T. Elzinga


*********************************************
*********************************************
<br>
<br>
<br>
<br>
<br>

<div style="break-after: page;"></div>

*********************************************
# TABLE OF CONTENTS

- [Introduction](#introduction)
- [Context](#context)
- [Hardware](#hardware)
- [Networking](#networking)
- [Kernel](#kernel)
- [Startup & Shutdown](#startup--shutdown)
- [Init System](#init-system)
- [Shell & CLI](#shell--cli)
- [System Utilities](#system-utilities)
- [User Space & Applications](#user-space--applications)
- [Appendix](#appendix)

<div style="break-after: page;"></div>

*********************************************
# INTRODUCTION

Anybody is familiar with the notion of a *computer*. People use a computer for many different reasons: social media on a smartphone, at work on a laptop or desktop, for school on a laptop, to play games on a highly optimised game-computer, to mine cryptocurrency on a specialised server, ... the list is long. 

Most people know and understand that a computer, in whichever shape, is composed of the following elements:
- Hardware (HW)
- Operating System (OS)
- Software (SW)

The OS (Operating System) is the interface between the Software (SW) used by a user and the Hardware (HW) on which that software is expected to run. Users expect to see a mouse pointer move over a screen, or an application button react to a finger-touch on a smartphone's touch-screen. That is all managed by the OS. There are many OS-es out there. But one stands out: *Linux*.

Linux is the quintessential OS used in many servers worldwide. To get an idea, Linux is used in ~90% of all public cloud providers. It runs ~60% of all webservers and Linux powers 100% of the worlds fastest 500 super computers! Linux is also the underlying OS for Android used on ~70% of all smartphones worlwide. It makes thus sense to be more knowledgeable on Linux. 
   
Why would insight in such an OS as Linux be meaningful? The most important reason is that when using Software to get something done, understanding how that Software works is obviously important. However, the Software relies on the OS to translate anything the Software is supposed to do into something that can be processed in the real world i.e., on or in Hardware.
  
As mentioned earlier, the vast majority of users nowadays have elementary knowledge of hardware involved in computers e.g., disks, network, files, internet etc. Nevertheless, I have tried to write this text for someone who has no further knowledge other than that basic level. This book, [Linux Theory](./Linux-Theory.md), is thus a whirlwind through how Linux works. It does not, however, explain the detail of how that has been built in Linux. In other words, it will not give sections of code a.k.a. code snippets. This means, that no coding skills are needed to be able to read this book. 

This book is accompanied by another book: [Linux Admin](./Linux-Admin.md). Linux Admin focusses more on 'how' to manage a Linux box i.e., a computer running Linux. It is where theory moves to practice.
  
Content in this Linux Theory book is mostly descriptive text and sometimes uses commands and configuration files. Commands will be shown like this: `command options parameters`. Configuration files follow Unix (explained later) file name conventions and look like this: `/etc/passwd`. C programming library and Kernel structures and variables, and functions calls are written similarly: `struct`, `var` and `funtion()`. If necessary the notion of command is mentioned if confusion between say a command or a variable could occur. 

Disclaimer: I am not a Linux specialist, nor a Linux Kernel developer. I used Linux in a personal context and sometimes professional context for the last 30 years or so. The choices made in terms of breakdown, level of detail etc. are mine and were made in this non-specialist capacity. It turns out that it worked well for myself, and I hope that others can enjoy the same benefit. 

Both books were written in Markdown and can be printed (physical or to pdf) and should render reasonably well. 
  
Constructive suggestions and comments are welcome and can be sent to <sander.elzinga@gmail.com>. Please reference the section(s) in your mail if you do make suggestions.

Sander Elzinga, Hong Kong, December 2026.

<div style="break-after: page;"></div>

*********************************************
# CONTEXT 
  
This section gives some of the underlying concepts of Linux, its history as well as key sources and essential words in relation to Linux through the following sub-sections:
  
- [Unix](#unix)
- [GNU & GPL](#gnu--gpl)
- [Linux, GNU/Linux & Hurd](#linux-gnulinux--hurd)
- [Distros](#distros)
- [Client/Server](#clientserver) 
- [UNIX Philisophy & Principles](#unix-philosophy--principles)
________________________________________
## Unix
Linux does not exist without its forefather: Unix. Unix began in 1969 at Bell Labs when Ken Thompson, Dennis Ritchie, and colleagues created a compact operating system on a spare DEC PDP-7 minicomputer following Bell Labs' withdrawal from the large-scale Multics time-sharing project. Originally dubbed "Unics" (a pun on Multics) and refined into Unix around 1970, it introduced core ideas like a hierarchical file system, device-as-file abstractions, pipes, and small composable tools. Unix was rewritten in the C programming Language in 1973 rather than assembly, making the operating system far easier to port across different hardware architectures.
During 1975–1979 the sixth edition (V6) reached universities outside Bell Labs and sparked BSD (Berkeley Software Distribution) at UC Berkeley. The seventh Edition (V7) added the Bourne shell and improved portability, becoming a major reference point for later Unix systems.
During the 1980s–1990s more commercial variants saw the light: AT&T released System III and System V lines, while vendors built commercial derivatives such as Xenix, AIX, HP-UX, Solaris, and Ultrix. Berkeley released 4.3BSD and added TCP/IP networking and key utilities. In the early 1980s the GNU project started which later enabled the creation of Linux.
In the early 1990s standardization efforts like POSIX (see [POSIX](#posix) later in this book) and the Single UNIX Specification aimed to unify incompatible Unix flavors. It was around this time that Linux made its entry.
________________________________________
## GNU & GPL
The GNU Project is a comprehensive collection of free software, originally launched in 1983 by Richard Stallman to provide a completely free, Unix-like system. The name is a recursive acronym for *GNU’s Not Unix!*.
  
GPL stands for the *GNU General Public License*. It is the most widely used free software, open-source license in the world. Originally created by Richard Stallman for the GNU Project, it is built on the principle of *copyleft* i.e., using copyright law to ensure software remains free and accessible to everyone.
  
The GPL guarantees end-users the essential freedoms to:
1. Run the software for any purpose.
2. Study how the software works and adapt it (this requires access to the source code which is thus a logical consequence: access to the source code!).
3. Redistribute copies so you can help others.
4. Modify the software and release improvements publicly so the whole community benefits.
________________________________________
## Linux, GNU/Linux & Hurd
Linux, GNU/Linux, and GNU Hurd are all OS implementations. Linux is "just" the monolithic kernel (the Kernel) from Linus Torvalds created in 17 September 1991. With version 0.12 in early 1992, it was relicensed under the GPL license, establishing its open-source foundation.
  
GNU/Linux refers to the Kernel (kernel space) and also the userspace a.k.a. userland (tools, libraries, and shells that create a user and software interface for general usability). 
  
GNU Hurd is an unfinished project within GNU which uses a *microkernel design*. When people say Linux they mostly mean GNU/Linux i.e., both the Kernel and the user applications surrounding it. 
  
In this book, when the Kernel is meant, it is explicitly mentioned: "Kernel" or "Linux Kernel".
________________________________________
##  Distros
The Linux Kernel comes in many different "distributions" or "distros" that pack the Kernel with a specific configuration and software layout i.e., different GNU/Linux structures. Some distros are specific flavors within a "distro family". This section discusses the most important ones out of more than 30 distros!

### Debian Family
The Debian Family is one of the most popular distros in the world. It is composed of: *Debian*, *Ubuntu*, and *Mint*. 

### Red Hat / Fedora Family
Distros in the Red Hat/Fedora family are heavily tied to the enterprise world. There are two essential distros: *Red Hat Enterprise Linux (RHEL)* and *Fedora* which is sponsored by Red Hat and which acts more like incubator for RHEL.
  
### Arch Family
Arch distros are designed for advanced users, minimalists, and those who want complete control over their OS and associated packages. 

### Specialised Distros
There are many other Distros that cater to specific needs:
- *Kali*: cyber security, ethical hacking and penetration testing
- *Tails*: privacy focused OS that routes all internet traffic through the Tor Network. 
- *Puppy / Lubuntu*: to revive older hardware
- *SteamOS*: an Arch based distro for gaming. It powers the Steam Deck.
________________________________________
## Client/Server 
The origin of computers was to be able to perform calculations fast on a device. Over time computing has expanded into the notion of a client demanding a specific services and a server providing that service. The server runs a specialised piece of software performing a limited set of functionality very well and very fast, for example storing webpages centrally and making them publicly available. The client is also a specialised piece of software capable of doing something with data provided by the server e.g., rendering a webpage on a screen based on data provided by the server. This client/server architecture is nowadays fundamental in how software is built. The distincion is important and will be used throughout:
- Client asks for a specific service 
- Server provides that specific service

Even in everday language this concept is used e.g., "failed to connect to the mail server". The concept is not specific to Linux of course, but it is essential for the rest of this book.
  
This book does not make a distinction between the hardware involved in running a Server or a PC. So a server could be running on a laptop or on a Gravitron5. The concepts of Linux as a Kernel apply to both setups. This book only makes a distinction when necessary in the context of client/server architeture. A client application will be deemed to run on the PC and a server application will run on the server. From a hardware perspective both could be the same, or the server could even be underwhelming in capacity compared to a PC. 
________________________________________
## UNIX Philosophy & Principles
The formal Unix philosophy (summarized by Doug McIlroy, Peter Salus, and Mike Gancarz) centers on three main rules:
- Write (small) programs that do one thing and do it well.
- Write programs to work together.
- Write programs to handle text streams, because that is a universal interface.
  
Unix Principles also include:
- Everything is a file (descriptor)

@@@
Add more principles
@@@

<div style="break-after: page;"></div>
  
*********************************************
# HARDWARE
 
In order to understand how the Kernel works, it is key to understand the Hardware that the Kernel interacts with. This section explains the following aspects:
- [Speed](#speed)
- [Motherboard](#motherboard)
- [CPU](#cpu)
- [RAM](#ram)
- [Controllers](#controllers)
- [Buses](#buses)
- [Storage](#storage)
- [Network Interface Card](#network-interface-card)
- [Keyboard + Mouse](#keyboard--mouse)
- [Screen](#screen)
- [Hardware Acceleration](#hardware-acceleration) 
- [Storage Revisted](#storage-revisited)
- [Power & Fan](#power--fan)
- [Peripherals](#peripherals)
________________________________________
## Speed
In below details for hardware components, it is important to keep the notion of *speed* in mind.
  
### Speed Definition
Computer speeds refer to the performance metrics of different hardware components. The four primary speed types are:
  
- *Processing Speed* (CPU): dictates how fast the "brain" of the computer retrieves, interprets, and executes instructions. It is measured in Gigahertz (GHz) (billions of cycles per sec). Common Speeds: Everyday tasks: 1.6 GHz to 2.5 GHz.Gaming & heavy software: 3.5 GHz to 4.5+ GHz. 
- *Memory Speed* (RAM): determines how quickly a computer can read and write data currently in use e.g., open apps, browser tabs. It is measured in Megahertz (MHz) or Megatransfers per second (MT/s). Common Speeds: DDR4 RAM: Usually runs between 2400 MHz and 3200 MHz. DDR5 RAM (newer standard) from 4800 MHz to 6400+ MHz. 
- *Storage Speed* (Disk) governs how fast the computer can boot up, launch applications, and transfer or save files. It is measured in Megabytes per second (MB/s) or Gigabytes per second (GB/s). Common Speeds: Hard Drives (HDD): 50 to 150 MB/s (older, slower with moving parts). Solid State Drives (SATA SSD): Around 500 MB/s. NVMe SSDs: 3,000 MB/s to 7,000+ MB/s (ultra-fast, no moving parts).
- *Network/Internet Speed*: measures the rate at which data is transferred to and from the internet or other devices on a local network. Measured in Megabits per second (Mbps) or Gigabits per second (Gbps). Note: 1 Megabyte/s = 8 Megabits/s). Common Speeds: 100 Mbps up to 1+ Gbps, depending on broadband provider and router. 
  
### Speed Ranking
A standard hierarchy from fastest to slowest HW speed is:
- Registers  ≈ 0.5 - 1 nanosec (Internal to processor)
- RAM        ≈ 50-100 nanosecs (≈100x  slower than registers)
- SSD (Disk) ≈ 10,000-100,000 nanosecs (≈100,000x slower than registers)
- Network    ≈ 1,000,000+ nanoseconds (≈1000 000x slower; heavily depends on bandwidth, latency, and thus physical distance)

To put these vastly different speeds into perspective, if accessing a CPU Register takes 1 second, accessing RAM would take 1.5 minutes, a Disk read would take about 1 day, and fetching data over a Network could take anywhere from 12 days to several months!

### Speed Factors Explained
- Physical Distance & Location: Registers are physically embedded directly on the CPU, allowing for instant access. RAM sits slightly further away on the motherboard via a dedicated memory bus. Disks connect through storage interfaces (like NVMe or SATA), adding transit time. Networks span buildings, continents, or oceans.
- Latency vs. Throughput: Registers and RAM are optimized for ultra-low latency (how fast a single byte is fetched). Disks and networks are optimized for throughput (how much data can be moved in bulk), compensating for slower initial connection times.
- Mechanical vs. Electronic: Registers, RAM, and SSDs are completely electronic with no moving parts. Traditional Hard Disk Drives (HDDs) rely on spinning platters and moving mechanical read/write heads, which introduce severe physical delays.
- Volatile vs. Non-Volatile: Registers and RAM are volatile (they clear when powered off), prioritizing raw speed over data retention. Disks and network storage are non-volatile, requiring more complex, time-consuming processes to safely write and persist data.
________________________________________
## Motherboard
The motherboard is the physical backbone to which the other components or peripherals are attached. It also distributes power from the power supply to those components. The following are the essential components that can be found on a motherboard.
________________________________________
## CPU
A CPU is a complex integrated circuit made up of billions of microscopic transistors. 

### Components 
Its main parts include:
- Control Unit (CU): the manager, retrieves instructions from the computer's memory, interprets them, and directs other components on what to do.
- Arithmetic Logic Unit (ALU): the calculator. It performs all basic mathematical calculations (addition, subtraction, etc.) and logical comparisons (true/false, and/or/not).
- Registers: tiny, ultra-fast memory locations inside the CPU used to temporarily hold data and instructions currently being processed.
- Cache Memory: small pools of high-speed memory (L1, L2, and L3) located directly on the processor. It holds frequently accessed data so the CPU doesn’t have to wait for information from the slower RAM.
- Clock: the metronome. It sends out steady electronic pulses that synchronize all internal operations. Clock speed is measured in Hertz (Hz) and dictates how many instructions the CPU can process per second.

Registers and cache memory are both high-speed temporary tiered storage components  inside a computer, but they serve different roles in the CPU. Registers act as the CPU's immediate workspace, holding the data currently being calculated. Cache memory consist of several increasing-size buffers that sit between the register and RAM, storing frequently accessed data to speed up retrieval. From a size/speed perspective assume the following scale:
- Register:   0.5 -           1 kB / core, 0.1 nanosec
- Cache L1:    32 -         128 kB / core, 0.5-1 nanose
- Cache L2:   256 -       2 000 kB / core, 2-5 nanosec
- Cache L3: 4 000 -     128 000 kB (shared all cores), 10-20 nanosec
- RAM:  8 000 000 - 128 000 000 kB, 50-100 nanosec

A CPU "cache hit" occurs when requested data is found inside a storage tier, whereas a "cache miss" means the data is absent which then forces a lookup in the next slower level: Registers → L1 → L2 → L3 → RAM.
  
### Instruction Cycle
Every action taken on a device, such as typing a key or loading a webpage, is broken down into a cycle of these steps:
- Fetch: the CU retrieves the next instruction from the system's RAM.
- Decode: the CU deciphers what the instruction means and gathers the required data and components
- Execute: the ALU or another relevant part performs the requested action.
- Store / Write-Back: the CPU writes the final results of the execution back into the registers or memory.

This four-step sequence happens billions of times per second.

### Key Performance Metrics
- Cores: modern CPUs have multiple "cores" which are basically independent processing units built onto a single chip. This allows the CPU to multitask and run several programs simultaneously without slowing down.
- Clock Speed: typically measured in Gigahertz (GHz), a higher clock speed means the processor's cycles happen faster, completing single tasks more quickly.
- Threading/Hyper-Threading: a technology that allows a single physical core to appear as two "virtual" cores to the OS, maximizing efficiency when running multiple applications

### CPU Architectures
There are different types of CPU architectures that determine how a processor executes instructions:
- x86/x64 (CISC): mostly used in desktops, laptops and servers, produced by Intel and AMD. The CISC instruction sets are suitable for complex instructions and multitasking. 
- ARM (RISC): used in smartphones, tablets and other IoT devices. There are many producers: Apple Silicon, Qualcomm Snapdragon, Raspberry Ti. ARM relies on simpler instruction sets which is ideal for batter-powered hardware. 
- RISC-V: an open-source, royalty free architecture increasingly used in microcontrollers, wearables and custom hardware. 

Read more here: <https://aws.amazon.com/what-is/cpu/>

### CPU As Bottleneck
The key weakness of a CPU is determined by its first letter "Central": everything has to go through the CPU. This is not always optimal and having dedicated HW run specific types of processes may sometimes be preferable. This is discussed later under "Hardware Acceleration"
________________________________________
## RAM
RAM (Random Access Memory) is a computer's short-term memory. It temporarily stores data and instructions your CPU actively needs to perform tasks, allowing for quick retrieval and smooth multitasking. Unlike a hard drive or SSD, RAM is volatile, meaning all stored data is erased the moment your device is powered off.

### How RAM Works
To understand RAM, imagine your computer as a physical office. The main storage (SSD/HDD) is a large filing cabinet in the back where all files are permanently kept. The RAM is your desktop. When you want to work on a document or launch an application, the computer grabs that data from the filing cabinet and places it on your desk (the RAM) so you can access it instantly.
- Reading and Writing: the CPU constantly reads and writes data to and from the RAM. Because RAM is directly wired to the motherboard, the CPU can retrieve this information almost instantaneously.
- Capacity: RAM capacity is measured in gigabytes (GB). The larger the "desk," the more applications you can open and switch between simultaneously without the computer slowing down or freezing.

### Types of RAM
RAM technology has evolved significantly. The two primary categories of modern RAM are:
- DRAM (Dynamic RAM): used as main system memory in most computers and laptops. It stores data using tiny transistors and capacitors. Because capacitors gradually leak electrical charge, DRAM must be constantly "refreshed" (recharged) thousands of times per second to prevent data loss.
- SRAM (Static RAM): Used primarily for the CPU's internal cache memory. It is much faster and more expensive than DRAM. Instead of using capacitors, SRAM uses a cluster of transistors to store each bit of data and does not require constant refreshing.

Consumer RAM (DDR)
When buying RAM for a desktop or laptop, you will encounter DDR (Double Data Rate) memory. DDR RAM transfers data twice per clock cycle, effectively doubling its performance over older standard SDRAM. Common generations include:
- DDR4: standard memory used in many systems for the past several years.
- DDR5: newer, much faster memory standard used in current-generation processors.

### RAM vs. Storage
People often confuse RAM with storage space. While both are measured in gigabytes, they serve entirely different purposes:
- Storage (SSD/HDD): Permanent. Retains files, photos, and OS-es even when the device is off. Slower to access.
- RAM: Temporary. Wiped clean when turned off. Much faster.

### Running Out of RAM
If too manu demanding applications (like video editing software or modern games) put data in RAM, it will fill up. When this happens, the operating system uses "swap space", which compensates by shifting data to your much slower SSD or HDD. You will often notice a significant drop in performance (or "lag") when this occurs.
________________________________________
## Controllers
Controllers are dedicated integrated circuits that manage data traffic and communication between CPU, RAM, and connected hardware. They translate high-level CPU commands into the specific signals that components like hard drives, USB devices, and network cards require to operate smoothly. Controllers generally fall into the following categories, operating either as independent microchips or embedded directly into the motherboard's main chipset:
- CPU Controller: connects CPU to motherboard and thus all other controllers.
- Memory Controller: manages data flow between memory and CPU.
- Storage Controller: manage data flow between disks and CPU.
- Network Controller: manage data flow between Network Interface Cards (NIC) and CPU 
- Graphic Controller: manage flow between a screen and CPU, including GPU.
- I/O Controller: manage flow between keyboards, mouse and CPU nowadays these are USB and Thunderbolt controllers.
- Audio controllers: responsible for sound processing, often a high-definition audio chip, translates digital signals generated by your computer into analog signals that can be sent to speakers or headphones, and vice versa for microphones.
________________________________________
## Buses
A bus on a motherboard is a set of physical pathway—like copper traces on the circuit board—that transfer data, signals, and power between different hardware components. Think of it as the shared digital highway that allows the CPU to communicate with RAM, storage, and peripheral devices. A motherboard bus is divided into three distinct types of pathways, each with a specific job:
- Data Bus: acts as the cargo lanes. It carries actual data (files or instructions) being moved between CPU, RAM, and other devices.
- Address Bus: functions as the street signs. It specifies the physical memory location or destination of the data being transmitted so it gets to the right place.
- Control Bus: Serves as traffic control. It sends coordination and timing signals (like "read" or "write" commands) to ensure operations happen in the correct sequence.
  
Depending on where they route traffic, these channels are categorized further:
- Internal Buses (System/Memory Bus): connect the CPU to the primary hardware, like RAM and the chipset. These are extremely fast to prevent system bottlenecks.
- Expansion Buses (Peripheral Bus): Connect the CPU to add-in components, such as your graphics card (GPU) or SSD via PCIe slots.
- External Buses: transport data to external hardware via ports like USB or Thunderbolt.
  
The overall speed and efficiency of your computer are dictated by the bus speed (how many cycles per second it can run) and bus width (how many bits of data can travel at the same time
  
Common bus interfaces include PCIe (Periperhal Component Interconnect Express) for graphic cards (GPU) and NVMe for fast storage. PCIe buses connect directly to the CPU with a dedicated "lane" (no sharing with other peripherals!). One lane is dedicated to sending the other to receiving. 
________________________________________
## Storage
Storage is the long term data repository. Often referred to as disks or storage drives, they store the operating system itself, programs, and files. Unlike RAM, which is temporary, disks hold data even when the computer is turned off. They connect to the motherboard using cables or plug in directly. There are two speed aspects to Storage: Speed and IOPS. Speed (throughput or bandwidth, measured in MB/s) says how much data a disk can transfer per second. IOPS (Input/Output operations Per Second) measures how many individual read/write tasks the disk can handle in one second. The notion of IO or I/O is essential and will be referred to in both this document as well the Linux Admin documents. 

The following are the most common types of disks used on a motherboard and how they connect:

### HDD
Hard Disk Drives, the traditional, mechanical drives with spinning magnetic platters and a moving read/write head. They use SATA cables to connect. One end plugs into the HDD, and the other plugs into an L-shaped SATA port on the motherboard. They require a separate power cable from the power supply. They provide very high storage capacities for a low cost, but they are slower and more fragile due to moving parts.
- Speed (MB/s): ~80 to 160 MB/s
- IOPS : 75 to 200 IOPS
  
### SSD
Solid-State Drives (SSD) are modern drives that use flash memory chips. They have no moving parts, making them much faster and more durable than HDDs. There are two sub-categories:
- SATA SSDs: These are the same speed and shape as standard laptop drives. They connect to the motherboard using the exact same SATA cables as HDDs. 
    - Speed (MB/s): Up to ~ 550 MB/s
    - IOPS: ~ 90,000 IOPS
- M.2 NVMe SSDs: These look like sticks of gum and plug directly into the motherboard's M.2 slots. They don't require any cables and communicate over the ultra-fast PCIe bus, making them the fastest storage option available.
    - Speed (MB/s):
        - PCIe 3.0: ~ 3,500 MB/s
        - PCIe 4.0: ~ 5,000 to 7,500 MB/s
        - PCIe 5.0: ~ 10,000 to 14,000 MB/s
    - IOPS: Up to 1,000,000 + IOPS
________________________________________
## Network Interface Card
The Network hardware on a computer connects it to local networks and ultimately the internet. The essential hardware is the NIC (Network Interface Card). It has a world-wide unique physical address, known as a MAC (Media Access Control) address used to identify a device. The NIC then has two essential ways to connect to a network:
- Wired: in this case the NIC contains a physical port (usually Ethernet RJ-45) for a wired cable.
- Wireless: the NIC uses a built-in wireless adapter and internal antenna to send and receive radio signals (most often Wi-Fi).
________________________________________
## Keyboard + Mouse
Mouse and keyboard connections on a motherboard allow plugging in the two essential input devices. These ports are either either legacy PS/2 connectors or modern USB ports. They translate physical movement of the mouse and keystrokes on a keyboard into electrical signals for the CPU.
  
Connection Types 
- USB Ports (Universal Serial Bus) are found on all modern motherboards (often blue for USB 3.0 or black for USB 2.0). USB devices are hot-plugable, meaning you can unplug and plug them in while the computer is running.
- PS/2 Ports (Legacy): These are older 6-pin mini-DIN connectors. If present, they are color-coded purple for the keyboard and green for the mouse. They are rarely used today, but they have the advantage of being able to send inputs directly to the system without needing software drivers.
________________________________________
## Screen
Screens are probably the most essential output device. There are many different aspects to screens (form, type of light use, cabling, refresh rates, colors, etc). On certaind devices the screen acts also the input (touchscreen). This note will not go into the details of these, as much as it did not go into much detail of Keyboard and mouse. 

Worth mentioning that by construction a PC is deemed to have a screen, but a server is deemed to not have a screen. Neither is strictly always correct, but the assumption will cover all cases in this note.
________________________________________
## Hardware Acceleration 
Hardware acceleration is the use of specialized computer hardware—called a hardware accelerator—to perform specific tasks faster and more efficiently than software running on a general-purpose CPU. Instead of processing every instruction sequentially on the CPU, software offloads targeted workloads to dedicated circuits designed for that job.

### How It Works
- Offloading & Parallelism: General-purpose CPUs handle many *different kinds* of instructions, while accelerators use specialized circuits or parallel cores to handle narrow, heavy workloads like graphics or matrix mathematics.
- Benefits: hardware accleration can speed up demanding tasks, lower CPU load so the rest of the system stays responsive, and often reduces power consumption and heat for specialized operations. So the benefit is not just that a required task can run faster, it also avoids that task bogging down the entire PC. 
- Trade-offs: It requires compatible hardware and software support, increases memory demands, and can occasionally cause driver bugs, visual glitches, or security issues.

### Typical Use Cases
- Graphics & Video: Rendering 2D/3D graphics, ray tracing, and encoding or decoding video streams in browsers, games, and media apps.
- AI & Signal Processing: Running machine learning and neural networks, image processing, and audio mixing or digital signal processing.
- Security & Networking: Handling encryption/decryption and accelerating network packet or protocol traffic.

### Types of Hardware Accelerators
Accelerators can be standalone chips, dedicated blocks inside a CPU or system-on-a-chip, or external devices:
- Graphics Processing Unit (GPU): Widely used for rendering, video codecs, and parallel compute workloads.
- AI Accelerators & TPUs: Specialized chips—such as Tensor Processing Units (TPUs), Vision Processing Units (VPUs), or neural processing units—built for AI and machine learning.
- ASICs & FPGAs: Application-Specific Integrated Circuits (ASICs) offer fixed, high-efficiency execution for specific tasks, while Field-Programmable Gate Arrays (FPGAs) can be reconfigured for custom logic.
- Other Dedicated Units: Includes Digital Signal Processors (DSPs), cryptographic accelerators, network interface/offload units, and specialized CPU features such as SIMD or floating-point units. 

### Impact on Computer and Software Design
The use of hardware accelerators requires both changes in software development and the OS.
The software needs to be developed having in mind the specific tasks that need to be processed on the dedicated hardware accelerators. In addition, the OS needs to be aware of the specialised hardware.
________________________________________
## Storage Revisited
In addition to storage directly attached to the motherboards, there are other types of storage a PC or Server has access to: 

- DAS (Direct-Attached Storage): Connects directly to a single computer or server (such as an external drive or local drive array) rather than over a shared network.
- NAS (Network-Attached Storage): Connects to a local network to provide centralized, file-based storage accessible by multiple devices.
- SAN (Storage Area Network): High-speed dedicated network that delivers block-level storage to multiple servers, common in data centers.
- Cloud Storage: Remote, internet-connected server infrastructure hosted by providers for off-site access, syncing, and scalable capacity.
- Tape Storage: Magnetic tape cartridges used for low-cost, high-capacity archival storage of rarely accessed data.
- Optical Media (CD, DVD, Blu-ray): Laser-read discs with limited capacity, mainly used for legacy media or long-term archiving.

Of the above, the NAS is probably the most used in a private setup using hardware from providers like Synology or Qnap. Such setups run as a small PC (with small motherboard, CPU, NIC, etc.) but with multiple large disks attached. 
________________________________________
## Power & Fan
Depending on the type of computer two more components are required: power (electricity plug, transformer from high to low voltage, battery) and a fan. There are two types of fanning: active and passive. The former is an actual fanning device (like a propellor) and the latter is a cosntruction such there is sufficient heat-offload from the motherboard close to the CPU. 
________________________________________
## Peripherals
These are slots for external devices to augment the capabilities of a computer e.g., a printer, USB thumb-stick, joystick, etc. 

<div style="break-after: page;"></div>

*********************************************
# NETWORKING
 
Networking is a fundamental concept in computing. It allows interconnecting different PCs, Servers and storage points directly or through dedicated network components. In order to achieve this, the different components need to talk the same "language" a.k.a. network protocol. This section explains network protocol theory and practice, as well as the different network components. 

- [OSI Model](#osi-model)
- [TCP/IP](#tcpip)
- [Network Components](#network-components)
- [Addresses & Routing](#addresses--routing)
- [DHCP](#dhcp) 
- [DNS](#dns)
________________________________________
## OSI Model
The Open Systems Interconnection model is a reference model that provides a common standard for systems interconnection over a network. It is composed of 7 layers:
7. Application
6. Presentation
5. Session 
4. Transport
3. Network
2. Data Link
1. Physical

The model sets out a systematic and fundamental concepts also used in the most used protocol in the world: TCP/IP.
  
The key concepts of the OSI are as follows:
- Within a PC/server all layers are transversed vertically
- Each layer 2-6 thus talks to the layer above and below by *encapsulating* data and passing it to the next layer which then encapsulates it in different layers etc. 
- The physical layer talks only upwards *and* horizontally to another network component using some medium (cabling, air waves)
- The application layer interacts downwards with the other layers and upwards with the user
- The practical effect of the above is that from a user perspective it is as if Application layer on a PC like a webbrowser talks to the Application layer on the Server by going from PC's Application layer to the PC's Physical Layer and then from the PC over that physical layer to the Server physical layer all the way up to the Application level of the webserver. 
- In networking lingo, data encapsulated for the purpose of being sent or received is referred to as a *data packet*. 
________________________________________
## TCP/IP
The *Transport Control Protocol and Internet Protocol* is the most used networking protocol and covers several aspects of the OSI model from layer 7 to 2 (so it does not include the Physical interconnectivity). As explained above, the concept of TCP/IP is to encapsulate data from the application layer to the link layer and then do the reverse going back up to the application layer. An implementation of the layers for a particular application forms a protocol stack. From lowest to highest, the layers are the link layer, containing communication methods for data that remains within a single network segment (link); the internet layer, providing internetworking between independent networks; the transport layer, handling host-to-host communication; and the application layer, providing process-to-process data exchange for applications as follows:

@@@
insert diagram with a PC, a server, and then the layers
@@@

Topologically, the TCP/IP protocol acts as follows:
  
Client App ↔ Host A ↔ Router ↔ Router ↔ Host B ↔ Server App 
  
### Application Layer
The application layer consist of a broad range of applications that provide both a user interface, as well as a presentation layer including encryption/decryption. Typical applications are:
- SSH: Secure Shell
- SFTP: Secure FTP
- SCP: Secure Copy
- SMTP: Simple Mail Transfer Protocol
- HTTP: Hyper Text Transfer Protocol 
- HTTPS: Secure HTTP
- DNS: domain name system (see below)
- DHCP: dynamic host configuration protocol
- TLS/SSL: transport layer security/secure socket layer
  
### Transport Layer
The Transport Layer (the "TCP" part in the TCP/IP protocol) manages end-to-end delivery between applications using *port numbers*. 
There are two fundamental Transport Layer protocols:
- TCP: Transport Control Protocol provides reliable, ordered, connection-oriented delivery with error checking and flow control. 
- UDP: User Datagram Protocol, offers faster, connectionless delivery suited for real-time traffic like streaming. 
  
### Internet Layer
The Internet Layer (the "IP" part in the TCP/IP protocol) handles logical addressing and routing packets across multiple networks.
- IP: Internet Protocol (v4 and v6 address spaces) based on best effort routes packets from source to destination
- ICMP:  Internet Control Message Protocol is used for diagnostics and error reporting
- ARP: Address Resolution Protocol for resolving IP addresses to hardware addresses (MAC addresses or Media Access Control). 

### Link Layer
The Link Layer or Network Access Layer create the link between the logical aspects of the TCP/IP protocol and the physical world via the following aspects:
- MAC: Media Access Control addresses, the unique physical addresses. 
- ARP: Address Resolution Protocol
- PPP: Point-to-Point Protocol

This note will assume TCP/IP as the network protocol.
________________________________________
## Network Components

### Router
Forward data packets between different networks (such as a local network and the internet) using addressing and routing rules. Details on the logic of addressing and routing is explained in the next sections.

### Switch
Connect devices within a local network and forward traffic efficiently using hardware or logical addressed. 

### Media
The type of media used to interconnect devices:
- Wired 
    - Optical: used for large distance data transfer, often sub-oceanic.
    - Ethernet: the most used building wiring using RJ-45 connectors and very specific cabling. 
- Wireless
    - Wi-Fi: the most used wireless protocol (Wireless-Fidelity). 
    - NB: Bluetooth is mostly used to connect devices to the PC only

### Topoplogies
There are many different topologies which is a term used to explain how PCs connect to Switches and Routers to connect within that topology and outside to the Internet (unless it is a pure local network). 

#### LAN
@@@
Insert diagrams for the above, in Markdown format
@@@

#### MAN
@@@
Insert diagrams for the above, in Markdown format
@@@

#### WAN
@@@
Insert diagrams for the above, in Markdown format
@@@

________________________________________
## Addresses & Routing
IP addressing assigns a logical location to a device on a network so data can reach it across networks, subnetting splits a larger network into smaller logical subnetworks, and a MAC address provides a permanent hardware identifier for direct delivery within a local network.
  
### IP Address
An Internet Protocol (IP) address is a logical address assigned to a NIC's physical address or physical ID or MAC (see below). Unlike the physical hardware ID, an IP address can change when a device joins a different network or gets a new address via DHCP (see below) or an ISP (Internet Service Provider). There are two types of IP addresses:
- IPv4: A 32-bit address written as four decimal numbers separated by dots (for example, 192.168.1.10). It supports roughly 4.3 billion total addresses.
- IPv6: A 128-bit address written in hexadecimal groups (for example, 2001:0db8:85a3:0000:0000:8a2e:0370:7334) created to overcome IPv4 exhaustion.
  
### MAC Address
A Media Access Control (MAC) address is the physical address burned into a device's NIC at the factory. It operates at TCP/IP's Data Link Layer for local delivery between directly connected devices on the same network segment (including a Router to move to another network).
  
- Format is Typically a 48-bit hexadecimal value, such as 00:1A:2B:3C:4D:5E.
- Structure: The first half (OUI) identifies the hardware manufacturer, and the second half (UAA) is a unique serial number assigned by the manufacturer.
- Role with IP: When a device sends data on a local network, it uses IP addresses to know the logical source and destination, and uses MAC addresses (resolved via ARP) to deliver the frame to the local target or default gateway router.

The key take-away form MAC addressess is that they are unique and tied to the device on which the NIC is installed. Regardless of where this device connects, it has always the exact same MAC address. This in contract to the IP address which can be different depending on the network the device is connecting to. This becomes important in DHCP, see below. 
  
### Subnetting
Subnetting divides a larger IP network into smaller subnets by borrowing host bits for the network/subnet portion. A subnet mask (such as 255.255.255.0) or CIDR notation (such as /24) shows how many bits belong to the network. Subnetting helps by:
- Reducing broadcast traffic and improving network performance.
- Isolating departments (like Sales and Engineering) for better security.
- Using IP addresses more efficiently
  
A subnet is created by the use of a Router a.k.a. Network Gateway. Any device on one side of the router know they can talk directly to any IP address part of the same subnet. If the IP address is outside of the subnet, then the only thing a device needs to know is: where is the Router that manages connection to outside of my subnet. Each PC in a Subnet thus needs to know three aspects of that subnet it belongs to:
- Its own IP address
- The subnet mask, which explains which IP addresses are within that subnet, and thys by extension all the other IP addressed that are outside the subnet.
- The default gateway, which is the IP to address messages to if a target IP-address is outside the subnet. 
  
### NAT
Network Address Translation (NAT) is a networking technique where a router rewrites IP addresses—and often port numbers—in packet headers as traffic moves between a private local network (such as 192.168.1.0/24) and the public internet. Originally introduced in 1994 via RFC 1631 to relieve IPv4 address exhaustion, it lets many internal devices share public IPv4 addresses while keeping private addresses hidden from the outside.
  
How NAT Addressing Works
- Outbound translation: A laptop at 192.168.1.10 sends a request to a web server at 93.184.216.34, and the NAT router rewrites the private source IP to its public WAN IP (203.0.113.5) while logging the mapping in a translation table.
- Return routing: When 93.184.216.34 replies to 203.0.113.5, the NAT router checks its translation table and rewrites the destination back to 192.168.1.10.
- Static NAT: Maps one private IP (192.168.1.50) permanently to one public IP (203.0.113.50), typically for internal web or mail servers that need consistent external reachability.
- Dynamic NAT: Maps private IPs (192.168.1.10–192.168.1.99) on demand to a shared pool of public IPs (203.0.113.10–203.0.113.20), dropping or queueing new connections if all 11 public addresses are busy.
- Port Address Translation (PAT / NAT Overload): Maps many private IPs to a single public IP (203.0.113.5) by assigning unique external port numbers—for example, mapping 192.168.1.10:50100 to 203.0.113.5:40001 and 192.168.1.11:50100 to 203.0.113.5:40002—making it standard on home and small business routers.

NAT is extensively used in corporations (to obfuscate the internal IP address of servers and clients alike) as well as by ISP provided routers: the WAN facing IP address is a true IP address that cannot be taken by anyone else. The LAN facing IP addresses of all the devices are likley not unique because the nr of IP addressed in the world is limited.
________________________________________
## DHCP
DHCP (Dynamic Host Configuration Protocol) is a TCP/IP application layer protocol that automatically assigns IP addresses and other network settings to devices connecting to a network. It uses UDP (ports 67 for servers and 68 for clients) so devices can get configured without manual setup.
    
### Details provided by DHCP 
Along with an IP address, DHCP provides several additional network parameters:
- Subnet mask: Defines the local network segment.
- Default gateway: Routes traffic outside the local network (such as to the internet).
- DNS server addresses: Translates domain names into IP addresses.
- Lease time & options: Sets how long the address is valid and provides extra settings (like NTP time servers or specialized device options).

### Flow
DHCP relies on the availability of a DHCP server. Assuming such server exists in a network, then devices likes PCs and smartphones obtain an address through a four-step exchange:
1. Discover (DHCPDISCOVER): A new client broadcasts a request to find available DHCP servers.
2. Offer (DHCPOFFER): A server replies with an available IP address, lease terms, and network settings.
3. Request (DHCPREQUEST): The client broadcasts acceptance of a chosen offer.
4. Acknowledge (DHCPACK): The server confirms and records the lease, allowing the client to use the settings.
  
The above steps are performed over UDP which is typically used for non-address specific communications, which DHCP is because the whole purpose is to *get an address*!
  
### Address Reservation
There are cases where one particular device like a laptop always needs to have the same IP address when on a DHCP enabled network, but there are no such requirements if the laptop is used in another network. In that case, it is possible to "reserve" an IP addresss on the first DHCP server. This IP address is then tied to the MAC-address of the Laptop (which is always the same!).
________________________________________
## DNS
The Domain Name System (DNS) translates human-readable names (like example.com) into IP addresses (93.184.216.34). Remeber that Addressing and Routing always goes through IP addresses which are resolved to MAC addresses which resolve to devices that have the NICs with those MAC addresses.

DNS uses a network of different levels of DNS Servers:
- Recursive Resolver: this level acts as an intermediary (often run by your ISP or a public DNS provider) that receives your device's request to find an IP for a given Name.
- Root Nameserver: The top of the DNS hierarchy; it does not hold the final IP address, but directs the Recursive Resolver to the right Top-Level Domain (TLD) nameserver.
- TLD Nameserver: Manages domain extensions (such as .com, .org, or country codes) and points the resolver to the domain's authoritative nameserver.
- Authoritative Nameserver: Holds the definitive DNS records (such as A, AAAA, CNAME, or MX records) and returns the actual IP address for the domain.
  
Step-by-Step Lookup Process:
1. Local Cache Check: operating system first check local memory and then local configuration files to see if they already know the IP address.
2. Query Recursive Resolver: If not found locally, your device sends a query—usually over UDP port 53—to a Resolver.
3. Ask the Root Server: If the Resolver's cache is empty, it asks a root nameserver where to find the TLD server.
4. Ask the TLD Server: The resolver queries the TLD server (for example, .com), which points to the authoritative nameserver for example.com.
5. Get the Final IP: The resolver queries the authoritative nameserver, receives the IP address, caches it for future use based on its Time-To-Live (TTL), and sends it back to your device.
6. Connect to the Server: Your client application uses that IP address to request the service.
  
<div style="break-after: page;"></div>

*********************************************
# KERNEL
 
The Linux Kernel is the monolithic heart of the operating system that runs in privileged kernel mode with direct access to hardware. The logic of the Kernel is explained through the Linux following sub systems:
  
- [Overview](#overview)
- [Process Management](#process-management) 
- [Memory Management](#memory-management)
- [Device Management](#device-management)
- [Virtual File System](#virtual-file-system)
- [System Call Interface](#system-call-interface)
- [Inter Process Communication](#inter-process-communication)
- [Network Management](#network-management)
- [Security](#security)
- [System Clock](#system-clock)
________________________________________
## Overview
The Linux Kernel as well as most of the applications part of GNU Linux are primarily written in the C programming language. Since recently, 2025, Rust is a core language as well and will become increasingly important in Linux. C uses libraries which can be found as part of the Linux Distribution (discussed later).
  
In any Operating System, the user interface is the outermost portion of the operating system, and the kernel is the innermost. It is the software that provides basic services for all other parts of the system, manages hardware, and distributes system resources. 
  
Typical components of a Kernel are interrupt handlers to service interrupt requests, a scheduler to share processor time among multiple processes, a memory management system to manage process address spaces, and system services such as networking and interprocess communication. On modern systems with protected memory management units, the kernel typically resides in an elevated system state compared to normal user applications. This includes a protected
memory space and full access to the hardware. This system state and memory space is collectively referred to as kernel-space. Conversely, user applications execute in user-space. They see a subset of available resources and can perform certain system functions, directly access hardware, access memory outside of that allotted them by the kernel, or otherwise misbehave. When executing kernel code, the system is in kernel-space executing in kernel mode. When running a regular process, the system is in user-space executing in user mode. A user runs software to achieve something through, and on, hardware (keyboards, screens, network card). But we said earlier that only the Kernel interacts with that hardware, so how does an application get anything done through the Kernel? This is achieved through Sytem Calls made through the system Call Interface. 
________________________________________
## Process Management
Linux process management controls how programs are created, scheduled, interrupted, and terminated by the kernel. Every running program is represented inside the Kernel by a data structure called process descriptor which has a C structure called `task_struct`. This structuretracks everything the Kernel needs to manage the execution of a process.

### Overview  
A process represents a running command or program and is an abstraction through which *system resources* are managed. Essential system resources from the Kernel's perspective are composed of:
- CPU: measured in % usage and add up to 100%. 
- MEM (RAM, Swap): measured in kByte, MByte, GByte, etc
- I/O -> Network read/write, Disk in/out, keyboard stroke, etc., measured in read/write events

There are three CPU times: user (user, us), system (sys, sy) and idle (idle, id). System time is spent in Kernel space, the privileged core of the OS that manages hardware and system resources (read/write disk, read/write network, alloc/free memory). 
User time is spent on performing the intended logic of a command. If a processes has a high sys, it means the process spends much time on overhead (= inefficient). 
When the CPU does nothing, that time is spend on CPU idle time (PID 0). 
 
Note that from a Kernel perspective I/O is not limited to disks; it encompasses any communication between CPU/RAM and external devices e.g., disks, network cards, keyboards, terminals. However, when system commands like `top` and `vmstat` refer to I/O, they specifically point to disk reads/writes.

In Linux difference is made between a Process and a Thread which will be disclosed later. Therefore, Linux used the more generic term Task to define either Process or Thread. 
Differences will be made clear where relevant. 
  
### Properties
A process has several properties:
- PID: process' ID, a nr from 0 - 4 194 304 on 64-bit systems
- PPID: parent PID, all PIDs track back to PID 1 (sytemd or init, explained later)
- UID: user who created the process
- EUID: effective UID, determines resources that can be used (relevant for setuid commands).
- Memory Maps -> pointers to the process' virtual address space (see [Memory Management](#memory-management)) including:
    - Code
    - Initialised and uninitialised data
    - Heap (Flexible and Dynamic, Long lived part of memory, much larger in size)
    - Stack (Last in & First Out, faster region of memory, short lived and small) 
- File Descriptors: table of open files, sockets and pipes the process is currently using
- State -> 
    - R (running)
    - S (sleeping)
    - D (uninteruptable sleep, waiting for disk or network I/O)
    - T (Stopped, no CPU, but uses MEM, and can be restarted)
    - Z (zombie) -> see below for details
  
### Lifecycle
Processes (and Threads) follow a specific life cycle using system calls (explained in details later), i.e., the Kernel is heavily involved! The example below assumes a Bash session through the `bash` process in which the `ls` command is run.
- `fork()` -> parent bash process duplicates itself into a new child process and returns two values: 0 returned to the child process (so the child process knows its role) and the PID of the child process which goes into the Kernel's process table and is returned to the parent process. 
NB: C functions cannot return multiple values, but within C functions it is possible to use pointers and alternatively, the function can return a structure, which can have multiple values. 
- `exec()` -> child process replaces its memory (a duplicate from the parent process `bash`) with the code for the `ls` command.
- `wait()` -> parent invokes the wait system call so no other process can intervene with the parent process i.e., the user cannot prematurely get back to the bash prompt.
- `exit()` -> the child process for `ls` finishes displaying output and then exits. It puts itself in a defunct state in the system process table (a Zombie) allowing its parent to complete the life cycle.
- `wait()` -> the parent process captures the `exit()` signal, terminates the child process (destroys PID in process table, clears MEM) and then completes `wait()`.

A permanent Zombie process is created when the parent process fails to read the termination status of the child process using the `wait()` or `waitpid()` system calls. 
The only way to "kill" a zombie process is to terminate the parent process. Once the parent is dead, the Kernel adopts the Zombie and automatically clears it from the process table.

### Scheduler
Because there are usually more runnable tasks than CPU cores, the scheduler decides which task runs next and for how long. Linux uses preemptive multitasking, meaning the kernel can forcibly pause a running process so another can use the CPU. 
 
For standard tasks, Linux historically used the Completely Fair Scheduler (CFS) —and in newer kernels (6.6+), the Earliest Eligible Virtual Deadline First (EEVDF) algorithm— to divide CPU time fairly:
- Virtual Runtime (vruntime). The kernel tracks how long each process has run, weighted by its nice value (-20 is highest priority, +19 is lowest), see below.
- Favoring Responsiveness. A CPU-heavy process accumulates vruntime quickly. An interactive app (like a text editor) sleeps while waiting for keystrokes, keeping its vruntime low. When you press a key, the scheduler sees its low vruntime and immediately preempts the CPU-heavy task so the interface feels snappy.
- Context Switching. When switching tasks, the kernel saves the outgoing process's CPU registers and stack pointer into memory, loads the incoming process's state, and switches virtual memory mappings (see more details below).

### Process Priority
Processes have the notion of *priority* which is used by the scheduler. The Normal process priority is calculated as : PR = 20 + NI 
in which NI (nice) ranges from -20 to 19, default = 0 
The PR for normal process thus lies in the range: 0 <= PR <= 39. 
  
Real-time process priority: PR = -1 - `rt_prior`
in which `rt_prior` ranges from 1 to 99
The range for the priority PR for real-time process is thus: -100 <= PR <= -1. 
NB: NI is not used for RT processes!
  
The total range for PR is thus -100 to 39 or (highest prio to lowest prio).
  
Anyone can make a process nicer (lower scheduling prio), but only root can make a process less nice (higher scheduling priority). A process can be given a nice nr when launched, or it is possible to change the niceness of a running process with renice. 
  
### Signals
Signals can be sent to processes to deal with new information. Such signals can come from kernel, applications or users via shell commands). A signal is either handled by the process itself (if it has routines to deal with it) or by the Kernel. The `kill` command allows to send such signals to running process. There are many signals that can be sent: 

|Nr |Label |	Default Action |	Explanation |
|---|---|---|---|
|1	|SIGHUP	|Terminate	|Hangup. Sent when a controlling terminal closes; often used to tell background processes to reload their configuration files.|
|2	|SIGINT	|Terminate	Interrupt. |Sent when you press Ctrl+C in a terminal to politely interrupt a running process.|
|3	|SIGQUIT| Core Dump	Quit |Sent when you press Ctrl+\; terminates the process and generates a core dump for debugging.|
|4	|SIGILL	|Core Dump	|Illegal Instruction. Sent when a process attempts to execute a malformed, unknown, or privileged CPU instruction.|
|5	|SIGTRAP|Core Dump Trace/Breakpoint Trap| Used by debuggers to pause execution when a process hits a breakpoint.|
|6 |	SIGABRT|Core Dump	Abort|Sent by the process itself (via the abort() function) when it detects a critical internal error.|
|7	|SIGBUS |Core Dump Bus Error|Sent when a process attempts invalid physical memory access or misaligned memory addressing.|
|8	|SIGFPE	|Core Dump	Floating-Point Exception |Sent on fatal arithmetic errors, such as dividing by zero or numeric overflow.|
|9	|SIGKILL |Terminate Kill |Forces immediate termination. It cannot be caught, blocked, or ignored by the process.|
|10 |SIGUSR1	|Terminate User-Defined Signal 1.|Reserved for custom behavior defined by the programmer.|
|11	|SIGSEGV |Core Dump	Segmentation Fault |Sent when a process tries to read or write to a restricted or unallocated memory address.|
|12	|SIGUSR2 |Terminate	User-Defined Signal 2 |A second signal reserved for custom application-specific tasks.|
|13	|SIGPIPE |Terminate	Broken Pipe |Sent when a process writes to a pipe or socket whose reading end has been closed|
|14	|SIGALRM |Terminate	Alarm Clock |Sent when a real-time countdown timer set by the alarm() system call expires.|
|15	|SIGTERM |Terminate	Termination |The default signal sent by the kill command; asks a process to shut down gracefully and clean up resources.|
|16 |SIGSTKFLT |Terminate Stack Fault |Obsolete signal originally meant for coprocessor stack faults (unused on modern Linux)|
|17 |SIGCHLD |Ignore  Child Status Changed |Sent to a parent process when one of its child processes stops, resumes, or terminates.|
|18 |SIGCONT |Continue	Continue |Resumes a process that was previously paused by SIGSTOP or SIGTSTP.|
|19 |SIGSTOP |Stop	Stop |Immediately pauses a process. Like SIGKILL, it cannot be caught, blocked, or ignored.|
|20 |SIGTSTP |Stop	Terminal Stop |Sent when you press Ctrl+Z to suspend a foreground job; unlike SIGSTOP, it can be caught or ignored.|
|21 |SIGTTIN |Stop	Terminal Input for Background Process |Pauses a background process that attempts to read from the controlling terminal.|
|22 |SIGTTOU |Stop Terminal Output for Background Process |Pauses a background process that attempts to write to the terminal (when configured).|
|23 |SIGURG |Ignore	Urgent Socket Condition |Notifies a process that high-priority ("out-of-band") data has arrived on a network socket.|
|24 |SIGXCPU |Core Dump	CPU Time Limit Exceeded |Sent when a process exceeds its soft limit for CPU execution time.|
|25 |SIGXFSZ |Core Dump File Size Limit Exceeded |Sent when a process tries to grow a file beyond the allowed maximum size.|
|26 |SIGVTALRM |Terminate Virtual Alarm Clock |Sent when a timer counting only the CPU time used by the process expires.|
|27 |SIGPROF |Terminate	Profiling Timer Expired |Used by code profilers; triggers when both process CPU time and system time elapse.|
|28 |SIGWINCH |Ignore Window Size Change |Sent to terminal applications (like vim or htop) when the terminal window is resized.|
|29 |SIGIO |Terminate I/O Now Possible |Notifies a process that asynchronous input/output is ready on a file descriptor (also aliased as SIGPOLL).|
|30 |SIGPWR |Terminate Power Failure |Sent by power-monitoring processes (like UPS software) when system power is failing.|
|31 |SIGSYS |Core Dump Bad System Call |Sent when a process passes invalid arguments to a kernel system call (often triggered by seccomp sandboxes).|
  
Signals are issued by the Kernel or a user directly or indirectly through an application unlike *Interrups* which are created by hardware and sent to the Kernel. The above are standard for the current version of the Linux version 7.0. An additional 32-64 signals are available to define custom equeued events. 
  
Not every Process reacts to or accepts all signals the same way, even though the kill command can attempt to send any supported signal to a process. There are various reasons why a processs handles signals differently: 
  
- Custom handlers & ignoring: Programs can catch, block, or ignore most signals (like `SIGTERM`, `SIGINT`, or `SIGHUP`). A process might ignore `SIGTERM` or handle `SIGHUP` by reloading config instead of exiting.
- Uncatchable signals: `SIGKILL` (9) and `SIGSTOP` (19) cannot be caught, blocked, or ignored by a process because the kernel handles them directly.
- Special process states: Zombie processes are already dead (just waiting for their parent to read their exit status), and processes stuck in uninterruptible sleep (D state, often waiting on I/O) won't act on signals until that state clears.
- Permissions: You can generally only signal processes you own (unless you have root or matching capabilities).

Quick signal basics:  
- Try `SIGTERM` (15) first: Lets the process clean up and exit gracefully (default for kill <PID>).
- Use `SIGKILL` (9) as a last resort: Forces immediate termination without cleanup.
- Pause and resume: Use `SIGSTOP` (19) to pause and `SIGCONT` (18) to resume.
- List signals: Run `kill -l` to see the signals available on your system
  
### Interrupts
Nearly all architectures, including all systems that Linux supports, provide the concept of interrupts. When hardware wants to communicate with the Kernel, it issues an interrupt that literally interrupts the CPU, which in turn interrupts the Kernel. A number identifies interrupts and the kernel uses this number to execute a specific interrupt handler to process and respond to the interrupt. For example, as you type, the keyboard controller issues an interrupt to let the system know that there is new data in the keyboard buffer. The kernel notes the interrupt number of the incoming interrupt and executes the correct interrupt handler. The interrupt handler processes the keyboard data and lets the keyboard controller know it is ready for more data. To provide synchronization, the kernel can disable interrupts—either all interrupts or just one specific interrupt number. In many operating systems, including Linux, the interrupt handlers do not run in a process context. Instead, they run in a special interrupt context that is not associated with any process. This special context exists solely to let an interrupt handler quickly respond to an interrupt, and then exit. These contexts represent the breadth of the kernel’s activities. In fact, in Linux, it can be generalised that each processor is doing exactly one of three things at any given moment:
- In user-space, executing user code in a process
- In kernel-space, in process context, executing on behalf of a specific process
- In kernel-space, in interrupt context, not associated with a process, handling an
interrupt.

This list is inclusive. Even corner cases fit into one of these three activities: For example, when idle, it turns out that the kernel is executing an idle process in process context in the Kernel (`PID 0`).

### Context Switching
Context switching in Linux is the kernel-managed process of saving the execution state of a currently running task (a process or thread) and loading the saved state of another task so a single CPU core can share its time among multiple programs. Because this happens thousands of times per second, it creates the illusion that applications are running simultaneously. 
 
How It Works 
In Linux, both processes and threads are represented internally as schedulable tasks using the `task_struct` data structure. When the Linux kernel scheduler triggers a switch via its internal `context_switch()` function, it performs three main steps: 
1. Save Current State. The Kernel pauses the active task and stores its "context"—including CPU register values, stack pointers, and the program counter (the address of the next instruction)—into memory.
2. Switch Memory Context. If switching between two separate processes, the kernel updates the virtual memory page tables (`switch_mm`) so the new process accesses its own isolated memory space. (If switching between threads of the same process, they share memory, making this step much faster.)
3. Restore Next State. The kernel loads the saved registers and program counter of the incoming task onto the CPU, allowing it to resume execution from the exact instruction where it previously left off.
 
Types of Context Switches 
Linux tracks context switches in two distinct categories (visible in tools like `/proc/[pid]/status` or `pidstat`):
- Voluntary (`nvcsw`). Occurs when a task willingly gives up the CPU because it cannot proceed yet—for example, when it is waiting for disk I/O, network data, or a mutex lock to become available.
- Involuntary (`nivcsw`). Occurs when the kernel forcibly preempts a running task. This happens when the task's allocated CPU time slice expires or when a higher-priority task wakes up and needs immediate CPU time.
 
### Load
Because a process' execution depends on the total of CPU, MEM and I/O, a notion of "load" which tracks demand across those system resources in a single nr through a count of processes in a given state at a given time. Unlike other Unix systems that only measure CPU demand, Linux load includes tasks actively using or waiting for the CPU *and* tasks waiting for uninterruptible disk or network I/O! A Linux load is thus a count of R and D processes at any point in time, often measured over three different time intervals (1, 5, and 15 minutes). These time intervals act as a exponentially damped moving averages of load. Load count can be compared to CPU core count:
- load count < nr cores: machine has idle resources, ok
- load count = nr cores: machine is using all its resources, ok
- load count > nr cores: machine is overloaded, nok
 
If load is high, but CPU% is low, then that indicates a high nr of D processes i.e., processes waiting for disks (long disk writes) or network disk issues (NFS broken). 
 
### Daemons
Daemons are specialised, long-running processes that execute in the background without a direct user interface i.e., detached from a TTY. Such specialised processes are often (but not always named with a trailing 'd' e.g., `sshd`, `httpd`, `ntpd`. Daemons are launched by `systemd` (see [INIT SYSTEM](#init-system) ) and are managed or controlled by system services e.g., `systemctl`. All daemons are processes, but not all processes are daemons. Key differences are that regular processes: 
- Run in foreground and are attached to a TTY (a daemon is detached from a TTY);
- Expect user input (daemons listen for system events, network requests and run quietly);
- Are started and stopped by a user (daemons often start at boot time managed by `systemd` and run continuously until the system shuts down). 
 
Daemons are explained later in the dedicated section Init.
 
### Thread
Unlike some operating systems that treat processes and threads as entirely different entities, Linux implements a 1:1 threading model where every thread is a kernel-scheduled task using the same `task_struct` structure:
- The `clone()` System Call is used to create both processes and threads. When creating a thread simply special flags are passed (`CLONE_VM`, `CLONE_FS`, and `CLONE_FILES`) telling the kernel to share resources rather than duplicate them (and by not duplicting, this `clone()` is faster for threads than processes). Typically memory is not duplicated but shared. 
- PIDs and TGIDs. Inside the kernel, every task has its own unique ID (`task_struct->pid`). For user-space compatibility, Linux groups threads together under a Thread Group ID (TGID). Calling `getpid()` returns this shared TGID (what users think of as the Process ID), while `gettid()` returns the individual thread's unique kernel ID. 
 
### kworker
In the Linux Kernel, certain operations (such as hardware interrupts) must execute quickly and cannot sleep (`block`). When a driver or Kernel subsystem needs to perform a heavy or blocking task—like writing to disk, handling network packets, or managing ACPI power events—it delegates that work to a *kworker*.
- The Workqueue Mechanism: Kernel subsystems create work_struct items (representing a function to run) and place them onto a *workqueue*.
- Worker Pools: The Kernel maintains pools of kworker threads. When work is queued, an idle kworker thread wakes up, pulls the task from the queue, and executes the function.
- Dynamic Scaling: The concurrency-managed workqueue (`cmwq`) subsystem dynamically spawns or destroys kworker threads depending on CPU load and the number of pending tasks.
- Execution Context: Unlike interrupt handlers, kworker threads run in process context. This means they can safely sleep, allocate memory, and wait for locks or I/O without freezing the CPU.
 
The kworker pools are integral part of the Process Management sub-system: they use `task_struct`, they have their own PID and are scheduled by the CPU scheduler. However, a major difference is that they have no memory allocated to them in the Memory Subsystem (next section): `mm` pointer is NULL). This means kworkers only operate in kernel address space making context switches very fast (which is what the kworkers' purpose is!)
  
Naming conventions. 
When viewing processes via commands like `ps` or `top`, names formatted like `kworker/u16:2-events` or `kworker/0:1H` will appear:
- 0 or u16: 0 indicates the thread is bound to CPU core 0. u16 indicates an unbound thread (not tied to a specific CPU) belonging to worker pool 16.
- :1 or :2: The worker thread ID within that specific pool.
- H: Indicates a high-priority worker thread.
- "-events" (or similar): The name of the specific workqueue or subsystem currently utilizing the thread (e.g., `kblockd` for block I/O, `nvme`, or `events`).
  
### Key Processes
The following are essential Linux processes:
- PID 0 -> idle process or sched, a core part of the Kernel
- PID 1 -> init or `systemd` process, see under Startup and Shutdown later in this section.
________________________________________
## Memory Management
Linux uses Virtual Memory (VM) which abstracts Mem or Memory (physical memory, RAM) and Swap (memory on disk) away from processes. Linux divides VM into pages of 4096 bytes (in general). Each process gets a block of *continuous* VM. The CPU's Memory Management Unit (MMU) combined with the page table maintained by Linux translate VM pages into physical RAM addresses (or swap addresses). Linux allocates memory "just-in-time": a process that is started from a command will see some VM reserved, but it is not until the process tries to read/write to that VM space that a page fault occurs (there is no RAM mapped yet) at which point Linux will map that VM page to RAM addresses and the process can use it. 
  
To make the system lightning fast, Linux avoids leaving RAM completely empty or unused. It uses idle RAM for:
- Page Cache: temporarily storing frequently accessed data and files read from disk.
- Buffer Cache: Storing raw disk block information. If a new application suddenly needs RAM, the kernel instantly repurposes these caches, which is why the "available" metric in tools like `free` is the most reliable measure of true usable memory. 
  
When RAM fills up, Linux shifts inactive or less frequently used pages of memory out of RAM and onto a designated disk partition known as Swap space. This prevents programs from crashing when physical memory is depleted, though it introduces a performance penalty because reading from a disk is 100-1000x slower than reading from RAM.
  
The MMU manages both paging and swapping: 
- Paging: Divides and moves memory in small, fixed-size pieces (usually 4KB) between RAM and disk storage as needed.
- Swapping: Moves an entire process address space completely out of RAM into secondary storage (swap space) and back.

Paging is thus done per-page in the VM for active memory efficiency, whereas swapping deals with whole programs.
________________________________________
## Device Management
Linux kernel device management works by abstracting hardware into files and using modular drivers to bridge user-space applications with physical components. Following the Unix philosophy that "everything is a file(descriptor)", the kernel exposes hardware through standardized interfaces so applications do not need to know low-level hardware details. 
 
### Overview
When a device is plugged in or booted up, the Kernel combined with hardware signals processes it through a layered flow:

```  
Hardware → Kernel & Driver → sysfs → udev → /dev → Application
```
  
This flow is detailed below: 
- Hardware Detection: bus subsystems (like PCI or USB) detect physical hardware and notify the Kernel.
- Driver Binding: the Kernel matches the hardware ID to an appropriate driver through its loadable kernel modules framework (see below) and emits a uevent (kernel event) to user space.
- `sysfs` (`/sys`): the kernel exports an in-memory Virtual Filesystem `sysfs` containing structured metadata, power states, and device hierarchies allowing users *and* `udev` to read from!
- `udev`: the user-space device manager daemon listens for uevents via Netlink sockets. It checks rules in `/etc/udev/rules.d/` to load necessary modules, apply permissions, and create persistent device names.
- Device Nodes (`/dev`): udev dynamically creates special device files in `/dev` (such as `/dev/sda` for a disk) that applications read from or write to

Below is the most relevant application of this: adding a disk. The reason to choose disks is twofold: replacing or adding disks is far more common than replacing a screen of keyboard (which is mostly detected during startup anyway). The second reason is that in the logic of the Kernel the essential steps are the same! 
 
### Disk - Physical
When a physical disk is connected to a running Linux system e.g., a USB key, the following happens:
- Storage Controller receives a physical signal from disk
- Kernel matches disk to a driver from the Loadable Kernel Modules for the disk
- Driver translates HW proprietary signals into language Kernel understands.
- Kernel can now export the hardware details into its sysfs mounted at /sys
- Kernel udev manager reads from this sysfs and creates a block device node, a special file representing the HW, in the `/dev` directory which gives user-space programs a way to read and write (R/W) the disk's raw sectors e.g., `/dev/sdb1` NB: user cannot yet write to this special file, for this he needs to mount the disk!
- User links or *mounts* the special file in `/dev` to a mountpoint, a directory somewhere in the file structure e.g., `/mnt/mntpoint` (which may need to be created first with `mkdir`): `mount /dev/sdb1 /mnt/mntpoint`. This mounts the device file `sdb1` to mountpoint and now the content of the disk is ready for use wihtin that mountpoint. Both `/dev` and `/mnt` are part of the VFS explained later.
  
Disk Numbers:
In `/dev` disks and partitions use a naming logic of: `[type][letter][nr]`.
- Type
    - `sd`: SATA, SCSCI, USB
    - `nvme`: NVMe (use PCI bus, connect directly to CPU)
    - `mmcblk`: eMMC storage e.g., SD cards, embedded devices
- Letter (order in which Linux detected the drive)
    - `sda`: first SATA drive, 
    - `sdb`: second SATA drive
- Number (partition within the drive)
    - `sda1`: first partition on sda drive
    - `sda2`: second partition on sda drive

Thus, `/dev/sda` is the entire first SATA or SCSCI drive and `/dev/sda1` is the first partition on that drive. With nvme disks the naming is a bit confusing: `/dev/nvme0n1p1`: the first partition (`p1`) on the first namespace (`n1`) on the first nvme disk (`nvme0`).

### Loadable Kernel Modules
Drivers are part of the Kernel as LKMs or loadable kernal modules. Thus, each new Linux version can add new drivers for new hardware (because new PCs, servers, disks, etc are continuously created). 
Loadable kernel modules (LKMs) are object files containing code that can be dynamically inserted into or removed from the running Kernel. They extend the core capabilities of the Kernel on demand —such as adding support for new hardware or filesystems— without requiring to rebuild the entire kernel or reboot the system.
  
Unlike standard applications that run in restricted "user space," an LKM executes directly in Kernel space. Once loaded, it becomes an integrated part of the running kernel and shares its full system privileges and memory space. When the module is no longer needed, it can be unloaded to free up system memory. Linux uses specific names and file extensions (`.ko` files). 
  
Common Uses  
- Device drivers: allows Kernel to communicate with hardware like graphics cards, USB devices, and network adapters.
- Filesystem drivers: enables the system to read and write different storage formats (such as ext4, NTFS, or NFS).
- Network protocols: allows implementing specialized networking features, packet filters, or firewall rules.
- System utilities: allows adding virtual terminals, binary format interpreters, or security monitoring tools.
   
Key Advantages & Risks  
- Resource efficiency. Keeping rarely used drivers out of the base kernel keeps the core OS lightweight and saves RAM.
- Faster development. Developers can test, debug, and update drivers quickly without waiting for full kernel compilations and system reboots.
- System stability and security risks. Because modules run with unrestricted hardware access, a bug in an LKM can crash the entire OS (kernel panic). Similarly, malicious LKMs (rootkits) can hide processes and bypass security controls, which is why modern OSs require cryptographic module signing.
________________________________________
## Virtual File System
Let's re-iterate that core Unix principle: "everything is as a file (descriptor)". This is based on a core kernel API that manages *all resources* with only four essential system calls: `open()`, `read()`, `write()` and `close()` and at least the following three standard streams in and out of commands: `sdtin`, `stdout` and `sterr`. When `open()` is called with a command it returns a *file descriptor* or `fd` or `FD` for that command. This `FD` is then used to read and write from, and to close. This philosphy means that files are essential in how Linux can operate at all! NB: in textbooks, notes, explanations and descriptions `FD` is used whereas in code `fd` is used more often. 
  
To facilitate the processing of this file concept, the Kernel uses the Virtual File System (VFS). The VFS provides an abstraction layer for file operations across different File Systems (explained below) running on different hardware.
  
The VFS is thus the Kernel level-virtualisation of several aspects related to creating, reading, writing and deleting files. Before diving into how VFS achieves this, let's first look at how a *user* actually sees a file. 
  
### File 
From a user perspective a file in Linux has several properties. The essential parts of a file are shown when using a command like `ls -l` or `ls -li` (the "i" option shows the inode):
```  
37794968 -rwxr-xr-- 1 sandman sandman 6602 Nov 14 17:18 backup.sh
```
  
- Inode nr: 37794968 in above output, the unique id of the file within the filesystem (further explained below) 
- File Type: the first character on above output: regular file (-), directory (d), symbolic link (l), block device file (b), character device file (c), named pipe(p) and local socket file (s)
- File Permissions: the next 9 characters i.e., `rwxr-xr--` which means: 
    - 3x user access rights: `r` (read), `w` (write), `x` (execute) 
    - 3x group access rights: `r` (read), `-` (not write), `x` (execute) 
    - 3x others access rights: `r` (read), `-` (not write), `-` (not execute)
- Ownership: user (UID) and primary group (GID), both sandman in above example. The above user rights are for user sandman (the first sandman) and group sandman (the second sandman). 
- File size: size in bytes
- Timestamp: modified time (content modification), shown in above example as Nov 14 this year @ 17:18. 
- Timestamp: other (details kept, but not displayed in above output)
    - birth time (original creation)
    - access time (atime)
    - changed time (metadata: owner, permissions)
- Link count: nr of hard links pointing to file, the first nr before the UID, in this case 1
- Data block pointers: pointers to physical sectors data is stored on (not shown on the output, but known to the system, explained later)
- Advanced attributes via `lsattr` (explained later) 
 
NB: the format of the above output can be tweaked with many different `ls` options and can be extended using other commands. These will be addressed in *Linux Admin*. 
NB: the fact that user and group are both 'sandman' in the above output is because the Linux installation on which this note was written is on a Laptop and elaborate user/group configurations are unnecessary and default to GID = UID. 
NB: the type of file does not necessarily have to be represented on a physical disk. Inodes are also used in the VFS for sockets for example and they may live entirely in the virtual VFS namespace. 
  
The file type "Directory" is just a table of inodes vs file names. When doing `ls filename` Linux fetches the inode mapped to "filename" in that table, and from the inode Linux gets all details of the actual file. A file does thus not actually know its own name it only knows its inode! The filename is thus only known to the "Directory" that holds the file!
   
The permissions of the containing directory determine the ability to rename and delete files. Specifically, to delete/rename a file, a user needs to have write and execute rights i.e., transversal permissions on the containing directory, and the file in question must not be immutable. (Under these circumstances, a non-privileged user can even delete files owned by root.)
 
Sticky Bit 
The sticky bit is a permission flag in Unix-like operating systems that restricts who can delete or rename files inside a shared directory to the file's owner, the directory's owner, or the root user. Even if multiple users have write permission to the folder, they cannot remove or rename files or directories owned by others. It looks like this in with `ls -l`:

```
-rwxr-xr-T 1 sandman sandman 0 Nov 20 14:35 somefile
```

The "T" signifies that other users cannot delete the file except owner user and group user. 
 
Set UID 
The Set UID or SUID is a special access right on an executable file. Instead of running such file with the access rights of the user running the command, it will be run with the access rights of the owner of the file (most often root). This is sometimes required for the execution of the program, yet withoug risking damage to the system. For example setting a user's own password. Running `ls -l` on the `passwd` binary will show:

```
-rwsr-xr-x 1 root root 64152 May 30  2024 /usr/bin/passwd
```
  
Restricted Deletion  
It is possible to restrict deletion of files to only the owner of the files (and privileged users), by setting the 'sticky bit' (also known as the 'restricted deletion flag') on the containing directory using: chmod +t directory. A directory with the sticky bit set, displays a 't' (e.g. drwxr-xr-t) this can also be set in 'octal' form by prefixing the 3 digit octal code with a '1' e.g., chmod 1755 directory. Linux ignores sticky bit on files - although some other operating systems do assign meaning to it. 
  
Read Permissions  
Note that read permission on the containing directory is not required to delete files. Without it, you will still be able to delete the file, if the full name is known, although you will not be able to 'read' the contents of the directory e.g., without read permissions you cannot run `ls`.
  
Immutable Files  
By making a file immutable i.e., `chattr +i` neither the owner nor other users (including privileged users) will be able to delete (or rename, link to, or modify) the file, even if they have write permissions on the directory (only the superuser can remove this). 

### File Descriptor
It was mentioned above that anything in Unix is a file (descriptor). This is an essential concept and needs to be well understood. 
 
A file descriptor (`FD`) is a small, non-negative integer handle that a process uses to refer to an open input/output resource—such as a file, pipe, network socket, or terminal—managed by the operating system kernel. This is worth re-iterating: an `FD` is an integer nr, *specific to a process*. An `FD` refers or maps to an actual resource which is often a file, but can also be something else maintained within the VFS of the Kernel including network resources. The `FD` is part of Process managment, but its pointer is into the VFS. 
 
Every Linux process automatically starts with three reserved standard descriptors:
- `FD` 0 (`stdin`) : Standard input (keyboard) loaded as a character device in `/dev`.
- `FD` 1 (`stdout`): Standard output (screen) loaded as a character device in `/dev`.
- `FD` 2 (`stderr`): Standard error (also screen) loaded as a character device in `/dev`.
 
As a result, the next available file descriptor is 3 (`FD 3`) and this nr will be assigned when a process opens a new file, a network socket, or a pipe. For a given process, the Kernel maintains the fd for each process in `/proc/<PID>/fd`. The `proc` directory is an in-memory representation of all running processes mounted to `/proc`. Note that certain processes like `systemd` can have many file descriptors. 

As mentioned, the `FD` is per process. So if process A opens `notes.txt` and gets `FD 3`. Process B opens a network socket and also gets `FD 3`. Each process looks up 3 in its own private kernel table, so they point to completely different resources.
   
### Root Directory
The Linux VFS needs to start its knowledge and registration of files and directories somewhere, and it does this at the *root directory* (`/`). Any file or directory, be it on a local disk or a remote one will hang somewhere from the root directory. This is the start of the VFS implementation!
  
### Partition
A partition is a distinct, *logical section* of a physical disk that acts as an independent disk and can be "mounted" i.e., made available to the Kernel and user as a separate disk (as shown in the previous section). Linux typically has several standard partitions on the main disk from which it boots:
- `/` : the root directory
- `boot` : a small partition to boot system, mounted on `/boot` it holds `efi`, `grub` and `vmlinuz` (compressed Kernel image)
- `swap` : a dedicated space used in memory management, mounted on `/swap`
    - NB: on Ubuntu, swap is a file in `/` -> `/swap.img` or `/swapfile` 
    - Reason: easier to resize dynamically w/o re-partitioning!
- home : dedicated space for user drives, mounted on `/home`, but home can also just be part of `/`. 
  
Every drive has a *partition table* that tells the system how the drive has been partitioned.
- GPT (GUID Partition Table): the modern standard. Supports virtually unlimited partitions and drive sizes over 2TB.
- MBR (Master Boot Record): an older standard, limited to drives under 2TB and a maximum of 4 primary partitions.

It is possible to create more partitions then the partition table would allow you to by using *Logical Volume Manager (LVM)* which also has the advantage to allocate space dynamically. The logic of this is for a future version of this book. 

### File Systems
A File System is the underlying software architecture that dictates how raw bytes are written onto the physical disk. It determines and manages file name definitions, creation timestamps, and permissions. Typical filesystems include: `ext4`, `XFS`, `FAT32`, or `NTFS`. To create a file system in a partition one has to *format* that partition with the desired file system. 

Two key data-protection techniqeus should be discussed as part of file systems: *Journaling* and *Copy-on-Write (CoW)*.
  
1. Journaling a.k.a. Write-Ahead-Logging (WAL) is a logic to first write on a Journal the intended disk-write actions without actually making any changes, as follows:
    - Step 1 (Log): The file system writes the planned changes to the journal.
    - Step 2 (Execute): Once the Journal entry has been saved, the file system modifies the actual data in its original location on disk.
    - Step 3 (Clear): After the file system confirms the on-disk update was succesfull, the file system marks the Journal entry as complete.
  
Why Journaling is important  
If the power cuts out mid disk-write operation, the file system doesn't have to scan the entire hard drive upon reboot (which used to take hours). Instead, it simply reads the Journal. If an entry wasn't marked complete, the system either finishes the task or rolls it back, preventing corrupted files and broken directory structures. (Examples of file systems that implement this: NTFS, ext4). NB: the concept of Journaling is also extensively used in high-availability software packages including databases. 
  
2. Copy-on-Write (CoW) works like saving a new version somwhere else on the disk instead of overwriting the original disk content. A CoW file system never modifies existing data in place.
    - Step 1 (Copy & Modify): When editing a file, the file system leaves the original data blocks untouched. Instead, it writes the new, modified data into completely empty space on the drive.
    - Step 2 (Redirect): Only after the new data is completely and safely written to disk does the file system update its internal "map" (metadata pointers) to point to the new location instead of the old one.
    - Step 3 (Reclaim): The old data blocks are eventually marked as free space to be reused later.
  
Why CoW is important  
Because original data is never overwritten while an update is happening, a crash mid-write leaves the old version 100% intact—making partial, corrupted writes virtually impossible. Furthermore, because old blocks are kept intact, CoW enables instant, zero-cost snapshots (backups of your system at a specific point in time) and efficient file cloning without duplicating storage space. (Examples: ZFS, Btrfs, APFS).

### Inode Revisited
An inode (short for index node) is a data structure in a given filesystem. The inode stores metadata and disk block locations for a file or directory within the filesystem. Each inode has a unique inode number within its filesystem but (as we saw above) it does *not* store the file name nor the file's actual content. This also means that two different filesystems can (and will likely) have the same inodes. When Linux uses inodes in the VFS, it does not just use the inode, but more specifically the inode on a given device i.e., VFS uses `st_dev` (the device structure) and the `st_ino` (the inode structure) combined. 
  
Inode properties 
- Metadata & attributes: File type, permissions (read, write, execute), owner user ID (UID), group ID (GID), file size, link count, and timestamps (such as access, modification, and change times).
- Data block locations: Pointers or addresses showing where the file's data blocks are stored on the storage device.
  
Inodes in Practice 
- File names live in directories: A directory is a just a special file which stores filename and maps those human-readable file names to inode numbers. Renaming or moving a file within the same file system usually keeps the same inode number. A Directory, a special file, also has an inode!
- Hard links: Multiple file names (hard links) can point to the same inode number within the same filesystem, sharing the underlying file and metadata. 
- Hard LInk limitation: because hardlinks are inode links within a filesystem, it is not possible to create a hardlink to a file on another filesystem!
- Inode limits: Each file or directory typically uses one inode. If a file system runs out of inodes, new files cannot be created even if free disk space remains.

Inodes are a Unix concept. On FAT and NTFS, for example, there are no inodes. FAT has a completely different logic alltogether which Linux translates into "fabricated inodes" and the File Ids on NFTS are used as inodes (but are not entirely the same). 

### Loop Devices
A loop devices is a virtual block device that allows a regular file to be accessed as if it were a physical hard drive or disk partition. It bridges the gap between files in a filesystem and the operating system's hardware-level storage interface. It is heavily used for snap packages (see Package Management further below).

### Temp Filesystems
Temporary file systems (tmpfs) are mounted directly into RAM rather than a physical hard drive. They provide high-speed scratch space for caching, buffering, and intermediate processing. Because they are stored in memory, their contents are volatile and automatically wiped when the system reboots. Linux utilises these memory-backed file systems alongside conventional on-disk temporary directories to manage short-lived data efficiently.

### VFS Revisited
Armed with above knowledge we can now understand that the Kernel's knowledge of a filename on a filesystem in a mounted partition attached to the root directory is all in-memory and thus readily accessible.
________________________________________
## System Call Interface
Applications running on the system communicate with the kernel via *system calls*: 
  
`Apps ↔ System Call Interface ↔ Kernel ↔ Hardware`
  
There are various system calls the Kernel supports for differnt type of sub-systems:
  
### Process and Thread Control 
- `fork()` / `clone()`: Creates a new child process or thread.
- `execve()` : Replaces the current process image with a new program.
- `wait()` / `waitpid()`: Waits for a child process to change state or terminate.
- `exit()` : Terminates the calling process and releases its resources.
- `getpid()` : Returns the PID of the calling process.
- `kill()` : Sends a signal to a process.
  
### File and Directory Management 
- `open()` / `openat()`: Opens a file and returns a file descriptor.
- `read()` / `write()`: Reads data from or writes data to a file descriptor.
- `close()` : Closes an open file descriptor.
- `lseek()` : Repositions the read/write file offset.
- `stat()` / `fstat()`: Retrieves file status and metadata.
- `mkdir()` / `unlink()`: Creates a directory or removes a file link.
  
### Memory Management 
- `mmap()` / `munmap()`: Maps files or devices into memory or unmaps them.
- `brk()`: Adjusts the end of the program's data segment (heap).
- `mprotect()`: Sets access protections on a region of memory.
  
### Networking and I/O 
- `socket()` / `connect()` / `accept()`: Creates network endpoints, initiates connections, and accepts incoming connections.
- `recvfrom()` / `sendto()`: Receives or sends messages on a socket.
- `epoll_ctl()` / `poll()` / `select()`: Monitors multiple file descriptors for I/O readiness.
  
### Inter-Process Communication (IPC) and System Info 
- `pipe()`: Creates a unidirectional data channel for inter-process communication.
- `ioctl()`: Performs device-specific input/output operations.
- `clock_gettime()`: Retrieves current time from a specified clock.

### Practicality of System Calls
In reality an application typically calls functions in a library e.g., C library that in turn relies on the system call interface to instruct the Kernel to carry out tasks on the application’s behalf. Some library calls provide many features not found in the system call, and thus, calling into the kernel is just one step in an otherwise large function. For example, consider the familiar `printf()` function. It provides formatting and buffering of the data; only one step in its work is invoking `write()` to write the data to the console. Conversely, some library calls have a one-to-one relationship with the kernel. For example, the `open()` library function does little except call the `open()` system call. Still other C library functions, such as `strcpy()`, should (one hopes) make no direct use of the kernel at all. When an application executes a system call, we say that the kernel is executing on behalf of the application. Furthermore, the application is said to be executing a system call in kernel-space, and the kernel is running in process context. This relationship —applications call into the kernel via the System Call Interface— is the fundamental manner in which applications get work done in Linux!

### glibc
The GNU C Library (`glibc`) is the primary user-mode interface for system calls and standard C functions. It is the standard C library used by most Linux distros. It provides essential functions and gives programs basic building blocks to communicate with the Linux kernel e.g., opening files, allocating memory, networking, printing text to screen. Nearly every standard program on a typical Linux system relies on `glibc` to run. 
 
### Shared Objects
Instead of bundling a library's code directly inside every single application (which wastes disk space and RAM), Linux stores reusable code in `.so` (shared object) files which are files similar to the `.dll` files in windows. Multiple programs can load and share a single `.so` file in memory at the exact same time. Any developer can compile their C, C++, or Rust code into a `.so` file (for example, `libssl.so` for encryption or `libpython.so` for Python).
Because glibc is designed to be shared by almost every program on your computer, it is compiled into .so files.
The distro dependent system's library directories such as `/lib/x86_64-linux-gnu/` contains glibc living on the hard drive as `.so` files e.g., `libc.so.6` (alongside related files like `libm.so.6` for math and `libpthread.so.0` for multithreading).

### Kernel & System Calls
The Kernel itself does not use system calls to process system calls requests. Instead it uses directly the internal C functions e.g. `kmalloc()`, `vfs_read()`, etc. 
________________________________________
## Inter-Process Communication
Inter-process Communication (IPC) is the general concept of processes needing to talk to each other. Communication can be either local where a client process on a machine needs to talk to a server process on the same *local machine* and remote IPC where a client process needs to talk to a server process on a *remote machine*. The latter use case, unsurprisingly, interacts with the next subsystem discussed later: Network Management. 
 
Linux has a complex but very efficient IPC stack. The local and remote part will diverge only when a networking stack like TCP/IP is required. Both start with a system call to initiate some for of IPC.

### General Principles of IPC
The concept of IPC is easier to follow using an example: 
- Local service: command `docker ps` (talks to local `dockerd` daemon via `/var/run/docker.sock`)
- Remote service: commdand `curl http://example.com` (talks to remote web server `httpd` over TCP/IP)
 
1. Socket Creation 
A Linux socket is a software endpoint for bidirectional communication between processes, running either on the same machine or across a network. Following the Unix philosophy that "everything is a file (descriptor)", Linux exposes sockets to programs as file descriptors. A socket behaves like a pseudo-file or two-way pipe, allowing programs to send and receive data using standard system calls like `read()` and `write()`. Depending on whether a local or remote process needs to be talked to, different sockets are created. 
- Local: call `socket(AF_UNIX, SOCK_STREAM, 0)` which returns a file descriptor fd 3 
- Remote: call `socket(AF_INET, SOCK_STREAM, 0)` which returns a file descriptor fd 3 
Both processes are the same here, except the socket type: `AF_UNIX` vs `AF_INET`. 
 
2. Connection Setup 
The Kernel uses a `connect()` system call to connect to the file descriptor provided for the socket created earlier. 
- Local: `connect(fd, "/var/run/docker.sock")`
- Remote: `connect(fd, "93.184.216.34:80")`. This is where the Kernel hands off to the TCP/IP stack and builds a TCP SYN packet. The Kernel will also run IP routing and send a request out to the NIC to perform a handshake.
  
3. Sending Request 
The Kernel uses a `write()` system call.
- Local: `write(fd, "GET /containers/json ...")`. An `sk_buff` structure is allocated at this point. We enter the generic VFS and generic socket layer. 
- Remote: `write(fd, "GET /HTTP1.1 ...")`. An `sk_buff` structure is allocated at this point, and this structure has headroom for more data (used in the next step). Similarly, we enter the generic VFS and generic socket layer. 
  
4. Kernel Handoff 
At this points paths of local and remote split in different system calls: 
- Local: dispatch to `unix_stream_sendmsg()` and data is copied from user memory into a Kernel socket buffer (`sk_buff`) and placed onto the docker receive queue.
- Remote: dispatches to `tcp_sendmsg()` and handoff to Kernel Network Stack (see also the next section): TCP segments the data, adds ports/sequence numbers -> IP adds source/dest IPs & checks routing -> Netfilter/firewall inspects -> NIC driver puts frames on the wire. During all these steps, the sk_buffer gets updated each time adding data, hence the extra headroom allocated in the previous step. 
Clearly here the local/remote paths diverge fundamentally, as would be expected. 
  
5. Server Processing 
The server receives the request and most service it.
- Local: Kernel wakes up `dockerd` and `dockerd` reads the `sk_buff`, lists running containers, and calls `write()` on its own socket `fd`.
- Remote: Remote server receives frames via its NIC, passes them up its own TCP/IP stack to Nginx/Apache, processes the HTTP request, and writes the HTTP response back into its socket. 
 
6. Returning Answer
- Local: `dockerd`'s `write()` places the JSON response directly into the docker CLI's receive queue in Kernel memory.
- Remote: Remote server's NIC sends packets across the internet -> local NIC triggers a hardware interrupt -> packets travel up through NIC driver -> IP -> TCP (validating checksums & sending ACK) -> placed into curl's socket receive queue.
  
7. Receiving Result
Both the local and remote use the same system call to read the content that was returned.
- Local: Reads the JSON list of running containers from the Kernel buffer with `read(fd, buffer, size)`.
- Remote: Waits for incoming TCP packets, strips headers, and reads the HTML payload using the same command as for the local version: `read(fd, buffer, size)`.
    
8. Close
Both file descriptors now can be closed, using the same function: 
- Local: `close(fd)`
- Remote: `close(fd)`. This command will also send a TCP FIN packet to tear down the remote connection.
 
### Redirection
The above IPC concepts have an interesting added advantage. Processes do not really need to 'know' what they are communicating with, they simply read and write from a file descriptor. As such, it is possible to use the concept of *Redirection*, which is fundamental to UNIX and thus Linux. 
  
Remember, a command is automatically created with 3 standard file descriptors: `fd` 0 to `stdin` (keyboard) `fd` 1 to `stdout` (screen) and `fd` 2 to `stderr` (also the screen). Each `fd` is itself pointing to a file in `/dev`, but these files are physical devices (keyboard and screen). A character written to the `stdout` file in `/dev` just shows in your window! 
   
Redirection is the ability to do redirect the data in and out of those file descriptors to *other files* or to other *processes* or *commands*:
- Redirect command output from `stdout` and/or `stderr` to a file (overwriting or appending what was in that file, depending on how the rediction is instructed)
- Redirect content of a file as input to a command instead of `stdin` i.e., instead of typing on a keyboard.
- Redirect output (`stdout`) of one command into the input (`stdin`) of another command (this is commonly called to as "piping" because the "|" or pipe symbol is used for this.
________________________________________
## Network Management
Linux implements networking in the Kernel as a modular, layered subsystem that bridges user-space applications with physical or virtual network hardware. Most network protocols up to the transport layer run inside Kernel space, while user applications interact with the kernel network stack through sockets and system calls.
   
We saw in above section how local and remote requests are processed but did not detail how the Networking part operates for the remote use case. Below follow more details from the point that the Network Stack is entered in step 4.
  
1. Network Stack
Once data is pushed into the network stack each part of the protocol adds a layer of packaging:
- Transport Layer (TCP/UDP): Chops big files into bite-sized pieces and numbers them so they can be put back together in the right order.
- Network Layer (IP): Slaps the destination IP address onto the packet.
- Link Layer: Adds the MAC address for that destination IP address (found through ARP) for the next hop.
  
2. Netfilter
Before a packet is allowed to leave or enter, it passes through *Netfilter* which acts as a traffic cop:
- This is Linux's built-in security checkpoint and traffic router.
- System utilities like firewalls (`iptables` or `nftables`, see also under systemd-@@@) hook into Netfilter to inspect packets, block suspicious/exlcuded entries guys, or reroute traffic.
  
3. Device Drivers & NAPI
At the very bottom is the NIC driver —software that actually talks to the physical Ethernet port or Wi-Fi chip to send and receive data packets:
- Sending: The Kernel puts the finished `sk_buff` into a "ring buffer" (a circular waiting line) and tells the hardware card to shoot it out over the wire or airwaves.
- Receiving (NAPI): When thousands of packets flood in at once, constantly tapping the CPU on the shoulder ("Hey, new packet! Hey, new packet!") would freeze a computer. Linux uses a trick called NAPI (New API): after the first packet arrives, the kernel temporarily mutes the notifications and just scoops up incoming packets in big batches until the flood slows down.
________________________________________
## Security 
The Linux kernel implements security through a layered, defense-in-depth architecture. Rather than relying on a single feature, it acts as a strict gatekeeper between hardware and software by enforcing privilege boundaries, isolating processes, validating requests, and hardening its own memory.

### Hardware & Privilege Separation
- User Space vs Kernel Space: The Kernel splits system memory and CPU execution into two distinct zones using hardware privilege rings e.g., Ring 0 for the kernel and Ring 3 for applications on x86_64. Normal applications cannot directly touch hardware or kernel memory.
- System Call Mediation. Whenever an application asks anything to the Kernel via a system the Kernel pauses the application, checks its permissions, and executes the request only if authorized.

### Access Control & Permissions
- Discretionary Access Control (DAC). Every process carries a security identity defined by UID and GID. When a process requests a resource, the kernel checks traditional file ownership and read/write/execute permission bits.
- Capabilities. Instead of treating root user as an all-or-nothing superuser, the kernel splits root privileges into distinct units called capabilities (such as `CAP_NET_RAW` for raw sockets or `CAP_SYS_TIME` for changing the system clock). A process can be granted only the exact capability it needs.
- Linux Security Modules (LSM). The LSM framework places security hooks inside the Kernel's critical paths, allowing pluggable Mandatory Access Control (MAC) systems—such as SELinux, AppArmor, or Landlock—to enforce strict, policy-driven rules that can restrict even the root user.

### Process Isolation & Sandboxing
- Virtual Memory Isolation. Using the CPU's Memory Management Unit (MMU), the kernel gives every process its own isolated virtual address space, preventing one program from reading or overwriting another's memory.
- Namespaces and Cgroups. Namespaces isolate what a process can see (such as process trees, network interfaces, or mount points), while Control Groups (cgroups) limit which resources a process can use (CPU, RAM, disk I/O). Together, these form the foundation of Linux containers.
- Seccomp (Secure Computing Mode). Seccomp allows a process to drop access to unnecessary system calls using Berkeley Packet Filter (BPF) rules, drastically shrinking the attack surface if the application is compromised. 
 
### Kernel Self-Protection & Hardening
To protect against bugs in the kernel itself, the Kernel Self-Protection Project builds exploit mitigations directly into the codebase:
- Memory & Control-Flow Defenses. Features like Kernel Address Space Layout Randomization (KASLR) randomize where kernel code sits in memory, while Control Flow Integrity (CFI) ensures execution paths cannot be hijacked. Hardware-backed protections like SMEP/SMAP prevent the kernel from accidentally executing or accessing user-space memory.
- Module Signing & Kernel Lockdown. The kernel can enforce cryptographic signature verification on loadable kernel modules (`CONFIG_MODULE_SIG_FORCE`) so malicious rootkits cannot be loaded. The Lockdown LSM goes further by preventing even root users from modifying running kernel memory.
- Memory-Safe Code (Rust). Modern Linux kernels support writing new drivers and subsystems in Rust alongside C to eliminate entire classes of memory-safety bugs (like buffer overflows and use-after-free errors) at compile time.
 
### Auditing & Observability
- Linux Audit & eBPF. The kernel includes an audit subsystem that logs security-relevant events (like file access or syscall failures) to user space. Modern systems also use eBPF (Extended Berkeley Packet Filter) and KRSI (Kernel Runtime Security Instrumentation) to monitor and block suspicious kernel behavior in real time without modifying kernel source code. 
  
### User Authentication 
User Authentication is performed in user space and establishes who is who. Although it is not part of the Kernel, the result of it is used within the Kernel and its mechanics are thus important. The user running a command combined with File Permissions estbalish the basic Linux layer of security in userland enforced by the Kernel. 
  
Users and groups have an id (nr 0 - 100 000) with root = 0. The id is linked to a name like sandman etc. There are two types of ids: real and effective. In general the real id (RUID, RGID) are enough to execute commands. But some programs like passwd, sudo have a setuid i.e., they allow the program to be run as root, even if a regular user does not have root privilege. When running such command, the Id used is the one of the owner of the file i.e., the effective EUID is the owner of the file, not the user running the command! 
  
The simplicity of this structure means also this: root = god of the machine i.e., can do anything, including completely destroying a working machine (unless explicitly restricted)! 
   
User authentication in Linux works through a modular, layered architecture that decouples login applications (SSH, GUI login managers, or the `passwd` command) from the actual authentication logic. The entire process relies on three primary components: identity files, the Name Service Switch (NSS), and Pluggable Authentication Modules (PAM).
  
Core Infrastructure  
- Login apps: `ssh`, `login`, etc.
- NSS: resolves identity text strings into numbers i.e., does username exist and what is its UID (User ID)
- Configuration: `/etc/nsswitch.conf` -> this refers amongst others to local files
- PAM: handles actual validation of credentials i.e., did the username provide the right credentials to prove its identity. 
 
Local Authentication Storage Files  
- `/etc/passwd`: globally readable file with username, UID, GID, home dir, shell
- `/etc/shadow`: a setuid file, holds cryptographic hashed user passwords
- `/etc/group`: globally readable file with group names, GID and usernames belonging to each GID.
  
Login Sequence  
For example when doing `ssh user@machine` (in User Space), see also *SSH* below.
- Identity Resolution: `ssh` asks NSS to find username. NSS looks up name in `/etc/passwd` to extract corresponding UID.
- Account Validation: PAM verifies state of the user (user is expired, disabled, or locked out due to previous failed attempts (`pam_faillock.so`).
- Credential Verification: PAM (`pam_unix.so`) prompts user for password. It hashes the input and compares it against the secure hash in `/etc/shadow`, see Appendix for details on Hashing.
- Session Initialisation: Once validated, PAM establishes a login context, sets environment variables, applies file permissions via `umask`, and mounts the user's home directory.
- Shell Handoff: The login process drops its root privileges, switches to the target user's UID, and spawns their preferred shell, granting terminal access.
________________________________________
## System Clock
The Linux kernel initializes, tracks, and maintains the software system clock using hardware timers and interrupts, exposing clock timelines, timers, and process CPU accounting to user programs. The system clock is not actually a subsystem in Linux, it is spread over several Kernel components. 
  
### Core Timekeeping Duties
The Kernel manages the System clock as follows:
- Boot Initialization: the Kernel reads battery-backed Real-Time Clock (RTC) / hardware clock at startup to set the initial software clock, typically measured as elapsed time since the Unix epoch (January 1, 1970, 00:00:00 UTC).
- Clock Sources & Timelines: Converts raw hardware counter ticks into time using scale factors and shifts, tracking multiple POSIX clock timelines (such as `CLOCK_REALTIME` for wall-clock time, `CLOCK_MONOTONIC` for elapsed time since boot without jumps, and `CLOCK_BOOTTIME` including suspend time).
- Clock Events & Timers: Uses clock event devices and timer interrupts to drive tick accounting, high-resolution timers (`hrtimer`), sleep/timeout syscalls, and kernel/user delays.
- Drift & Synchronization Adjustments: Supports fine-grained frequency and offset adjustments made by synchronization daemons (like NTP) so the clock can speed up or slow down smoothly without abrupt jumps.
- Process & System Accounting: Tracks CPU time spent in user space versus kernel space per process/thread and provides timestamps for scheduling and file/inode operations.
 
### User Space
Not everything is handled by the Kernel. Some time aspects are left to user space:
- Time Zones & Formatting: Converting UTC timestamps into local time zones, daylight saving rules, and human-readable date/time strings is primarily handled by C libraries (`glibc`), timezone data (`tzdata`), and user-space tools (`date`, `timedatectl`) rather than inside the Kernel.
- Sync Daemons & RTC Policies: Running NTP/PTP clients and deciding when or how to write system time back to the RTC is largely managed by user space services and configuration (such as `/etc/adjtime` or `systemd`), though certain kernel options can periodically sync RTC when enabled

<div style="break-after: page;"></div>

*********************************************
# STARTUP & SHUTDOWN
The above assumed a running Linux box, but obviously, a Linux Kernel has to start and it can be shut down through two cycles:

- [Startup Cycle](#startup-cycle)
- [Shutdown Cycle](#shutdown-cycle)
________________________________________
## Startup Cycle
The startup of a machine up to the point the user is able to login goes through distinct phases called the Boot Process. Below follow the essential components and steps involved in starting a Linux machine. 
 
1. BIOS/UEFI 
Firmware is the built-in, low-level software programmed directly into a hardware device's memory. It provides fundamental instructions that allow hardware to start up, communicate with other components, and interact with higher-level software like an OS. In the case of computers it is referred to as BIOS (old) or UEFI (modern). 
- Power-On Self Test (POST): firmware checks integrity of core hardware components: RAM, keyboards, and disks. 
- Device Detection: It identifies the bootable device e.g., hard drive, USB based on the configured boot order. The bootable device is later mounted as `/boot`.

2. Bootloader 
Once a bootable device is found, firmware passes control to the bootloader. Modern Linux uses GRUB 2 (Grand Unified Bootloader). 
- Boot Menu: GRUB displays a menu allowing you to choose which kernel or operating system to boot.
- Loading phase: It loads both the compressed Linux Kernel image and a temporary root filesystem (`initramfs`) into the computer's RAM.
 
3. Kernel Initialisation 
Once GRUB loads the Kernel, the Kernel takes charge of your hardware. 
- Decompression: kernel decompresses itself directly into memory.
- Hardware Detection: detects and initializes system hardware, loading essential device drivers (for which it needs the next phase).
 
4. Initrmfs (Initial RAM Filesystem)
Before the Kernel can access the main hard drive, it needs specialized drivers like NVMe or SCSI. 
- Kernel mounts `initrmfs` in memory to act as a stepping stone.
- Kernel loads required hardware drivers, finds the actual persistent root filesystem, and prepares to transition to this final filesytem.
 
5. `systemd` 
Once the real and final root filesystem is mounted, the kernel unloads `initramfs` and initiates the very first user-space program. On modern Linux distributions, this is `systemd`.
- PID 1: `systemd` is assigned PID 1 and acts as parent of all other processes.
- Dependency Management: `systemd` reads configuration files called unit files and begins starting all background services in parallel e.g., networking, audio, cron jobs.
 
6. User 
`systemd` then launches a Display Manager (like GDM of GNOME or LightDM) for a graphical interface or a getty process for a text-based terminal. The system displays a login prompt, allowing to access the desktop or shell. 
________________________________________
## Shutdown Cycle
The Linux shutdown process ensures data integrity by safely stopping applications, flushing cached memory to disk, and gracefully unmounting filesystems before powering off. It runs through 5 core phases: 
 
1. Command initialization 
When you run a command like `sudo shutdown now` or `sudo systemctl poweroff`, the init system (usually `systemd`) takes control and blocks any further user logins by creating a `/run/nologin` file. 
 
2. Process Termination (Killing Services) 
- `SIGTERM`: init system sends a termination signal (`SIGTERM`) to all running processes and services. This gives them time to save their states, close files properly, and exit gracefully.
- `SIGKILL`: A timer (usually 90 seconds) begins. If any straggler processes refuse to close, init forcefully kills them using `SIGKILL`.
 
3. Filesystem and Disk Cleanup 
- Syncing Disks: The `sync` command is called to flush all filesystem buffers and cached data out to physical disks. 
- Unmounting: The system unmounts all active disk partitions one by one. Finally, the root filesystem is remounted as "read-only" to ensure no more data can be written. 
 
4. Kernel Shutdown 
The kernel takes over to wrap up operations: 
- It disables device drivers, interrupts, and any user-mode helpers.
- Unnecessary CPUs are stopped in multi-core systems, and control is migrated to a single primary CPU.
 
5. Hardware Power-Off 
Once all software and kernel structures are cleanly stopped, the init system signals the hardware to power down. The machine either turns off completely, reboots (if you used `-r`), or halts without cutting power (if you used `-H`). 

<div style="break-after: page;"></div>

*********************************************
# INIT SYSTEM
The init system is the very first user-space process (PID 1) started by the Kernel, responsible for bootstrapping the rest of the user environment and managing services. The following sections are discussed:

- [Init History](#init-history)
- [systemd](#systemd)
- [systemd-journald](#systemd-journald)
- [systemd-udevd](#systemd-udevd)
- [systemd-tmpfiles](#systemd-tmpfiles)
- [systemd-networkd](#systemd-networkd)
- [systemd-resolved](#systemd-resolved)
- [systemd-timesyncd](#systemd-timesyncd)
- [nftables](#nftables)
- [sshd](#sshd)
- [systemd-logind](#systemd-logind)
- [dbus-daemon (or dbus-broker)](#dbus-daemon-or-dbus-broker)
- [timers](#timers)
________________________________________
## Init History
There are two main families of Init Systems: "systemd" and the now legacy "init". In 2010 a blogpost by Lennart Poettering proposed a new method of starting user space in the now famous note "Rethinking PID 1" which is still online: <https://0pointer.de/blog/projects/systemd.html>.That note is worth a read. The proposed implementation through `systemd` started what was referred to as the "init wars" which around 2015 settled with `systemd` being the winner, even if other init systems still exist. In addition, critics still point out that systemd's monolithic scope violates the Unix philosophy ("do one thing and do it well") and creates tight coupling for desktop environments like GNOME. Meanwhile, supporters note that unified service management, cgroups, and declarative unit files solved real reliability and scaling headaches. For the average user or sysadmin `systemd` is now considered the standard and major Linux distros use it: Ubuntu, Debian, Fedora, RHEL, Arch and OpenSUSE. Consequently, this note only discusses systemd. 
________________________________________
## systemd
Unlike the older init system that ran startup scripts one after another, `systemd` uses *units* and *dependency* graphs to start services in parallel, making boot times significantly faster.

### Units
Everything `systemd` manages is configured as a *unit file* (typically stored in `/usr/lib/systemd/system/` or `/etc/systemd/system/`). The type of unit is indicated by the extension of the file. Common types of units (and thus file extensions) include:
- `.service`: Background daemons (e.g., web servers, SSH).
- `.socket`: Network or inter-process communication (IPC) sockets.
- `.mount`: Filesystem mount points, often generated from `/etc/fstab`.
- `.target`: Groups of units used to synchronize startup states (replacing traditional "runlevels," such as multi-user.target or graphical.target).
- `.timer`: schedules tasks to run at specific times or intervals, a modern replacement of `cron`.
- `.path`: watches specific files or directories for changes and triggers a service when an event occurs. 
- `. slice` and `.scope`: uses cgroups to organise processes and enforce CPU, RAM and I/O limits. 
  
A Unit file's content is similar to an INI file on Windows with three main sections: 
  
```
[Unit]
Description=My custom app
After=network.target
# Comments are possible but only through # or ; at the start of line

[Service]
Type=simple
Execstart=/usr/local/bin/myapp
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
  
### Parallelization & Socket Activation
`systemd` resolves dependencies between units to launch as many services simultaneously as possible. Through socket activation, `systemd` creates listening sockets upfront and buffers incoming traffic through those sockets, only launching the actual service daemon when a connection arrives.

### Control Groups (cgroups)
Every service is placed inside a dedicated Linux Kernel `cgroup`. This allows `systemd` to accurately track all child processes spawned by a service, apply resource limits (CPU, memory), and cleanly terminate an entire service tree without leaving orphan processes behind.

A list of `systemd` started processes a.k.a. daemons follow in the next sections.
________________________________________
## systemd-journald
Logging in Linux functions as a standardized infrastructure that automatically captures, filters, and stores data about system events, kernel behavior, and application activity. Modern Linux distributions can use a dual architecture consisting of `systemd-journald` for centralized binary capturing and a traditional syslog service like `rsyslogd` to generate human-readable text logs. Here the former is discussed.

### The Core Architecture (How Logs Move)
When an event occurs in Linux, it follows a specific pathway depending on its source:
- Kernel Space: The Kernel outputs low-level hardware and driver messages directly to an isolated memory area called the kernel ring buffer.
- User Space: System services, daemons, and user applications use standard standard library functions (syslog) to broadcast messages.
- Collection Point (`systemd-journald`): On modern systems, a background manager called `journald` intercepts almost all messages—from the kernel ring buffer, system services (`stdout`/`stderr`), and the audit framework—and records them rapidly into a structured, indexed binary format.
-  Forwarding Point (`rsyslog`): to maintain backward compatibility, `journald` can pass these events to traditional daemons like `rsyslogd` which processes them according to strict filter rules and writes them into plain-text files located in the storage directory.

### Standard Storage Directory
Traditional text-based logs reside permanently in the `/var/log` directory. The specific file depends on the distro. For the Debian family:
- Global System (`syslog`): general activity, system services, non-fatal errors 
- Authentication (`auth.log`): logins, failed password attempts, sudo usage 
- Kernel (`kern.log`): low-level hardware, memory allocation, drive events
- Scheduled tasks (`syslog`): execution timestamps and error for cron jobs

### Log Classification: Facilities and Priorities
To prevent log files from turning into unreadable chaos, Linux categorizes every log entry using a *Facility* (source type) and a *Priority* (severity level). 
 
Facilities (Who sent it) 
- `kern`: The kernel
- `auth` / `authpriv`: Security and authorization events
- `cron`: Scheduled clock daemons
- `daemon`: Background system services without dedicated facilities
- `user`: Generic user-level processes
 
Priorities (How severe is it) 
Linux utilizes the standard 8-tier severity hierarchy:
- Emergency (0): System is entirely unusable.
- Alert (1): Immediate correction is required e.g., corrupted database.
- Critical (2): Hard hardware or software failures.
- Error (3): Non-fatal error conditions (something failed but the system runs).
- Warning (4): Potential problems that require monitoring.
- Notice (5): Normal but significant system conditions.
- Informational (6): Standard operational notifications e.g., service started.
- Debug (7): Comprehensive diagnostics used by developers
________________________________________
## systemd-udevd
This systemd service listens for hardware events from the kernel and dynamically creates device nodes e.g., network interfaces like `eth0` or `wlan0` in the dedicated device directory `/dev`.
________________________________________
## systemd-tmpfiles
Creates, cleans, and manages temporary files and volatile directories (`/tmp`, `/run`, `/dev/shm`). The filesystem used on such temporary files can then be created as `tmpfs`. 
________________________________________
## systemd-networkd 
The `systemd-networkd` is common on servers/containers. On desktops and laptops it is more likely to find its equivalent: `NetworkManager`. It configures IP addresses, routes, and DHCP leases.
________________________________________
## systemd-resolved
Sometimes also called dnsmasq: Handles local DNS caching and name resolution.
________________________________________
## systemd-timesyncd
Sometimes called chronyd connects to NTP servers over the network to synchronize the system clock.
________________________________________
## nftables
There are different implementations of a firewall on Linux: nftables, iptables, or firewalld.
The implementation discussed here is the modes modern one: nftables. The word nftables refers to a framework. The  associated commmand is `nft`. Unlike traditional `systemd` services, nftables does not have a persistent daemon. Instead, `systemd` acts as a oneshot loader at boot time using: `nft -f /etc/nftables.conf`. Once the rules are loaded, `nft` exits and `systemd` marks the service as active because the Kernel's `netfilter`  deals with it now.No te that the command `ufw` (Uncomplicated Firewall a.k.a. UFW) is a user-space frontend into nftables although it does that into iptables which then gets translated into nftables configurations. 
________________________________________
## sshd
The `sshd` daemon is the openSSH implementation of SSH or *Secure Shell*. It is an essential service to run on any Linux based server: it is often the only way for an administrator to get into a remote server in a Date Centre! 
SSH creates a secure network channel by establishing a TCP connection, validating server's identity, negotiating cryptographic algorithms, and generating an ephemeral shared key (which is never shared over the communication channel). This combination secures the entire session against eavesdropping and tampering through a 3-step process from the moment a user tries to connect to user's path on a server using: `ssh user@server` (the command itself as well as the different configuration file aspects are dicussed in *Linux Admin*.

1. Handshake and Algorithm Negotiation
- TCP Connection: Client initiates connection to server's SSH port (typically port 22).
- Version Exchange: both systems exchange SSH protocol versions to ensure compatibility.
- Algorithm Negotiation: client and server compare capabilities to agree on encryption, hashing (for data integrity), and key exchange algorithms to be used.

2. Key Exchange (Perfect Forward Secrecy)
- To avoid sending actual encryption key across the network, both computers use a mathematical method (Diffie-Hellman or Elliptic Curve Diffie-Hellman algorithm).
- Both sides generate temporary "ephemeral" key pairs and exchange their public parts.
- Independently, client and server use these values to calculate the exact same shared session key (for symmetrical encryption). Because this key is temporary and never sent over the wire, past communications remain secure even if a future session key is compromised.

3. Server Authentication and Data Encryption
- Host Key Verification: to prevent "man-in-the-middle" attacks, client verifies server's identity using a host key (in OpenSSH checked against the local `known_hosts` file and if the host key is not there it will ask to add it -and warn of a possible man-in-the-middle attack).
- User Authentication: once secure, an encrypted channel is confirmed, server verifies user's identity—usually by checking a password or, more securely, by challenging the user to prove they possess an SSH private key that matches a public key on the server (see below).
- Data Transmission: After user is authenticated, secure channel is fully operational. All data (keystrokes, terminal commands, file transfers) is locked behind symmetric encryption (like AES) using the shared session key, making it unreadable to anyone intercepting the traffic.

NB: it is possible to authenticate *without* priv/pub keys. In this case, the authentication is done via password of the connecting user known on the server. Alternative methods are possible, but this is the default.
   
NB: on a very first connection a man in the middle attack is thus theoretically possible because the server's public host key has not been added to the client's `known_hosts` file. On subsequent connections the `known_hosts` make the connection far more reliable!
  
### SSH Keys
An SSH key pair consists of a *public key* and a *private key* used together to securely authenticate your identity to a remote server without using a password. This system relies on asymmetric cryptography, meaning data encrypted with one key can only be decrypted by the other. Specifically, anyone can encrypt data using the public key, but only the holder of the private key can decrypt data. In the case of step 3 above, the process is as follows:
- Client sends request to connect to server
- Server checks a local `authorized_keys` file for existence of public key for the connecting user. If it finds one it encrypts a random message (challenge) with that public key.
- Client decrypts the challenge with its private key and sends proof of the challenge back to the server as a hash
- Server verifies the hash against its challenge and grants access if the same.
  
The private key is made 'secure' in two ways:
- It is stored on a client which itself is deemed well protected (physical access, hardware authentication, login authentication).
- The private key can additionally be protected with a password which needs to be typed each time the key is used.

### SSH Cryptographic Methods 
There are various cryptographic methods possible. 
- ed25519
- ecdsa
- RSA

Type ed25519 is currently deemed best (secure, short keys).
________________________________________
## systemd-logind
The daemon `systemd-logind` manages user logins, sessions and seats. It operates alongside `pam-systemd` and D_Bus. It manages runtime directors (`/run/user/UID`) and cleans it up after the user session ends. It also manages what happens during specific system events (sleep, close lid, ...) based on details maintained in `logind-conf`.

________________________________________
## dbus-daemon (or dbus-broker)
Provides an IPC message bus so system daemons (like NetworkManager and logind) can communicate with one another.
________________________________________
## timers
Systemd timers schedule recurring background maintenance tasks. The systemd timer is run directly by systemd itself using the `.timer` unit files so there is no daemon associated to it. 

<div style="break-after: page;"></div>

*********************************************
# SHELL & CLI
Historically, on Unix machines the main method of interacton with the system was using a Command Line Interface (CLI) though a TTY. The Command Line interface was offered to the user through a so called shell. This section discusses these topics, with a strong focus on `bash`, the bourne again shell. 

It has the following sections:
- [TTY](#tty)
- [POSIX](#posix)
- [Shells](#shells)
- [Bash](#bash)
________________________________________
## TTY
In the past the "Teletype writer" or TTY was electromechanical hardware used to interact with a UNIX Kernel. In the 1960s and 1970s, computers such as mainframes and early PDP-11 systems often lacked built-in monitors or video cards. Users interacted with them through physical teletypes—keyboard-and-printer devices (and later CRT "dumb terminals") wired over serial lines or telephone connections. Because such teletypes printed character-by-character and moved paper line-by-line, Unix built its terminal handling around line-buffered text I/O, control characters, and line limits—a legacy that still shapes Unix tools and shells today. Early Unix represented hardware terminals as device files (such as `/dev/tty` or serial ports), establishing a standard way for programs to read input, echo characters, and send output. 
  
In modern Linux, the TTY subsystem acts as a central *abstraction* for character-oriented terminal I/O, handling line editing, echoing, and job-control signals (like Ctrl+C and Ctrl+Z) across real and virtual endpoints. 
Linux uses virtual consoles (`/dev/tty1`, `/dev/tty2`, ...) providing *text-mode virtual terminals* drawn by the Kernel/framebuffer rather than physical hardware. Users typically switch between them using Ctrl + Alt + F1 through F6 (or F7 depending on the distribution and display server). 
In addition, Linux enables "Pseudo-terminals" (`/dev/pts/0` etc.) which are GUI terminal emulators, SSH sessions, multiplexers (tmux, screen) and containers use pseudo-terminals (PTYs)—paired master/slave virtual devices—so shells and terminal apps behave as if attached to a real terminal.
cc
In practice, this means that when talking of a terminal or TTY it is effectively a software environment or graphical window that handles text input and output, acting as a bridge between the user and the system. The TTY (Teletypewriter) nomenclature refers to the underlying kernel-level device driver or session file that facilitates this data transport, manages keyboard input signals, and buffers characters. The structure on say a GNOME enabeld Ubuntu kit is then as follows:
- Terminal Emulator: e.g., the `Terminal` app in GNOME, draws the window and captures keystrokes. It 'emulates' the old physical devices.
- Kernel subsystem: PTTY (Pseudo TTY), formats text, handles shortcuts. It is the link between the Terminal Emulator and the shell (`/dev/pts/0`, `/dev/pts/1`, etc)
- Shell: shell called when starting up the TTY or Pseudo TTY interprets all commands (see next section).
 
When launching a Terminal software for say GNOME two processes are thus launched:
1. gnome-terminal-server
2. bash
  
As mentioned there are also Virtual Consoles (Ctrl+Alt+F3 to enter into one and Ctrl+Alt+F2 to exit). This drops into console mode (full screen, no more GNOME). These consoles are attached to `/dev/tty1` - `/dev/tty6`.
  
More on the pseudo TTY 
The device file `/dev/pts/0` represents a Pseudo TTY. It is the slave end of a pseudo-terminal (PTY)—a virtual character device managed by the Linux kernel that acts as a communication bridge between a terminal program and your shell. A PTY consists of two connected ends:
1. The PTY Master (`/dev/ptmx`)
    - Held open by the terminal emulator (or sshd daemon if connected via SSH).
	- Handles the visual window, fonts, and raw keystrokes on the outside.
2. The PTY Slave (`/dev/pts/0`)
	- Held open by the shell e.g., `bash` and any commands run inside it.
	- Behaves just like an old-school hardware terminal, tricking command-line programs into thinking they are talking to a real physical screen and keyboard.
  
The Data Flow
When a command like `ls` is typed in a `bash` shell sessions, data flows through the kernel between these two ends:
1. Press keys in `terminal` window.
2. The terminal emulator writes those raw characters to PTY master.
3. The kernel passes them through a line discipline layer (which handles things like Ctrl+C interrupts, backspace editing, and echoing characters back so you can see what you typed).
4. The `bash` process reads the processed input from `/dev/pts/0` (via file descriptor 0).
5. `bash` writes command output back to `/dev/pts/0` (via file descriptors 1 and 2), which the kernel delivers to the PTY master to be drawn on your screen.
  
Why it is numbered 0? 
`/dev/pts` stands for pseudo-terminal slave (mounted via the devpts virtual filesystem). The number 0 is simply an index assigned dynamically by the kernel. If you open a second terminal tab or window, the kernel will create `/dev/pts/1` for that new session.
________________________________________
## POSIX
POSIX (Portable Operating System Interface) is a family of standards created by the IEEE to ensure software and scripts written for one Unix-like operating system can run on others without needing to be rewritten. This became relevant because during the 1970s and 1980s, competing versions of Unix introduced proprietary features, flags, and system calls. A script or program written for one vendor's Unix machine would frequently break on another. Published in 1988, POSIX established a common "rulebook" of interfaces so developers could write code once and compile or run it across compliant systems.
POSIX defines how software interacts with the operating system across several core layers:
- System Calls (C APIs). Standardizes low-level programming functions for file operations (open, read, write), process creation (fork, exec), networking (socket), memory management (mmap), and multi-threading (Pthreads).
- File Systems & I/O. Enforces the "everything is a file" model, standard file permissions (read, write, execute for owner, group, others), / path separators, and the three standard data streams: stdin (0), stdout (1), and stderr (2).
- Command-Line Utilities. Defines the required names, flags, and behaviors of core terminal tools like ls, grep, cat, chmod, and awk.
- Shell & Scripting. Sets baseline syntax for command shells (sh), environment variables (PATH, HOME), pipes (|), redirection (>), and program exit codes.
- Regular Expressions. Establishes standard pattern-matching syntax through Basic Regular Expressions (BRE) and Extended Regular Expressions (ERE), see Appendix for more on this.
________________________________________
## Shells
A shell is a command-line interpreter program that acts as the bridge between the user and the Kernel. It takes text commands, translates them into instructions the Kernel can execute, and displays the output back to the user. Whereas the TTY is really only the tool enabling typing text and receiving text, the shell makes that ability truly useful. 

There are various types of shells each with their advantages. The one discused in this document is `bash`, the Bourne-Again SHell. It is an improved version of the original Bourne Shell or `sh`.

Each User is setup with a default shell as per the file `/etc/passwd`.
________________________________________
## Bash
`bash` is incredibly rich packed in less then ~2.0 MB footprint. The main function of `bash` is to expand commands to create larger expressions. Not only can the shell interpret (expanded) commands, it is also a programming language, mosten often used in system maintenance. 
  
The manual page of `bash` that comes with any standard Linux distribution is detailed, but also difficult to read due to its generic character. Another source of documentation, still quite the same is <https://www.gnu.org/software/bash/manual/bash.html>. Below wording is partially from that document, features that are not often used have been omitted.
  
### Definitions
Worth mentioning are `metacharacters` (separates words and is one of `space`, `tab`, `newline`, `|`, `&`, `;`, `(`, `)`, `<`, or `>`), `words` (sequence of characters treated as a unit), `operators` which are either `control operators` (`newline`, `(`, `)`, `||`, `&&`, `&`, `;`, `;;`, `;&`, `;;&`, `|` or `|&`) or `redirection operators` (explained further below).
  
### Syntax
In order, `bash` does the following:
1. Read input from:
    - File (see Shell Scripts), 
    - String supplied as an argument to the -c invocation option 
    - Terminal
2. Break input into words and operators, ignoring comments (see Comments), obeying quoting rules (see Quoting). The resulting tokens are separated by metacharacters. This step also performs alias expansion (see Aliases).
3. Parse tokens into simple and compound commands (see Shell Commands).
4. Perform shell expansions (see Shell Expansions), breaking the expanded tokens into lists of filenames (see Filename Expansion) and commands and arguments.
5. Perform redirections (see Redirections) and removes the redirection operators and their operands from the argument list.
6. Executes the command (see Executing Commands)
7. Optionally waits for the command to complete and collects its exit status (see Exit Status).
  
In the above, specific variables can determine how input or output is treated (see Environment Variables). Input often requires to find or match some expression e.g., find all words that contain "cop" which should match "cop", "copilot", "copper", etc. Such matching instructions are called regular expressions. They are embedded within in `bash` and its theory is dealt with in the Appendix.

@@@ Variable Expansion comes in where?
  
### Comments
Any line in a non-interative `bash` session starting with the character '#' is deemed a comment and ignored for processing. Unlike C-programming there is no notion of block quote characters: every line meant as a comment needs to be preceded with '#'.
  
### Quoting
Quoting is possibly the most often mis-understood and thus mis-used topic in `bash`. Quoting removes special meaning of characters. There are four quoting mechanisms used by `bash`:
- Escape character (`\`): preserve the literal meaning of the character that follows except newline `\n`.
- Single quote `'` and `'`, preserves the literal value of *each* character within the quotes. A single quote may not occur between single quotes, even when preceded by a backslash.
- Double quote `"` and `"`,  preserves the literal value of all characters within, except `$`, `'` (single quote), `\`, `$` and `` ` `` retain special meaning (see Shell Expansions). The backslash retains its special meaning only when followed by: `$`, `` ` ``, `"`, `\`, or `newline`. Within double quotes, backslashes that are followed by one of these characters are removed. Backslashes preceding characters without a special meaning are left unmodified. A double quote may be quoted within double quotes by preceding it with a backslash.
- ANSI-C quoting: a character sequence of the form $'`string`' with `string` being a special backslash escapted sequence. Mostly used for `\a` (alert bell),`\b` (backspace). Often used in combination with `echo` builtin (see Linux Admin for examples). 
- Locate-specific translation (refer to the above URL for details, it is not often used)

### Aliases
@@@

### Shell Commands
Shell commands are composed of simple commands combined through pipelines in which output of one command becomes the input of the next command, or combined through loop constructs. 
  
#### Reserved words 
There are words with special meaning to `bash`. Some of them are often used combined (indicated with a '+' in the followng list: `if` + `then` + `elif` + `else` + `fi`, `time`, `while` + `do` + `done`, `for` (also combined with `do` and `done`) + `in`, `until` (also combined with `do` and `done`),`case` + `esac`, `coproc`, `select`, `function` `{`, `}`, `[[`, `]]` and `!`.

Reserved words are used to begin and end compound commands (see below). Reserved words are not to be confused with builtin commands, see Builtin Commands.

#### Simple Commands  
A command is of the form:
```
command arguments
```
in which arguments can be options like '-a' (single character options) or '--help' (word options), arguments to the options and paths + filenames, see Positional Parameters.

#### Pipeline 
A pipeline is the basis of complex commands and looks like this (each block in '[' and ']' being optional):

```
[time [-p]] [!] command1 [| or |& command2 ] ...
```
in which:
- `time` : shell builtin command in to print stats on elapsed time for anything that follows. The format of it is determiened bythe `TIMEFORMAT` variable (see Environment Variables) 
- `-p` : formatting in POSIX format
- `|` : pipe only command1's `stdout` to command2 
- `|&` : pipe both `stdout` and `stderr` to command2 (shorthand for `2>&1`)
  
IMPORTANT: each commmand in a pipeline is executed in its own *subshell* acting as a separate process with their own PID and exit status. The exit status of the entire pipeline is the exit status of the last command in the pipeline.

#### List of Commands
A `list` is a sequence of one or more pipelines separated by one of the *control operators* `;`, `&`, `&&`, or `||`, and optionally terminated by one of `;`, `&`, or a `newline`. 
If a command is terminated by `&`, the shell executes the command asynchronously in a subshell. This is known as *executing the command in the background*. The shell does not wait for the command to finish, and the return status is 0 (true). When job control is not active (see Job Control), the standard input for asynchronous commands, in the absence of any explicit redirections, is redirected from `/dev/null`.
Commands separated by a `;` are executed sequentially; the shell waits for each command to terminate in turn. The return status is the exit status of the last command executed.
AND (`&&`) and OR  (`||`) lists are executed with left associativity (from left to right) .
An AND list has the form:
```
command1 && command2
```
command2 is executed if, and only if, command1 returns an exit status = 0 (success)

An OR list has the form:
```
command1 || command2
```
command2 is executed if, and only if, command1 returns an exit status != 0 (failure).

The return status of AND and OR lists is the exit status of the last command executed in the list. Note: `&&` and `||` have equal precedence, followed by `;` and `&`, which have equal precedence. See also Grouping Commands.

#### Compound Commands
Compound commands are shell programming constructs. Each construct begins with a reserved word or control operator and is terminated by a corresponding reserved word or operator. Any redirections (see Redirections) associated with a compound command apply to all commands within that compound command unless explicitly overridden.
In most cases a list of commands in a compound command’s description may be separated from the rest of the command by one or more newlines, and may be followed by a newline in place of a semicolon. Bash provides looping constructs, conditional commands, and mechanisms to group commands and execute them as a unit.

##### Looping Constructs
There are three looping constructs as follows (note that in below contructs `;` maybe replaced with a `newline`.
```
until test-commands; do consequent-commands; done

```
in which:
- test-commands: one or more constructs that have an exit status of zero (0) or not-zero (>0).
- consequent-commands: one or more pipelines to be done *until* test-command is `false`.
```
while test-commands; do consequent-commands; done

```
in which:
- test-commands: one or more constructs that have an exit status of zero (0) or not-zero (>0).
- consequent-commands: one or more pipelines to be done *while* test-command is `true`.
```
for name [  [in *words* ...]  ; ]  do commands; done

```
in which:
- words: expanded (see Shell Expansion) and then execute commands for each word in the resultant list. If in *words* is not present, for will execute commands for each positional parameter set in `"$@"`.
- commands: one or more pipelines to be done

There is a C-like alternative form of `for` loops:
```
for (( expr1 ; expr2 ; expr3 )) [;]  do commands; done
```
for arithmetic expansion.

In all three loop constructs the shell builtins `break` and `continue` can be used to control loop execution. 

##### Conditional Constructs
Conditional construcs execure only of a condition has been met (`true`). They are used extensively in shell scripts. The following constructs exist with the parts in [ and ] being optional:
```
if test-commands; then
  consequent-commands;
[elif more-test-commands; then
  more-consequents;]
[else alternate-commands;]
fi
```
in which:
- test-commands: one or more constructs that have an exit status of zero (0) or not-zero (>0).
- consequent-commands: one or more pipelines to be done if test-command is `true`.
- more-test-commands: same as test-commands
- consequent-commands: same as consequent commands, but for more-test-commands.
- alternate-commands: commands to be executed if none of the (more-)test-commands exit status is zero (0).

An alertnative of the `if` statements is to use the `case` construct:
```
case word in
    [ [(] pattern [| pattern]...) command-list ;;]...
esac
```
@@@

The `select` construct allows printing a selection menu to the user, the choices of which will be processed. 
```
select name [in words ...]; do commands; done
```
@@@
The arithmetic expression 
``` 
(( expression)) 
```
uses Shell Artithmetic to evaluate to true or not. 
@@@

The conditional expression:
``` 
[[ expression ]]
```
@@@

The expression itself can use the following operators:
- `==` : @@@
- `!=` : @@@
- `>` : @@@
- `<` : @@@
- `=~` : perform regular expression logic @@@
@@@
The expression may be combined with other expressions:
- ( expression ) : returns the value of expression
- ! expression : returns 0 if expression is not-zero
- expression1 && expression2 : logical AND, returns zero if both expressions are 0
- - expression1 || expression2 : logical OR, returns zero if either or both expressions are 0

##### Grouping Commands
There are two ways to treat lists (see List of Commands) such that they are deemed a single unit: 
- `( list )` : execute the list in a subshell. NB: variable assignment does not remain after completion of the subshell. The `space` around list is not required.
- `{ list; }` : execute the list in the current shell. NB: the `;` is required.  The `space` around list *is* also required (curly braces are reserved words).
The exit status of both constructs is the exit status of the list and redirections may be applied to the entire command list e.g., output of all commands in the list can be redirected to a single stream!

### Shell Functions
Shell functions allow grouping commands such that they can be used for later execution. Shell functions are executed in current shell context. They effectively serve as custom built commands. They are declared as follows:
``` 
fname() compound-command [redirections]
```
or
```
function fname [()] compound-command [redirections]
```
The compound-command an be any of the earlier mentioned Grouping Commands but *in practice* it is any `list` using curly brackets `{...}` which require `spaces` (or `newline`) before and after. The `list` itself must finish with `&`, `;` or `newline`. 

The arguments to a function become its positional parameters, see Positional Parameters.

### Shell Parameters
@@@

### Positional Parameters
@@@
### Special Parameters

### Shell Expansion
@@@

### File Expansion
@@@

### Redirecting
Refer here to the redirecting mentioned earlier in the Kernel Description under IPC.

### Executing Commands
@@@

### Exit Status
@@@

### Environment Variables
@@@

### Job Control


### Shell Scripts
@@@
### SHell Builtins
@@@
declare
declare -n
echo
exec
export
eval
readonly
return
set
trap
typeset
unset
@@@

<div style="break-after: page;"></div>


*********************************************
# SYSTEM UTILITIES
System utilities refers to the total of User space software (applications) used to maintain and investigate a (poorly) working Linux setup. It assumes the person using it has a basic understanding of the previous sections. Often these are also referred to as System Admin Utilities or Sysadmin Utils or Sysadmin Tools, but that is not entirely correct, as the Utils include basic commands as well. 
  
While there is no single universal standard, industry certifications (such as RHCSA, CompTIA Linux+, and LPIC) and sysadmin documentation generally organize Linux administration tools into ten core functional domains as follows:
- [System & Service Management](#system--service-management)
- [Process & Performance Monitoring](#process--performance-monitoring)
- [Storage, Disk & File System Management](#storage-disk--file-system-management)
- [File Operations & Text Processing](#file-operations--text-processing)
- [User, Group & Permission Management](#user-group--permission-management)
- [Package & Software Management](#package--software-management)
- [Networking & Connectivity](#networking--connectivity)
- [Security, Hardening & Auditing](#security-hardening--auditing)
- [Logging & Troubleshooting](#logging--troubleshooting)
- [Automation, Containers & Infrastructure as Code](#automation-containers--infrastructure-as-code)

The following sections provide only a high level overview of the type of functions that a sysadmin (and also basic users) have access to. Details including configuration and examples for each are provided in the accompagnying note [Linux Admin](./Linux-Admin.md).
________________________________________
## System & Service Management
These tools handle system initialization, background daemons, kernel parameters, and scheduled tasks.

### Init & Services
systemctl, service, init, sysctl.

### Scheduling
cron, crontab, at, systemd-timers.

### Boot & Kernel
grub2-mkconfig, lsmod, modprobe, uname, dmesg.

________________________________________
## Process & Performance Monitoring
Used to inspect running tasks, measure resource bottlenecks (CPU, memory, I/O), and profile system health.

### Interactive & Process Control
top, htop, ps, kill, nice, renice.

### Resource & Telemetry
vmstat, iostat, sar (from sysstat), free, uptime, lsof.

### Modern & Web Dashboards
btop, glances, Cockpit, Nagios.

________________________________________
## Storage, Disk & File System Management
Covers partitioning, logical volume management, formatting, mounting, and checking disk usage.

### Partitioning & Volumes
fdisk, parted, lsblk, blkid, LVM tools (pvcreate, vgcreate, lvextend).

### Filesystems & Mounts
mkfs, fsck, mount, umount, /etc/fstab.

### Space & File Inspection
df, du, ncdu, stat, file.
________________________________________
## File Operations & Text Processing
Essential for navigating directories, manipulating files, and parsing logs or configuration files directly in the shell.

### File Manipulation & Sync
ls, cp, mv, rm, find, locate, tar, rsync.

### Text Filtering & Parsing
grep, awk, sed, cut, sort, uniq, tr, diff.

### Editors & Pagers
vim, nano, less, head, tail, cat.
________________________________________
## User, Group & Permission Management
Controls identity, authentication, and access control lists across the filesystem.

### Accounts & Groups
useradd, usermod, userdel, groupadd, passwd, chage.

### Permissions & Privilege Escalation
chmod, chown, chgrp, umask, sudo, visudo.

### Session Inspection
id, who, w, last, whoami.
________________________________________
## Package & Software Management
Package management in Linux is a centralized system that automates installation, upgrading, configuration, and removal of software and libraries. Package Management is heavily distro dependent as we will see below.

### Core Components
There are four essential parts in package management:
- package: a compressed archive file like .deb, .rpm
- repos: centrally maintained repositories with all packages
- dependencies: sub-packages (helper libraries) required for a package to work
- package manager: software that communicates with repos, manages dependencies and installs files
 
The process of installing is managed by the package manager. When typing something like: $ sudo apt install vlc, the package manager does the following:
- Check local cache: check for available software versions
- Fetch metadata from repos: checks requirements from repos
- Resolve dependencies: maps out every required helper library and adds each to a download queue
- Download package: downloads all helper libraries and the actual package
- Install package: extract all files to the correct location

### Dependencies 
Whenever you install an app the package manager will also install the dependencies. It is common in Ubuntu/Linux that applications share the same libraries. When you remove the application the dependency will stay on your system. So `$ apt autoremove` will remove those dependencies that were installed and are no longer used by anything else.

### Tools 
There are two levels tools:
- high-level (front-end): everyday user interaction, does all the above (apt, dnf, pacman, zypper)
- low-level (back-end): direct file manipulation, does all the above except dependency management (dpkg, rpm).

Package Managers
- Debian/Ubuntu/Linux Mint/Kali Linux (focus in this note)
    - file extension: .deb
    - low level tool: dpkg
    - high-level tool: apt, apt-get (advanced package manager)
- Red Hat/Fedora/RHEL
    - file extension: .rpm
    - low level tool: rpm
    - high-level tool: dnf (dandified yum) or yum (legacy)
 - Arch Linux
    - file extension: .pxg.tar.zst
    - unified tool: pacman

Universal Packages
To overcome the fact that one distro cannot handle packages from another distro, a unified approach is chosen: snap and flatpak. Snap packages use loop devices, see Device Management in the Kernel sections

@@@ 
snap
@@@


### apt Basics
The package manager apt is a fully fledged software installation and removal program. It has progress bars, automatic verbose output etc. 
- repo locations:  /etc/apt/sources.list 
NB: On Ubuntu: /etc/apt/sources.list.d/ubuntu.sources, this section will still refer to sources.list (in line with the manual page for apt)
- local package index of available software: a cached map of available versions

### Debian/Ubuntu
apt, apt-get, dpkg.

### RHEL/Fedora/Alma
dnf, yum, rpm.

### Universal & Other
zypper, pacman, snap, flatpak.
________________________________________
## Networking & Connectivity
Encompasses interface configuration, routing, DNS resolution, packet capture, and remote access.

### Configuration & Routing
ip (ip a, ip r), nmcli, ethtool, route.

### Diagnostics & Sockets
ping, traceroute, mtr, ss, netstat, dig, nslookup, curl, wget.

### Packet Analysis & Remote Access
tcpdump, Wireshark, ssh, scp, sftp, tmux, screen.
________________________________________
## Security, Hardening & Auditing
Protects the host against unauthorized access, enforces mandatory access controls, and audits vulnerabilities.

### Firewalls
ufw, firewall-cmd (firewalld), iptables, nftables, Shorewall.

### Access Control & Hardening
SELinux (getenforce, semanage, restorecon), AppArmor, fail2ban, sbctl.

### Scanning & Cryptography
Nmap, openssl, gpg, ssh-keygen, lynis, age.
________________________________________
## Logging & Troubleshooting
Centralizes system events, application output, and audit trails for root-cause analysis.

### Log Inspection
journalctl (systemd journal), rsyslog, logrotate.

### System Call & Binary Tracing
strace, ltrace, gdb.
________________________________________
## Automation, Containers & Infrastructure as Code
Modern sysadmin workflows extend beyond single servers to declarative configuration, virtualization, and orchestration.

### Scripting & Version Control
bash, zsh, python, git.

### Configuration Management
Ansible, Puppet, Chef, SaltStack, Terraform.

### Containers & Virtualization
docker, podman, kubectl, virsh (KVM/QEMU), VirtualBox.

<div style="break-after: page;"></div>

*********************************************
# USER SPACE & APPLICATIONS

________________________________________
## User Space & Applications

The top layer where day-to-day user tasks and graphical or server-side software execute in non-privileged user mode.
• Subcomponents:
	• Graphical Environments: Window managers and desktop environments like GNOME or KDE Plasma.
	• User Applications: Browsers, office suites, and server daemons (web servers, databases).

. System calls (open, write, read, close but also socket(), connect(), poll(),  they are entry points implemented by the kernel

The above mentioned library has functions thst are not system calls!
Typically glibc


Server calls

<div style="break-after: page;"></div>

*********************************************
# APPENDIX

________________________________________
## Essential Linux Files
This section discusses where essential types of files can be found, grouped by a loosely defined 'function'.

### Configuration

### Daemons

### Device Files

### Sockets
Sockets

/etc
/dev
/all binaries

/proc/<PID>/fd
________________________________________
## Regular Expressions
Regular expression is a feature used in shells and certain programs like `perl`, `awk`, `sed`. NB: perl and python each have their own regex logic that is slightly different from below!

### Concepts
A Regular Expression (regex) is a sequence of characters that forms a search pattern. It is used to find, match, validate, or replace strings within text. 
 
Building Blocks: 
- Literal matching: 
    - cat : match exact word cat
    - 123 : match exact digits 123
- Wildcard: 
    - . : match any single char e.g., c.t -> matches: cat, cut, cgt, ...
- Character class: 
    - [ ] : match any single char: c[auo]t -> only matches cat, cut, cot
- Quantifiers: 
    - ? : match preceding char 0 or 1: ca?t matches ct or cat 
    - * : match preceding char 0 or more: ca*t -> matches ct, cat, caat, ...
    - + : match preceding char 1 or more: ca+t -> cat, caat, ... (but not ct)
    - {i} : match preceding char exactly i times: ca{2}t -> matches only caat 
    - {i,j} : match preceding char i to j times: ca{1,2}t -> matches only cat, caat 
- Shorthand
    \d  -> match any digit, same as [0-9]
    \w -> match any word char, same as [0-9a-zA-Z_]
    \s -> match any white space (space, tab)
- Location in sentence
    ^xxx -> match xxx if xxx at start of sentence 
    xxx$ -> match xxx if xxx at end of sentence 
- Logical Operator
    | -> match a OR b : cat|dog -> match cat or dog
- Grouping
   () -> for conditions, clarity -> th(a|e)n-> match then OR than
- Greediness vs Laziness
By default, regex consumes entire string, then backtracks character by character until there is a match often capturing too much.
@@@
- Special Cases
    - (?:   ) : non-capturing groups @@@
    - (?<=  ) : +ve look-behind: (?<=\$)\d+ matches 100 in  $100.
    - (?<!  ) : -ve look-behind: (?<!-)\d+ matches 5 but not -5

### BRE
There are two types of regex in Linux: BRE (grep and sed) and ERE (awk).
In BRE (Basic Regular Expression), a POSIX standard, special characters are treated differently: 
?  +  {  }  |  (   ) are matched as *literals* unless escaped with a backslash e.g., \?  \+. 
In BRE some of previous entries change to:
-  \? -> match preceding char 0 or 1: ca\?t -> ct, cat
-  \+ -> match preceding char 1 or more: ca\+t -> cat, caat 
-  \| -> match a OR b : cat\|dog -> cat or dog is matched 
-  \(  \) -> create blocks within a regex (useful w conditions)
-  \{i\} -> match preceding char exactly i times: ca\{2\}t -> caat 

### ERE
In Extended Regular Expressions special characters do not need escaping. ERE is used by awk, egrep (grep -E) and sed -E.

### Bash Scripting
See also [# PROGRAMMING]. Bash has a built in conditional testing construct [[ ... ]].
It is possible to combine this with a regex , '=~' as follows:
if  [[ "$string" =~ regex_pattern ]]; then
   echo "Match found!"
fi
NB: the regexp_pattern should be unquoted.

________________________________________
## Data Formats

Base64
Password hashing

### Hashing
Hashing is a one-way cryptographic method used in many applications, including user authentication. The hash is stored in /etc/shadow (setuid). The format of the string in the shadow file is: $id$salt$hash as follows:
- $id$ = determines the hashing algorithm to use
    $1$ = MD5 (obsolete)
    $2a$ = Bcrypt
    $5$ = SHA-256
    $6$ = SHA-512
    $y$ = Yescrypt (now the default)
- $salt$ = random string added to password before hashing so that identical passwords produce completely different hashes (protects against rainbow tables hacking)
- $hash$ = the actual calculated hash
When a user types his password, it is salted with $salt$, then run through the Hash algorithm in $id$, which produces a hash. This hash is compared to $hash$. If it is the same the password is deemed the same. 

________________________________________
## Data Centres


@@@ Hypervisors
@@@ vmware
@@@ etc
