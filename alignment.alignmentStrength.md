*Object Property*

# alignment strength

Distributional strength of THIS security's alignment with the parent thesis. Embedded as { type est.BetaEstimate, estimateMean ..., estimateStdDev ... }. Mean in \[0, 1\] expressing "given the thesis fully plays out as stated, how strongly is this security positioned to participate." 1.0 = perfect expression; 0.5 = partial / indirect; 0.0 = no alignment. StdDev expresses the skill's confidence in this specific alignment judgment - narrower when multiple corroborating evidence mentions, wider when sector-only or skill-originated. Range is est.BetaEstimate - the beta family is the natural fit for a bounded \[0, 1\] estimate; the embed omits the redundant type per the implicit-embedded-type rule.

- **Domain:** [Aligned Security](alignment.~AlignedSecurity)
- **Range:** [Beta Estimate](estimates.~BetaEstimate)

---

*Generated from worldview.genval.ai/alignment@1.0.0/alignmentStrength. Edit the package, not this page.*
