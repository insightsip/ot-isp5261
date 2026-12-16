# OpenThread for the Insight SiP ISP5261 module

This branch adds support for the **ISP5261** module (NXP RW612 + 4 MB QSPI NOR,
integrated antennas) to NXP's OpenThread SDK.

It is a fork of [NXP/ot-nxp](https://github.com/NXP/ot-nxp), branched from
`release/v1.4.0.5_26.03` (commit `d47d899`). That branch is kept here untouched;
the default branch `main` carries the ISP5261 support on top of it. Everything else — build system, examples, OpenThread
version, MCUXpresso SDK revisions — is unchanged, so the
[NXP documentation](https://github.com/NXP/ot-nxp/blob/main/src/rw/rw612/README.md)
applies as written. The only difference is the board name you pass to the build
script: `isp5261`.

> **802.15.4 variant required.** Thread needs the **ISP5261-WT** variant.
> The ISP5261-WX variant provides Wi-Fi and Bluetooth LE only.

## Prerequisites

A Linux host or WSL (Ubuntu), with CMake, Ninja and the `arm-none-eabi` GCC
toolchain. On WSL:

```bash
sudo apt install ninja-build cmake gcc-arm-none-eabi
```

## Quick start

```bash
# 1. Get the sources
git clone --recurse-submodules https://github.com/insightsip/ot-isp5261.git
cd ot-isp5261
./script/bootstrap

# 2. Download the MCUXpresso SDK (~several GB, one time)
./third_party/nxp_matter_support/scripts/update_nxp_sdk.py --platform common

# 3. Set up the build environment (once per shell)
export ARMGCC_DIR='<your-arm-none-eabi-gcc-dir>'
source ./third_party/nxp_matter_support/github_sdk/sdk_next/repo/mcuxsdk/mcux-env.sh
west mcuxsdk-export

# 4. Build
./script/build_rw612 ot_cli -DOT_NXP_BOARD_NAME=isp5261
```

Artifacts are produced in `build_rw612/rw612_ot_cli/`.

Other applications build the same way — append `-DOT_NXP_BOARD_NAME=isp5261` to
any of the targets documented by NXP:

```bash
./script/build_rw612 ot_cli_iperf     -DOT_NXP_BOARD_NAME=isp5261
./script/build_rw612 ot_br_wifi       -DOT_NXP_BOARD_NAME=isp5261
./script/build_rw612 ot_cli_ref_device -DOT_NXP_BOARD_NAME=isp5261
```

## ISP5261 specificities

The branch is configured for the module's hardware. Nothing below needs to be
set on the command line — it is already the default for `isp5261`.

**4 MB QSPI NOR.** The flash is mapped as follows, with the littlefs NV storage
in the last 64 KB. Its size is tunable through `gNVMSectorCountLink_d`.

```
0x08000400 - 0x08000FFF   FlexSPI configuration block
0x08001000 - 0x0800127F   vector table
0x08001280 - 0x083EFFFF   application (~3.93 MB)
0x083F0000 - 0x083FFFFF   NV storage, 16 sectors of 4 KB
```

**32.768 kHz crystal.** The module integrates one, and the build uses it as the
sleep clock. The internal FRO32K is not used.

**UART console on FLEXCOMM3** (`IO_MUX_FC3_USART_DATA`), 115200 8N1. If your
carrier board routes the console elsewhere, pass `-DBOARD_APP_UART_INSTANCE=0`
for FLEXCOMM0, or add a board-specific `pin_mux.c`.

This repository is a fork of [NXP/ot-nxp](https://github.com/NXP/ot-nxp).
Upstream's documentation is unchanged and still in the tree:
[README.md](../README.md) at the root, and
[src/rw/rw612/README.md](../src/rw/rw612/README.md) for the RW612 platform.
