# Thesis Horizon Ontology

The time dimension of a worldview thesis: how long until the thesis resolves (confirms or invalidates), expressed as a distributional duration. A thesis carries WHAT we believe (thesisStatement), HOW confident we are (confidence), WHICH forces drive it (hasDriverLoading), and WHEN it plays out (thesisHorizon). The horizon is the missing anchor that a static confidence cannot supply - confidence is P(thesis is true), horizon is when it resolves, and the two are independent. Downstream the horizon picks an option expiration (expiry \>= horizon + theta buffer) while a separate price cone - the underlying's volatility widening with sqrt(time), drifted by conviction - picks the strike. This package defines only the schema (one property); the horizon VALUES are authored on each thesis in the snapshot, the same way driver loadings are. Mirrors the factors (schema) / drivers (instances) split, except a horizon is a single distributional value per thesis rather than a reified list, so no wrapper class is needed - the range is the existing est.DistributionEstimate.

- [thesis horizon](horizons.thesisHorizon) — The expected duration, in MONTHS measured from the snapshot's observedAt, until this thesis resolves - either confirms (the structural call is realized) or…

---

*Generated from worldview.genval.ai/horizons@1.0.0. Edit the package, not this page.*
