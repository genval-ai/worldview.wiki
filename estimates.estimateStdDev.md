*Datatype Property*

# Standard Deviation

Standard deviation of the distribution. Optional but strongly recommended. Absent stdDev renders the distribution as a point. For a BetaEstimate on 0..1, the stdDev is bounded by sqrt(mean \* (1-mean)) (the variance of a Bernoulli with that mean); authors who exceed this bound should reconsider whether beta is the right family.

- **Domain:** [Distribution Estimate](estimates.~DistributionEstimate)
- **Range:** [Decimal](https://kanonak.org/core-xsd/1.3.0/decimal)

---

*Generated from worldview.genval.ai/estimates@1.0.0/estimateStdDev. Edit the package, not this page.*
