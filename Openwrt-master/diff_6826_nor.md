# SF21A6826 NOR Board Variants Comparison

## Common Baseline

All variants share: SF21A6826 SoC, 256MB DDR, SPI NOR flash (same partition layout: 576KB bootloader + 64KB factory + firmware), dual-band WiFi over PCIe0 (bifurcated x2), and 4 QSGMII Ethernet ports (xgmac0-3).

## What Differentiates Them

### Clock Tree (the biggest hardware split)

- **v3 clocks (2250 MHz VCO):** `6826sg`, `6826sg_ap`
- **v4 clocks (2500 MHz VCO):** everything else — `sg_v4`, `sg2_v4`, `sgsrb`, `sgsrb_v4`, `zhaoyue`, `easymesh`

The v4 VCO is faster but bus clocks are actually lower (AXI 416 vs 562 MHz, NPU 416 vs 562 MHz) due to different divider ratios.

### PCIe Reset GPIO

- **GPIO 19:** `6826sg`, `6826sg_v4` (original PCB routing)
- **GPIO 22:** all others (sg2 and SRB onward)

### LEDs and Buttons

| Variant | Reset Button (GPIO 20) | Internet LED (GPIO 32) | Power LED (GPIO 33) |
|---------|:---:|:---:|:---:|
| `6826sg` | -- | -- | -- |
| `6826sg_v4` | -- | -- | -- |
| `6826sg2_v4` | -- | -- | -- |
| `6826sgsrb` | yes | yes | yes |
| `6826sgsrb_v4` | yes | yes | yes |
| `6826sg_ap` | yes | -- | -- |
| `6826sg2_v4_zhaoyue` | yes | yes | yes |
| `6826sg2_v4_easymesh` | -- | -- | -- |

The bare `sg`/`sg_v4`/`sg2_v4`/`easymesh` boards are eval boards with no user-facing GPIO peripherals defined.

### Per-Variant Unique Traits

**`6826sg`** — The original baseline. v3 clocks, GPIO 19 PCIe, no frills. Everything else derives from this concept.

**`6826sg_v4`** — Same as `sg` but with v4 clock tree and MDIO clock set to 800kHz. Still GPIO 19 for PCIe (unlike other v4 boards).

**`6826sg2_v4`** — Second-gen PCB. PCIe reset moved to GPIO 22, v4 clocks. Acts as the base for `zhaoyue` and `easymesh` derivatives.

**`6826sgsrb` / `6826sgsrb_v4`** — "System Reference Board" variants. These are the most product-ready: LEDs, reset button, and extra packages (`sf-led`, `curl`, `pciutils`, `libkmod`). The two are nearly identical in DTS content; `sgsrb_v4` just has a different compatible string for a minor board revision.

**`6826sg_ap`** — Access Point mode board. Uses **v3 clock tree** (no overrides) but GPIO 22 for PCIe. Uniquely enables USB gadget support and has `opencapwap` (CAPWAP managed AP protocol), `nvme-demo`, and `rm500u-cnv_demo` (5G modem) packages available. Uses `NOR_FIT` image format instead of the default.

**`6826sg2_v4_zhaoyue`** — OEM partner customization. The only board with **6 Ethernet ports**: adds xgmac4 (2.5G SGMII via YT PHY on GPIO 11) and xgmac5 (RGMII with a PHY on GPIO 12). Also omits the `calipower` WiFi calibration cell.

**`6826sg2_v4_easymesh`** — **Software-only** differentiation from `sg2_v4`. The DTS is identical (same compatible string). Adds the full EasyMesh/IEEE 1905 mesh stack: `kmod-1905_transport`, `kmod-agent`, `kmod-controller`, `luci-mod-easymesh`, `easymesh_ioctl`, `swconfig`, and crypto modules.

### Naming Pattern

`6826sg{generation}_{pcb_revision}_{specialization}`

- `sg` vs `sg2` = PCB generation (different PCIe reset GPIO routing)
- `v4` = v4 clock tree revision
- `srb` = System Reference Board (product-ready with LEDs/buttons/extra packages)
- `_ap` / `_zhaoyue` / `_easymesh` = role-specific or OEM software/hardware customizations
