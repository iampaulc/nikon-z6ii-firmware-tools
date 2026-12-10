# Nikon Z 6 II — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Gen 2 container decryption (`0x20` digest + `0x20` spaces + 3-table XOR), CRC-16 (`0x1021`) verification, and **Ghidra 12.2 C decompilation (440 functions)** for the **Nikon Z 6 II** (`Z6_2_0170.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **PARTIAL (READ-ONLY)** — Gen 2 (`0x00..0x20` header digest unverified for re-signing)
- **Processor**: `ARM:LE:32:v7`
- **Firmware Tested**: `Z6_2_0170.bin` (46.73 MB)
- **SHA-256**: `5a9640b4c07abe1ecbf5a52655cbec6b893bba045bb2a1a1d21055b9f8f9d06d`
- **Package CRC-16**: `0xcf9a` (OK)
- **Modules**: `ex1850_012000.bi`, `_tpj01_v140.bin`, `eg1850_mas_01700`, `vr1850_010100.bi`, `eg1850_sla_01700`
- **Ghidra 12.2 Decompilation**: **440 functions** exported (`decompiled/eg1850_mas_01700.c.gz`).

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (`eg1850_mas_01700.c.gz` + `functions_index.txt`) |
| `README.md` | Firmware summary, module map, and quick usage |

## Quick Usage

```bash
node open-camera-firmware.mjs info Z6_2_0170.bin
node open-camera-firmware.mjs unpack Z6_2_0170.bin unpacked/
```
