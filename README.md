# UniXNU SDM845 support (draft)

Shared Qualcomm SDM845 support for UniXNU: CPU topology, GIC, timer, TLMM,
UFS host/PHY, apps SMMU, the GPUCC power domains, the Adreno SMMU and the
GPU/GMU nodes (windows, interrupts, power and IOMMU references).

**Draft.** The upstream catalog has no SDM845 SoC repository yet; this
directory is the local `feeds.toml` source for `UniXNU-enchilada-fmt2`.
It carries the measured register map from the enchilada format-1 port.

| Path | Contents |
| --- | --- |
| `soc.toml` | SoC profile and component selection |
| `configs/sdm845.config` | Kernel configuration fragment |
| `dts/sdm845.dtsi` | Shared hardware resources |
| `patches/xnu/series` | Ordered SoC patches |
