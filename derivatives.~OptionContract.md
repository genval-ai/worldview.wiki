*Class*

# Option Contract

A listed option on an underlying Security. Subclass of fin.Security so an OptionContract is substitutable anywhere a Security is referenced (e.g. a Holding's heldSecurity) and inherits ticker / assetClass (set assetClass to "option"). Identified by underlyingSecurity + optionRight + strikePrice + expirationDate (+ contractMultiplier) - the OCC-universal identity, no broker contract id. Instances are minted ON DEMAND (e.g. the sleeve projection choosing a put to stand in for a short leg), NOT carried in the securities baseline. Naming convention for an instance: opt-\<underlying\>-\<yyyy\>-\<mm\>-\<dd\>-\<p\|c\>\<strike\>, e.g. opt-tlt-2026-07-17-p82.

- **Subclass Of:** [Security](finance.~Security)

---

*Generated from worldview.genval.ai/derivatives@1.0.0/OptionContract. Edit the package, not this page.*
