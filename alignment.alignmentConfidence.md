*Object Property*

# alignment confidence

Distributional confidence in the overall thesis-to-securities mapping. Embedded as { type est.BetaEstimate, estimateMean ..., estimateStdDev ... }. Independent of the source thesis's own confidence - this measures the alignment skill's certainty in its picks, not the analyst's certainty in the thesis. Range is est.BetaEstimate - the beta family is the natural fit for a bounded \[0, 1\] estimate; the embed omits the redundant type per the implicit-embedded-type rule.

- **Domain:** [Thesis Alignment](alignment.~ThesisAlignment)
- **Range:** [Beta Estimate](estimates.~BetaEstimate)

---

*Generated from worldview.genval.ai/alignment@1.0.0/alignmentConfidence. Edit the package, not this page.*
