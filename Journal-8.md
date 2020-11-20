**Difference between Serial and Parallel Transmission:**
Serial transmission and parallel transmission are two different ways to transport data between computers.
Serial Transmission: During serial transmission, data bits flow from one computer to the other, in both directions. One bit flows for each clock pulse. 8 bits are transferred at a time, with a start bit and a stop bit.
Parallel Transmission: During parallel transmission, many bits flow together from one computer to the other at the same time. The transmission of bits is faster than that of serial transmission. Parallel transmission is utilized for short-distance transfers.

The many comparisons between serial and parallel transmission are below:
Serial Transmission
* Data flows two ways on the same line.
* Cost-efficient.
* One bit transferred per clock pulse.
* Slow in comparison to parallel transmission.
* Typically used for long distance transfers.
* Uses a simple circuit.
Parallel Transmission
* Data flows in multiple lines.
* Not cost-efficient.
* Eight bits transferred per clock pulse.
* Fast in comparison to serial transmission.
* Typically used for short distance transfers.
* Uses a relatively complex circuit.

**I/O Control Methods**
It’s not realistically doable to connect an I/O device directly to a system bus because of how many differences in control methods and transmission mods there are that exist between I/O devices. Instead, there is a dedicated module for the I/O, which serves as an interface between the CPU and its peripherals. The module performs several functions such as to control the actions of the device, buffer data, perform error detection, and communicate with the CPU. Computers employ one of five general I/O methods, which include programmed I/O, memory-mapped I/O, interrupt-driven I/O, channel-attached I/O, and direct memory access. There is no clear best method, but the manner in which the computer controls its I/O is very influential on the overall design and performance of the system.

Programmed I/O: Programmed I/O, also known as polled I/O or port I/O, is the simplest way for a CPU to communicate with its I/O device. The CPU continually monitors a control register associated with each I/O port, and when a byte arrives in one of those ports, a bit in the control register is set as well. The CPU eventually monitors the whole port and notices that a “data ready” control bit is set. The CPU then resets that control bit, retrieves its byte, and processes the byte according to the instructions programmed for that specific port. When processing is complete, the CPU goes back to monitoring the control registers.

Interrupt-driven I/O: This is one of the most common control methods, and one of the more efficient ones. Interrupt-driven I/O can be seen as the opposite of programmed I/O. Instead of the CPU continually asking its attached devices if they have any input, the devices to the asking; they tell the CPU when they have data to send. The CPU will proceed with other tasks until a device requesting service sends an interrupt to the CPU, and an interrupt is usually generated for each word of information that is to be transferred.

Memory-mapped I/O: For programmed I/O, the system needs a lot of different instructions to control the I/O. To be specific, the system needs to know how to check a device’s status, transfer bytes to and from the device, and verify that the transfer was correctly executed. Programmed I/O has serious limitations. One such limitation is that adding a new device to the system may require changes to the CPU’s control store or its hardwired control matrix. Memory-mapped I/O is more simple and more elegant. In memory-mapped I/O, the I/O devices share the same address space with the main memory. Data transfers to and from the I/O device are done by moving bytes to and from the memory address mapped to the device. From the point of view of the CPU, memory-mapped I/O looks just like a memory access, so the same instructions to move data to and from the memory can be used for moving data to and from the I/O. This greatly simplifies system design.

Direct memory access: With both interrupt-driven I/O and programmed I/O, the CPU moves data to and form the I/O device. The instructions used for these methods are simple enough to be programmed into a dedicated chip, which is the idea behind direct memory access. When a system uses direct memory access, the CPU offloads execution of tedious I/O instructions. The CPU provinces the direct memory access controller with the location of the bytes to be transferred, the number of bytes to transfer, and the destination device of memory address. Communication typically takes place through special I/O registers on the CPU.

Channel I/O: With channel I/O, one or more I/O processors control several I/O pathways known as channel paths. Channel paths for “slow” devices, like terminals and printers, can be combined to allow management of several of these devices with just one controller. On IBM mainframes, a combined path is called a multiplexor channel, and channels for disk drives and other “fast” devices are called selector channels. I/O channels are driven by little CPUs called I/O processors, which are optimized for I/O. Unlike DMA circuits, I/O processors have the ability to execute programs that include arithmetic-logic and branching instructions.

**Character I/O vs. Block I/O**
Pressing a key on a computer’s keyboard sets up a sequence of activities that process the keystroke as a single event. The reason for this is found within a keyboard’s mechanics. Each key controls a small switch that closes a connection in the matrix of conductors that runs horizontally and vertically beneath the keys. When the key switch closes, a special scan code is read by the circuitry of the keyboard. That scan code is then passed onto a serial interface circuit, that translated the scan code into a character code, and the interface places that character code in a keyboard buffer that low memory maintains. Right afterward, an I/O interrupt signal is raised. The characters wait patiently in the buffer until they’re retrieved, one at a time, by a program. The keyboard circuits can only process a new keystroke once the old one is on its way to the buffer. While it’s easy to press two keys at once, only one of the strokes can be processed at a time, so interrupt-driven I/O processing is the best handler for the random, sequential nature of character I/O.

Magnetic tapes and disks store data in blocks. Consequently, it makes sense to manage tape and disk I/O in block units. Block I/O lends itself to channel I/O processing or DMA. And those block units can be in different sizes, depending on the particular amount of hardware, software, and/or applications involved with it. If the system is being tuned for optimal performance, then figuring out the ideal block size is important. In high-performance systems, large blocks are handled more efficiently than small blocks are handled. Slower systems should manage bytes in smaller blocks. Otherwise, the system could become unresponsive to the user’s input during I/O.

**Guided Questions**
_Pick an I/O device (keyboard, scanner, USB thumb drive, etc.). Describe what I/O control method would be best for the device, and whether it should use character or block I/O._
For this question I picked a keyboard. I believe that an I/O control method that can process the many keystrokes done when using a keyboard quickly would be practical for the keyboard. Therefore I pick interrupt-driven I/O for it, as the keyboard will register the key strokes quickly. Also, because a keyboard’s circuitry reads scan codes and processes them into character codes, a keyboard uses character I/O.

_Based on the "Difference between Serial and Parallel Transmission" table in the web link, give an example of an I/O scenario where serial transmission would be better than parallel transmission. Justify your answer._
If I were to build a home computer, I would pick serial transmission over parallel transmission for it. The cost of cable would make parallel transmission impractical, and it would be more difficult for me to set up a computer with parallel transmission than it would be for me to set up a computer with serial transmission, so serial transmission is better than parallel transmission for a home computer.