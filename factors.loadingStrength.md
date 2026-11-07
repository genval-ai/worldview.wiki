*Object Property*

# loading strength

Distributional strength of this driver's loading on the thesis. Embedded as { estimateMean ..., estimateStdDev ... }. Mean in \[0, 1\]: 0 = this driver does not drive the thesis, 1 = the thesis IS this driver. StdDev expresses confidence in the mapping. Range is est.BetaEstimate - the beta family is the natural fit for a bounded \[0, 1\] loading, and the concrete range lets typed look band expressions read betaAlpha / betaBeta statically; the implicit-embedded-type rule means \`type:\` is omitted on the embed.

- **Domain:** [Driver Loading](factors.~DriverLoading)
- **Range:** [Beta Estimate](estimates.~BetaEstimate)

---

*Generated from worldview.genval.ai/factors@1.0.0/loadingStrength. Edit the package, not this page.*
