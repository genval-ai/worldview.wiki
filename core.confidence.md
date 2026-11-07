*Object Property*

# Confidence

Distributional estimate of the author's conviction in the thesis. Embedded shorthand - { estimateMean: 0.82, estimateStdDev: 0.04, betaAlpha: 39.4, betaBeta: 8.64 } - is the common case; the implicit-embedded-type rule means \`type:\` is omitted on the embed. Mean MUST be in 0.0-1.0. estimateStdDev MAY be omitted, in which case renderers treat the confidence as a point and draw a vertical tick at the mean (the prior 1.x visual behavior). The range is est.BetaEstimate because the beta family is the natural choice for bounded 0..1 beliefs, and the concrete range lets typed look band expressions read betaAlpha / betaBeta statically. The Bayesian frame for beta is that alpha (estimateValue derived from mean) corresponds to "supporting evidence weight" and beta to "weakening evidence weight"; thus a Beta(33, 7) confidence (mean 0.825) reads as 33 supports vs 7 weakenings - much more information than a bare 0.825 scalar. Calibration scale (working heuristic, not a formal Brier target): 0.9-1.0 - thesis would survive any one of its invalidation conditions firing. 0.75-0.85 - high conviction; act on it; multiple independent supports. 0.5-0.7 - working hypothesis; size modestly. 0.3-0.45 - watching; one or two structural supports; invalidation in motion. 0.1-0.25 - mostly invalidated; consider retiring. 0.0 - should be \`status: invalidated\`, not active with low confidence.

- **Domain:** [Worldview Thesis](core.~WorldviewThesis)
- **Range:** [Beta Estimate](estimates.~BetaEstimate)

---

*Generated from worldview.genval.ai/core@2.1.0/confidence. Edit the package, not this page.*
