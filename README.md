# Panasonic Lumix DMC-FS15 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (5 875 functions / 254 015 lines of C)** for the **Panasonic Lumix DMC-FS15** (Venus Engine IV (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key across 18 verified Lumix models).
  - MD5 verified (`@0x040`): `f354e682c4b56ff3c16d25f342973ed2`.
  - Roundtrip verified: `SHA-256 = 1733fd390007057b976227839677958648c9e437c347bf3deb3742c8f015afd1`.
- **Full C Decompilation Included (`decompiled/fs15_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x75be0000`** (`mn10300:LE:32:default`).
  - **5 875 functions** decompiled (**99.97% clean**, **254 015 lines of C**, ~6.15 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 11 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fs15_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x75be0000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 11 extracted partitions + `partitions.json` |
| `FS15_130.bin` / `FS15_130_DECRYPTED.bin` | Official & decrypted v1.30 firmware images |
| `FS15_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info FS15_130.bin
node lumix_fw_tool.mjs decrypt FS15_130.bin FS15_130_DECRYPTED.bin
node lumix_fw_tool.mjs scan FS15_130_DECRYPTED.bin
node lumix_fw_tool.mjs unpack FS15_130_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack FS15_130_DECRYPTED.bin decrypted_partitions FS15_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt FS15_MOD_DEC.bin FS15_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fs15_program.elf auto
```
