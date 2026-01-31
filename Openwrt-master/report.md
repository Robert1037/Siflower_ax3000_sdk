# Atetools: UBI to Raw MTD Migration Report

## Overview

Migrated the `atetools` factory flash access from UBI (Unsorted Block Images) read/write API to normal MTD (Memory Technology Device) read/write for NAND flash.

## Files Modified

1. `sf_kernel/linux-5.10/arch/riscv/boot/dts/siflower/sf21a6826-fullmask-6826sg2_v4-nand.dts`
2. `package/siflower/bin/atetools/src/main.c`
3. `package/siflower/bin/atetools/src/ate_server.c`
4. `package/siflower/bin/atetools/src/CMakeLists.txt`

---

## 1. DTS (`sf21a6826-fullmask-6826sg2_v4-nand.dts`)

**Before**: Factory data lived inside a UBI volume within the single "ubi" partition.

**After**: Factory data has its own dedicated raw MTD partition:

| Partition | Address | Size | Notes |
|---|---|---|---|
| `fbl` | `0x00000` | `0x20000` (128KB) | Unchanged |
| `factory` | `0x20000` | `0x20000` (128KB) | **NEW** - raw MTD, one NAND erase block |
| `ubi` | `0x40000` | rest of flash | Shifted forward, UBI volume for factory removed |

The `factory:` label now points to the raw MTD partition, so `sf21a6826-factory.dtsi` (nvmem cells) continues to work unchanged.

## 2. `main.c` and `ate_server.c`

| Item | Before (UBI) | After (MTD) |
|---|---|---|
| Header | `#include <libubi.h>` | `#include <mtd/mtd-user.h>` |
| Device | `/dev/ubi0_1` | `/dev/mtd1` |
| Global state | `libubi_t libubi` | `struct mtd_info_user mtd_info` |
| `flash_init()` | `libubi_open()` + `ubi_probe_node()` + `ubi_get_vol_info()` | `open()` + `ioctl(MEMGETINFO)` |
| `flash_deinit()` | `libubi_close()` | No-op |
| Read all | `open(UBI)` + `read()` | `open(MTD)` + `read()` (same logic) |
| `flash_write()` | `ubi_update_start()` + write loop | `ioctl(MEMERASE)` + `write()` |

### Key Differences: UBI vs Raw MTD

| | UBI (`/dev/ubi0_X`) | Raw MTD (`/dev/mtdN`) |
|---|---|---|
| **Read** | Plain `read()` | `lseek()` + `read()` |
| **Write** | `ubi_update_start()` + `write()` | Must **erase** first (`MEMERASE` ioctl), then `write()` |
| **Erase** | Handled automatically by UBI | Manual via `MEMERASE` ioctl |
| **Wear leveling** | Built-in | None |
| **Header** | `<libubi.h>` | `<mtd/mtd-user.h>` |

### flash_write() Implementation Details

The critical change is in `flash_write()`. With UBI, `ubi_update_start()` handles erasing internally. With raw MTD on NAND, the erase must be done explicitly:

1. Read entire partition into `data_buf` (read-modify-write pattern)
2. Patch `data_buf` with new data at the requested offset
3. Erase the NAND blocks covering `CAL_MAX_LEN`, aligned to `mtd_info.erasesize`
4. Write the entire `data_buf` back

## 3. `CMakeLists.txt`

- Removed `find_library(ubi NAMES ubi REQUIRED)`
- Removed `TARGET_LINK_LIBRARIES(ate_cmd ${ubi})` and `TARGET_LINK_LIBRARIES(ate_server ${ubi})`
- MTD ioctls (`MEMGETINFO`, `MEMERASE`) come from kernel headers (`<mtd/mtd-user.h>`) -- no userspace library needed.

## Important Notes

- **`/dev/mtd1`** assumes the factory partition is the second MTD partition (mtd0=fbl, mtd1=factory, mtd2=ubi). Verify at runtime with `cat /proc/mtd`.
- The 128KB partition size accommodates `CAL_MAX_LEN = 16384` (16KB) with room to spare.
- Raw MTD on NAND has **no wear leveling** -- acceptable for factory data that's rarely written.
- All 15+ call sites (`flash_init`/`flash_read`/`flash_write`/`flash_deinit`) in both `main.c` and `ate_server.c` remain unchanged since only the underlying implementation was swapped.
- NAND writes must be page-aligned (typically 2048 bytes). `CAL_MAX_LEN = 16384` is a multiple of 2048, so this is fine.
- If bad block handling is needed in the future, consider adding `MEMGETBADBLOCK` ioctl checks before erase/write operations.
