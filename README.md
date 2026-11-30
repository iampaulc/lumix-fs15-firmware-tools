# Panasonic Lumix DMC-FS15 — Firmware Reverse Engineering & Modding Toolkit

Complete decryption, partition extraction (11 partitions), bit-for-bit re-signing, and full **Ghidra MN103S C decompilation (5 875 functions, 99.97% clean, 254 015 lines)** for the **Panasonic Lumix DMC-FS15** (v1.30), powered by [lumix-upd-toolkit](https://github.com/iampaulc/lumix-upd-toolkit).

- **MD5 (@0x040)**: `f354e682c4b56ff3c16d25f342973ed2`
- **SHA-256 roundtrip**: `1733fd390007057b976227839677958648c9e437c347bf3deb3742c8f015afd1`
- **SDRAM VMA**: `0x75be0000`

```bash
node lumix_fw_tool.mjs info FS15_130.bin
node lumix_fw_tool.mjs decrypt FS15_130.bin FS15_130_DECRYPTED.bin
node lumix_fw_tool.mjs scan FS15_130_DECRYPTED.bin
node lumix_fw_tool.mjs unpack FS15_130_DECRYPTED.bin decrypted_partitions
```
