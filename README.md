AC6502-WOZMON
===========

Wozmon ROM for the [AC6502](https://github.com/AC6502/AC6502-ACE) family of computer systems.

This builds Wozmon as a standalone 32KB ROM. The [BIOS](https://github.com/AC6502/AC6502-BIOS) also carries a copy at `$FF00`, reachable with `SYS 65280` from BASIC (BIOS 1.x also has `G FF00` from its Monitor) — this repository is for running it on its own, with no BIOS underneath.

## Prerequisites

### Install cc65 Toolchain

The cc65 toolchain provides the assembler and linker needed to build 6502 assembly code.

macOS (using Homebrew):
```bash
brew install cc65
```

Linux (Debian/Ubuntu):
```bash
sudo apt-get install cc65
```

Other platforms: See [cc65 documentation](https://cc65.github.io/)

### Optional: Install minipro (for EEPROM burning)

Only required if you plan to program an AT28C256 EEPROM chip:
```bash
brew install minipro
```

## Building

Build the ROM image:
```bash
make
```

This generates:
- `Wozmon.bin` - 32KB ROM image ($8000-$FFFF)
- `Wozmon.lst` - Assembly listing file for debugging

## Verification

View the generated binary as hex dump:
```bash
make view
```

## Programming EEPROM

To burn the ROM to an AT28C256 EEPROM chip using a TL866 programmer:
```bash
make eeprom
```

**Note:** This requires a TL866 (or compatible) programmer and the minipro software.

## Cleaning Build Artifacts

Remove generated files:
```bash
make clean
```

## Related

- [AC6502-ACE](https://github.com/AC6502/AC6502-ACE) — the hardware, and the index of the whole family
- [AC6502-BIOS](https://github.com/AC6502/AC6502-BIOS) — the full firmware, which also carries Wozmon at `$FF00`
- [AC6502-NOP](https://github.com/AC6502/AC6502-NOP) — an all-NOP ROM for earlier bring-up
- [bin2woz](https://github.com/acwright/bin2woz) — converts a binary into a Wozmon serial upload

## License

MIT License — see [LICENSE](LICENSE).
