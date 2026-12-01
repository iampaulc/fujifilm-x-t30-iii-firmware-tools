# fujifilm-x-t30-iii-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-T30-III** (`FWUP0037.DAT`, v1.16).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-T30-III** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0037.DAT` (v1.16, 110.56 MB) |
| **Container Type** | Type 8 |
| **Support Status** | **READ-ONLY (ECDSA P-256 72B)** |
| **SHA-256** | `8a32087606b1ded920458042528054b3b0416fbb04873e6840cfde031abd0d79` |
| **Decompiled Functions** | **3** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x1402bc.bin` | `0x1402bc` | 64-bit | `0x881000` | `0x88104c` | 1 | `decompiled/stream_00_0x1402bc.c.gz` |
| `stream_02_0x9c02bc.bin` | `0x9c02bc` | 64-bit | `0x11c1000` | `0x15f8c24` | 1 | `decompiled/stream_02_0x9c02bc.c.gz` |
| `stream_03_0x11802bc.bin` | `0x11802bc` | 64-bit | `0x2d85000` | `0x2dc9fa4` | 1 | `decompiled/stream_03_0x11802bc.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0037.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0037.DAT
node open-camera-firmware.mjs unpack FWUP0037.DAT unpacked/
```
