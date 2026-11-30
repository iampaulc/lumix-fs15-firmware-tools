# Panasonic Lumix DMC-FS15 - Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-FS15
- **SoC / CPU**: Venus Engine IV (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: uITRON
- **Firmware**: `FS15_130.bin` (v1.30, `6489600` bytes / `0x630600`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `f354e682c4b56ff3c16d25f342973ed2` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `1733fd390007057b976227839677958648c9e437c347bf3deb3742c8f015afd1`
- **SDRAM Load Address (VMA)**: `0x75be0000`
- **Ghidra 12.2 C Decompilation**: **5 875 functions** (**99.97% clean**, 254 015 lines, 6.15 MB) in `decompiled/fs15_program_all.c`

---

## 2. Partition Table (11 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2c0000` (2816 KB) | `0x00010000` |
| `02` | `storage` | `0x2c4600` | `0x0` (0 KB) | `0x00320000` |
| `03` | `eep_ow_a` | `0x2c4600` | `0x2000` (8 KB) | `0x00320000` |
| `04` | `eep_ow_b` | `0x2c6600` | `0x2000` (8 KB) | `0x00324000` |
| `05` | `eep_adj` | `0x2c8600` | `0x3000` (12 KB) | `0x00328000` |
| `06` | `eep_fix` | `0x2cb600` | `0x5000` (20 KB) | `0x0032b000` |
| `07` | `history` | `0x2d0600` | `0x10000` (64 KB) | `0x00330000` |
| `08` | `osdover` | `0x2e0600` | `0x180000` (1536 KB) | `0x00340000` |
| `09` | `osddata` | `0x460600` | `0x180000` (1536 KB) | `0x004c0000` |
| `10` | `frame_pack` | `0x5e0600` | `0x50000` (320 KB) | `0x00bd0000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: FS15 v1.30 ===
Partitions: 11
Program VMA (detected): 0x75be0000
Free Code Cave (0xFF) : 0x24f874..0x2bffff (449.9 KB)
  DMC-          -> 0xff10:"DMC-FS15"
  .upd          -> 0x1f2941:"A:\\FS15e.upd", 0x1f294d:"A:\\FS15.upd"
  .AHX          -> 0x1fe6d5:"u\\FS15.AHX", 0x1fe6e0:"\\FS15E.AHX"
  FIRMWARE.BIN  -> 0x216a55:"B:\\FIRMWARE.BIN", 0x216a65:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x216a37:"B:\\ROMDATA.BIN", 0x216a46:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x21682b:"B:\\SETUP.ADJ", 0x216839:"A:\\SETUP.ADJ", 0x216a1b:"uB:\\SETUP.ADJ"
  .RW2          -> 0x216b14:".RW2", 0x217e53:".RW2"
  .RAW          -> 0x216b0e:".RAW", 0x217e59:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x960ec
```
