# CryptixOS

CryptixOS is a modern, modular operating system written entirely in C++. It aims to be a clean and extensible UNIX-like kernel featuring a preemptive scheduler, modular kernel, custom VFS, and flexible driver framework.

## Features

- Written in C++ with intrusive container support
- Preemptive scheduling and multitasking
- Custom virtual file system
- Dynamic kernel modules
- NVMe, ACPI, and PCI driver framework
- Extensible system call layer
- Clean standard library replacement: `Prism`

# Getting Started

## Requirements

- GCC / Clang (C++23)
- Meson + Ninja
- xorriso
- python 3
- xbstrap
- QEMU (x86_64)
- Optional: GDB

## Build Instructions

Before building the kernel, you need to build the system root (toolchain and base packages). Here's how:

```
mkdir build-sysroot       # Create a directory for the sysroot
cd build-sysroot          # Enter it
xbstrap init ..           # Initialize xbstrap using the main repo
xbstrap install base      # Build and install base packages
```

This step ensures you have the tools and libraries needed for building the OS.

And finally, building the kernel:
```
./Meta/run.py --target-arch x86_64 --compiler clang --build-type release setup
```
and if you want to run it:
```
./Meta/run.py --target-arch x86_64 --compiler clang --build-type release run-uefi|run-bios
```