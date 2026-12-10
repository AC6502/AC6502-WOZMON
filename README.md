AC6502-WOZMON
=============

Wozmon, Steve Wozniak's machine-code monitor from the Apple I, built as a ROM of its own for the AC6502 family of
homebrew 65C02 computers. With it fitted, a terminal on the serial port can read and write memory and run code, with
no other firmware on the machine.

**[Website](https://ac6502.org)** · **[Docs](https://docs.ac6502.org/basic/machine#wozmon)** · **[Get the ROM](#get-the-rom)**

## What it is for

This builds Wozmon as a standalone 32 KB ROM. The [BIOS](https://github.com/AC6502/AC6502-BIOS) also carries a copy
at `$FF00`, reachable with `SYS 65280` from BASIC (BIOS 1.x also has `G FF00` from its Monitor). This repository is
for running it on its own, with no BIOS underneath: a first step up from [AC6502-NOP](https://github.com/AC6502/AC6502-NOP)
when bringing up a new board, before the BIOS goes in.

It talks through the Serial Card at 19,200 baud, 8-N-1. Wozmon's commands are the same as the BIOS's copy, which
[the docs](https://docs.ac6502.org/basic/machine#wozmon) show; [bin2woz](https://github.com/acwright/bin2woz) turns a
binary into text you can paste into it.

## Get the ROM

`Wozmon.bin` in this repository is the image: 32 KB (`$8000–$FFFF`), with Wozmon at `$FF00`. Burn it to an AT28C256
EEPROM with a TL866 programmer and [minipro](https://gitlab.com/DavidGriffith/minipro) (`brew install minipro`):

```bash
make eeprom
```

To build it yourself, install [cc65](https://cc65.github.io/) (`brew install cc65` on macOS, or
`sudo apt-get install cc65` on Debian and Ubuntu), then:

```bash
make            # Wozmon.bin, and Wozmon.lst, the assembly listing
make view       # a hexdump of the image
make clean      # remove what make built
```

AC6502 is a family of five 65C02 computers: see [ac6502.org](https://ac6502.org) and
[the family in the docs](https://docs.ac6502.org/family/).

## License

MIT License — see [LICENSE](LICENSE).
