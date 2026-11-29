# UniXNU SDM845 support (draft)

Shared Qualcomm SDM845 support for UniXNU: CPU topology, GIC, timer, TLMM,
UFS host/PHY (interrupt, lane count and PHY binding from the live FDT), the
QUP v3 SE12 I2C bus that the board's touch controller sits on, apps SMMU, the
GPUCC power domains, the Adreno SMMU, the GPU/GMU nodes (windows, interrupts,
power and IOMMU references, plus the upstream GPU/GMU OPP tables with raw RPMh
levels) and the display subsystem (MDP, DSI controller, DSI PHY, the 10 nm DSI
PLL and DISPCC).

`dts/sdm845.dtsi` cannot `#include` `dt-bindings`: the build's `dtc` include
path has no bindings tree, so symbolic clock, regulator and GDSC IDs stay
comments and the register values are written out directly.

**Draft.** The upstream catalog has no SDM845 SoC repository yet; this
directory is the local `feeds.toml` source for `UniXNU-enchilada-fmt2`.
It carries the measured register map from the enchilada format-1 port.

| Path | Contents |
| --- | --- |
| `soc.toml` | SoC profile and component selection |
| `configs/sdm845.config` | Kernel configuration fragment |
| `dts/sdm845.dtsi` | Shared hardware resources |
| `patches/xnu/series` | Ordered SoC patches |

## Nodes in `dts/sdm845.dtsi`

| Node | Window | Notes |
| --- | --- | --- |
| `intc` | `0x17a00000+0x10000`, `0x17a60000+0x100000` | GICv3 distributor and redistributor |
| `tlmm` | `0x03400000+0xc00000` | pinctrl, `#gpio-cells = <2>` |
| `gcc` | `0x00100000+0x1f0000` | clock and reset controller |
| `rsc` | `0x179c0000+0x40000` | `[PORT]`, to be reconciled against the boot command line |
| `ufshc` / `ufsphy` | `0x1d84000+0x2500` / `0x1d87000+0xda8` | SPI 109, two lanes, nine clocks, `core_reset` |
| `i2c12` | `0x0a90000+0x4000` | QUP v3 SE12, the touch controller's bus |
| `apps_smmu` | `0x15000000+0x80000` | SMMU-500 for the display and the rest of the SoC |
| `adreno_smmu` | `0x5040000+0x10000` | SMMU-v2, ten interrupts, stream IDs 0 and 5 |
| `gpucc` | `0x5090000+0x9000` | `#clock-cells`, `#reset-cells`, `#power-domain-cells` |
| `gmu` | `0x506a000+0x30000`, `0x0b280000+0x10000`, `0x0b480000+0x10000` | SPI 304/305, CX/GX power domains |
| `gpu` | `0x5000000+0x40000`, `0x509e000+0x10` | SPI 300, `kgsl_3d0_reg_memory` and `cx_mem` |
| `mdss` | `0xae00000+0x81d40`, `0xaeb0000+0x2008`, `0xaeac000+0xf0` | SPI 83, `apps_smmu` streams `0x880`/`0xc80` |
| `dsi0` / `dsi0_phy` / `dsi0_pll` | `0xae94000+0x400`, `0xae94400+0x7c0`, `0xae94a00+0x1e0` | DSI controller, PHY v3.0 and the 10 nm PLL |
| `dispcc` | `0xaf00000+0x10000` | display clock and reset controller |
| `gpu_opp_table` / `gmu_opp_table` | — | 710-257 MHz and 400/200 MHz at raw RPMh levels |

The GPU and GMU clocks are deliberately absent: the GPU clocks and power are
owned by the GMU firmware, and the board's `package/Sdm845Gcc.c` votes the six
GCC branches that the GPUCC `gmu_clk_src` parent depends on.
