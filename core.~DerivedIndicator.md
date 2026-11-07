*Class*

# Derived Indicator

Abstract subclass of Indicator for indicators whose values are computed at evaluation time from another Indicator. Distinct from a base Indicator whose values come from a data feed. Concrete subclasses (currently MovingAverage; future RollingStdev, PercentChange, ZScore) capture the specific derivation logic. Embedded DerivedIndicator instances declare their concrete subclass via \`type:\` per the kanonak-protocol@1.1.0 embedded-type-must-narrow-range rule.

- **Subclass Of:** [Indicator](core.~Indicator)

---

*Generated from worldview.genval.ai/core@2.1.0/DerivedIndicator. Edit the package, not this page.*
