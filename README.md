# UniXNU SDM845 support (draft)

Shared Qualcomm SDM845 support for UniXNU: CPU topology, GIC, timer, TLMM,
UFS host/PHY (interrupt, lane count and PHY binding from the live FDT), the
QUP v3 SE12 I2C bus that the board's touch controller sits on, apps SMMU, the
GPUCC power domains, the Adreno SMMU and the GPU/GMU nodes (windows,
interrupts, power and IOMMU references, plus the upstream GPU/GMU OPP tables
with raw RPMh levels).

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
