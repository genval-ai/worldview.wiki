*Object Property*

# weight estimate

Optional distributional target weight, embedded as a concrete DistributionEstimate subclass (typically a NormalEstimate for a signed weight). Used when the weighting method produces a distribution rather than a point estimate; point-weight funds omit it and rely on targetWeight. Range is the abstract DistributionEstimate so the embed must narrow per the embedded-type-must-narrow-range rule.

- **Domain:** [Holding](fund.~Holding)
- **Range:** [Distribution Estimate](estimates.~DistributionEstimate)

---

*Generated from worldview.genval.ai/fund@1.0.0/weightEstimate. Edit the package, not this page.*
