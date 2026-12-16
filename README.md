# rEFInd-for-All by Abz79 (Abdallah Terro)

An enhanced version of the original rEFInd UEFI boot manager, featuring improved mouse compatibility on older firmware, smoother pointer handling, and ACPI shutdown fixes for systems with unreliable firmware power-off behavior.

## Project Overview

rEFInd-for-All is modified rEFInd boot-manager software maintained by Abdallah Terro, also known as **Abz79** and **aterro**. It is based on original rEFInd rather than RefindPlus, and adds compatibility work for older or buggy UEFI firmware.

## Features

- Improved mouse and pointer compatibility with older Intel, Lenovo, Foxconn, and other UEFI firmware
- Reduced pointer and menu-selection flicker
- Smoother hover and deselection behavior
- Mouse, touch, and PS/2 trackpad support
- First-display pointer centering on the default boot selection
- Built-in mouse-cursor fallback when a cursor image is missing or transparent
- ACPI shutdown integration for firmware that reboots instead of powering off
- Separate IA32 and x86-64 EFI builds
- CLANG38/EDK2 build compatibility improvements

## How It Differs

- **rEFInd-for-All** modifies the original rEFInd codebase and focuses on mouse, pointer, firmware compatibility, build, and shutdown improvements.
- **[RefindPlus](https://github.com/Abz79/RefindPlus)** is based on the GOP-enhanced RefindPlus codebase and combines that graphics architecture with compatible input improvements.
- **[ABZ_Shutdown.efi](https://github.com/aterro/Abz_Shutdown)** is a standalone UEFI ACPI S5 shutdown utility derived from grub2fm's halt implementation.

## Downloads

- [Latest rEFInd-for-All release](https://github.com/Abz79/rEFInd-for-All/releases/latest)
- [All releases](https://github.com/Abz79/rEFInd-for-All/releases)

The Releases page provides EFI binaries and ZIP assets. Release notes document fixes, tested behavior, and known firmware-specific limitations.

## Installation

Back up the existing EFI System Partition before installing. Install the binary that matches your system architecture:

- `refind_x64.efi` for x86_64/AMD64 systems
- `refind_ia32.efi` for IA32 systems

Preserve a working recovery boot path and test the boot menu, mouse, touch or trackpad, and shutdown behavior before replacing an existing boot setup.

Compatibility varies by firmware, EFI implementation, system model, and configuration. `README.txt` is retained for the original upstream rEFInd installation documentation.

## Related Projects

- [RefindPlus by Abz79](https://github.com/Abz79/RefindPlus)
- [RefindPlusUDK](https://github.com/Abz79/RefindPlusUDK)
- [rEFInd-for-All](https://github.com/aterro/rEFInd-for-All)
- [ABZ_Shutdown.efi](https://github.com/aterro/Abz_Shutdown)

## Search Terms

rEFInd-for-All, Abz79, Abdallah Terro, aterro, rEFInd mouse fix, UEFI mouse compatibility, EFI pointer fix, older UEFI firmware, Intel UEFI, Lenovo UEFI, Foxconn UEFI, PS/2 trackpad, EFI boot manager, ACPI S5 shutdown
