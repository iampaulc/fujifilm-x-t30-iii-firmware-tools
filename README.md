# Fujifilm X-T30-III — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (3 functions)** for the **Fujifilm X-T30-III** (Unknown, Type 8) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **READ-ONLY (ECDSA P-256 72B)**
- **Firmware Tested**: `FWUP0037.DAT` (v1.16, 110.56 MB)
- **SHA-256**: `8a32087606b1ded920458042528054b3b0416fbb04873e6840cfde031abd0d79`
- **Ghidra 12.2 Decompilation**: **3 functions** exported across 3 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (3 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x1402bc.bin` | `0x1402bc` | 64-bit | `0x881000` | `0x88104c` | 1 | `decompiled/stream_00_0x1402bc.c.gz` |
| `stream_02_0x9c02bc.bin` | `0x9c02bc` | 64-bit | `0x11c1000` | `0x15f8c24` | 1 | `decompiled/stream_02_0x9c02bc.c.gz` |
| `stream_03_0x11802bc.bin` | `0x11802bc` | 64-bit | `0x2d85000` | `0x2dc9fa4` | 1 | `decompiled/stream_03_0x11802bc.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0037.DAT
node open-camera-firmware.mjs unpack FWUP0037.DAT unpacked/
```
