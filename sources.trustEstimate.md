*Object Property*

# Trust Estimate

Distributional estimate of how much the publisher's editorial process can be trusted to accurately convey the underlying facts it reports. Mean in 0..1. Embed as \`{ type: est.BetaEstimate, estimateMean: ..., estimateStdDev: ..., betaAlpha: ..., betaBeta: ... }\` - the embedded \`type:\` line narrows the abstract DistributionEstimate range to the BetaEstimate subclass per the embedded-type-must-narrow-range rule. The stdDev encodes how confident the publisher OF this worldview is about its own trust estimate - well-known wires deserve tight bounds, lesser-known specialty outlets or new entrants deserve wider ones. Calibration scale (working heuristic, not formal): 0.90-0.98 - tier-1 wire or primary official release, decades of audited editorial process. 0.80-0.90 - major newspaper / financial press with documented corrections process. 0.65-0.80 - business cable, aggregators, paywall-driven outlets with consistent track record but lighter editorial. 0.45-0.65 - trade press, regional outlets, single-author newsletters with mixed primary access. 0.25-0.45 - anonymous social, advocacy blogs, content farms.

- **Domain:** [Source](sources.~Source)
- **Range:** [Distribution Estimate](estimates.~DistributionEstimate)

---

*Generated from worldview.genval.ai/sources@1.10.0/trustEstimate. Edit the package, not this page.*
