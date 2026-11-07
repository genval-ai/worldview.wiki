*Class*

# Holding

One security position within a Fund. Carries a signed targetWeight (fraction of NAV; negative = short), a holdingDirection (long / short / neutral), the dominant holdingRole inherited from the alignment, a servesThesis list naming every WorldviewThesis whose alignment contributed weight to this holding, and a holdingRationale. Authored as a top-level instance referenced from Fund.hasHolding so it is independently addressable. The optional weightEstimate carries a distributional weight when the weighting method produces one; point-weight funds omit it and rely on targetWeight.

- **Display Label:** [held security](fund.heldSecurity)
- **Diagram Tier:** card

---

*Generated from worldview.genval.ai/fund@1.0.0/Holding. Edit the package, not this page.*
