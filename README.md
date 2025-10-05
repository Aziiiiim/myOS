# A Minimal x86 Operating System with Built-in Pong

## Overview

THis repository contains the code of a minimal operating system written in C and x86 Assembly, designed to run on a real or emulated x86 architecture (via QEMU).
It boots from scratch — setting up the bootloader, GDT, IDT, and basic hardware drivers — before launching a Pong game directly from the kernel.

The goal of this project is to explore the low-level mechanisms behind an operating system:
- Boot sequence & protected mode transition
- Interrupt and IRQ handling
- Basic device drivers (keyboard, timer, VGA)
- Memory segmentation setup
- Hardware-driven game loop in kernel space

---

## Architecture Overview

The OS is structured into several layers:

### Bootloader

Assembly code responsible for:
- Booting from disk and switching the CPU to protected mode
- Loading the kernel into memory
- Setting up the Global Descriptor Table (GDT)
- Initializing printing routines and segment switching


Key files :
- **boot.asm** – main bootloader entry (loaded by BIOS)
- **entry.asm** – kernel entry point after loading
- **gdt.asm** – defines GDT and segment descriptors
- **print.asm** – simple VGA text output from bootloader
- **switch_pm.asm** – transitions CPU from real to protected mode


### Kernel

The kernel forms the core of the OS and contains:

- **main.c** – the kernel’s entry point; runs the Pong game
- **main.h** – kernel-level global definitions and enums
- **util.c/h** – timing utilities and helper functions
- **type.h** – defines GDT and segment descriptors
- **print.asm** – custom type definitions

Once the boot sequence is complete, the kernel:
- Initializes interrupts (isr_install(), irq_install()),
- Starts the system timer,
- Registers the keyboard driver,
- Launches the Pong game loop.

### Drivers

Drivers are written in C and abstract the low-level hardware operations:

- **vga_driver** – draws pixels, boxes, and text on screen in VGA mode
- **keyboard** – handles keyboard IRQ input and player paddle control
- **timer** – provides clock interrupts and millisecond timing

These interact directly with hardware I/O ports (through the ports module in /x86).

### x86 Interrupts & Hardware Interface

Contains the interrupt handling layer:
- **idt** – Interrupt Descriptor Table setup
- **isr** – Interrupt Service Routines for CPU exceptions
- **interrupt.asm** – low-level stubs for each ISR
- **ports** - read/write functions for I/O ports

This layer allows the kernel to respond to hardware events such as key presses and timer ticks.

---

## Build & Run
### Before running it
To run it yourself, you will need:
- NASM
- clang (or a gcc cross compiler, this will require you to update your makefile in consequences)
- lld
- qemu
- gnumake (or equivalent)

### Run it
```bash
    make
    make run
    make clear
```

### When running
- **W** -> Move up
- **S** -> Move down

## Notes

This is a student free-time project, not a production-ready engine.

Codebase is organized to make refactoring and pattern usage clear.
I have provided the code with several comments to make the responsibility of each file & functions more clear. 

Some identifiers may still be in French;

Any advice is very well welcome !

---

## Author

**Azim Barhoumi**