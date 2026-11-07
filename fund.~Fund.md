*Class*

# Fund

Sentinel class for a point-in-time target portfolio - a single named basket of securities with signed target weights, synthesised from an Alignment and the WorldviewSnapshot it was derived against. One Fund instance per package version (the genval-worldview-fund identity); each reweight emits a new immutable version, so the sequence of versions IS the rebalance history. Carries fundObservedAt, derivedFromSnapshot, derivedFromAlignment, a weightingMethod tag, the grossExposure / netExposure / cashWeight summary, a fundNarrative, and an ordered hasHolding list. The Fund is the security-level target book, account-agnostic - shorts stay shorts.

<!-- LookRenderer.Details: no properties -->

---

*Generated from worldview.genval.ai/fund@1.0.0/Fund. Edit the package, not this page.*
