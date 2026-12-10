# Cudy WBR3000UAX v1 256MB / WR3000U v1 — validated BL2 at 1600 MHz

Status: **hardware-tested and boot-validated** on Cudy WBR3000UAX v1 256MB and its WR3000U v1 hardware clone, with 256 MiB SPI NAND.

## Immutable tested artifact

- Artifact: `Cudy-WR3000U-WBR3000UAX-v1-256M-BL2-CPU1600.img`
- Build: GitHub Actions run #3 (run ID `48375440947`)
- Artifact ID: `16322720063`
- Size: `238432` bytes (`0x3a360`)
- SHA-256: `fc3208af67309a0351ea709d7042c041b39f2509d5fb0342de5b1ff16756ba8e`
- ATF: SP1 (`atf-20240117-bacca82a8`)
- ARMPLL target: 1600 MHz
- FIP base: `0x3c0000`
- FIP size: `0x200000`

Do not replace or rebuild this known-good artifact when reproducing the tested configuration. Verify the SHA-256 before flashing.

## Hardware validation

The tested image was flashed to BL2 only; the already-installed Cudy SP1 FIP was retained. The router booted through BL2, BL31, U-Boot, Linux and OpenWrt.

UART evidence:
- BL2 reports `MT7981_ARMPLL_FREQ_MHZ=1600`, `ARMPLL_CON1=0x50000000 (1600 MHz)`, and `CPU: MT7981 (1600MHz)`.
- DDR3 512 MiB memory test passed.
- Winbond SPI NAND detected as 256 MiB; NMBM attached successfully.
- BL31 and U-Boot 2025.07.1-Mediatek started successfully.
- OpenWrt kernel 6.12.112 and userspace init started successfully.

Runtime validation in OpenWrt 25.12.6:
- Board: `cudy,wbr3000uax-v1-256`.
- DRAM: approximately 512 MiB installed (496716 KiB reported by `free`).
- Linux clock framework reports `armpll = 1600000000` Hz.
- NAND partition map: BL2 1 MiB; u-boot-env 512 KiB; Factory 2 MiB; bdinfo 256 KiB; FIP 2 MiB; ubi 230 MiB.
- NMBM attached successfully.
- UBI attached `mtd5`: 1840 good PEBs, 0 bad PEBs, 0 corrupted PEBs, 38 PEBs reserved for bad-block handling.
- UBI volumes `kernel`, `rootfs`, and `rootfs_data` all report state `OK`; `rootfs_data` is 1667 LEBs (~200 MiB).

## Operational caution

This validation proves boot stability and the 1600 MHz ARMPLL clock setting. It does **not** by itself validate firmware sysupgrade, failsafe web upgrade, recovery, or rollback. Those must be tested separately without modifying BL2 or the known-good FIP.
