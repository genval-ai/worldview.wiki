*Datatype Property*

# Indicator Value

The numeric reading. Units are carried by the Indicator instance, not the value - "4.42% 10y yield" stores \`4.42\` here and \`pct\` on the Indicator. Avoid stuffing units, qualifiers, or ranges into the value. For range readings, use evidenceStatement prose; v2 may add a structured range type.

- **Domain:** [Economic Data Evidence](core.~EconomicDataEvidence)
- **Range:** [Decimal](https://kanonak.org/core-xsd/1.3.0/decimal)

---

*Generated from worldview.genval.ai/core@2.1.0/indicatorValue. Edit the package, not this page.*
