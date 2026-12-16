# rEFInd-for-All

**A modified rEFInd boot manager for older or buggy UEFI firmware, with improved mouse, pointer, touch, trackpad, and shutdown compatibility.**

## Features

- Improved mouse and pointer behavior on older UEFI firmware
- Mouse, touch, and PS/2 trackpad support
- Pointer centering and flicker reduction
- Smoother menu hover and selection redraw behavior
- Built-in cursor fallback when `mouse.png` is missing or transparent
- ACPI shutdown workaround for firmware that restarts instead of shutting down
- IA32 and x86-64 EFI binaries

## Downloads

- [Latest release](https://github.com/Abz79/rEFInd-for-All/releases/latest)
- [All releases](https://github.com/Abz79/rEFInd-for-All/releases)

## Related Projects

- [RefindPlus](https://github.com/Abz79/RefindPlus)
- [RefindPlusUDK](https://github.com/Abz79/RefindPlusUDK)
- [RefindPlus Mod at aterro](https://github.com/aterro/RefindPlus)
- [ABZ_Shutdown.efi at aterro](https://github.com/aterro/Abz_Shutdown)

## Supported Architectures

- x86_64 / x64
- IA32

## Installation and Safety

Back up the EFI System Partition before installation. Verify the architecture and downloaded assets, preserve a recovery boot path, and test mouse, boot-menu, and shutdown behavior before replacing a working setup.

Compatibility varies by firmware, EFI implementation, model, and configuration.

## Keywords

rEFInd-for-All, Abz79, Abdallah Terro, aterro, rEFInd mouse fix, UEFI pointer fix, EFI boot manager, trackpad, ACPI shutdown
