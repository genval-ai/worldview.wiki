*Object Property*

# Reach Estimate

Distributional estimate of the publisher's monthly audience reach in direct users (not including syndication and re-publication). Embed as \`{ type: est.LogNormalEstimate, estimateMean: ..., estimateStdDev: ... }\` - log-normal is natural for reach since audiences span orders of magnitude. Authored in actual user count - a renderer rendering the log-normal density does the log transform internally; authors think and write in the underlying unit. The stdDev expresses how much the underlying audience varies month-over-month and how confident the author is about the central tendency.

- **Domain:** [Source](sources.~Source)
- **Range:** [Distribution Estimate](estimates.~DistributionEstimate)

---

*Generated from worldview.genval.ai/sources@1.10.0/reachEstimate. Edit the package, not this page.*
