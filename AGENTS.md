# SDM845 SoC layer (draft)

Owns shared SDM845 resources only: CPU topology, GIC, timer, TLMM, UFS,
SMMU and clock/power register windows. Board wiring, firmware and policy
belong in the device repository.

Every value carries a source comment: `[LOCAL]` measured on the enchilada,
`[PORT]` a same-SoC community port, or a document reference.
