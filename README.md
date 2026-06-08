# com0com (preserved source archive)

This repository is a preserved archive of the source code for **com0com**, the
open-source null-modem emulator driver for Windows. com0com creates pairs of
virtual COM ports that are connected to each other, so that anything written to
one port appears on the other. It is widely used to bridge serial applications
without physical hardware.

## Original project

- **Author:** Vyacheslav Frolov
- **Licence:** GNU General Public License, version 2 (see [LICENCE](LICENCE))
- **Original home page and downloads:** https://sourceforge.net/projects/com0com/

All credit for the driver belongs to the original author. This archive does not
modify the driver source; it only preserves it in a form that is easy to access.

## Why this archive exists

The com0com driver is needed as a dependency for the
[**Workbench-Bridge**](https://github.com/sthomas69/Workbench-Bridge) component
of the [**Universal ESP32 Workbench**](https://github.com/sthomas69/Universal-ESP32-Workbench)
project (a fork of the
[original Universal-ESP32-Workbench by SensorsIot / Andreas Spiess](https://github.com/SensorsIot/Universal-ESP32-Workbench)).
The original driver source lives in a CVS repository on SourceForge, which is
awkward to access and clone reliably (the upstream history is a raw CVS dump
containing RCS `,v` revision files and CVSROOT administrative data).

To keep the Workbench-Bridge build reproducible, the latest (HEAD) revision of
the driver source has been extracted from that CVS dump into clean, readable
files and committed here as a normal git repository.

## What is included

This archive contains only the **com0com driver** itself, extracted from the
upstream `com0com/` module:

- `sys/` - the kernel-mode driver source
- `setup/` - the command-line setup utility (`setupc`) source
- `setupc/`, `setupg/` - additional command-line and GUI setup front ends
- `include/` - shared headers
- `NSIS/` - the NSIS installer script
- INF files, resource scripts, build files (`makefile`, `sources`), and the
  upstream documentation (`ReadMe.txt`, `Changes.txt`, `Building.txt`)

## What is deliberately not included

- The sibling **hub4com** and **com2tcp** tools from the upstream CVS dump.
  Their role is handled by the Workbench-Bridge, so they are not needed here.
- The CVSROOT administrative directory and the raw RCS `,v` revision files.
  Only the HEAD revision content has been extracted.
- **Signed installer binaries.** Driver installation on modern Windows requires
  signed binaries. The signed installer is published separately as a
  [GitHub Release](https://github.com/sthomas69/com0com/releases/latest) on this
  repository, rather than being committed to source control.

## Installing the driver

If you just want to install com0com (not build it), download the signed
installer from the
[latest GitHub Release](https://github.com/sthomas69/com0com/releases/latest)
of this repository and run it. The release asset is the verbatim signed
installer binary; source control here holds only the driver source.

## Building

Refer to the upstream `Building.txt` in this repository for the original build
instructions. Building the kernel-mode driver requires the Windows Driver Kit
(WDK).

## Licence

com0com is licensed under the GNU General Public License, version 2. The full
licence text is in [LICENCE](LICENCE) (a verbatim copy of the upstream
`license.txt`).
