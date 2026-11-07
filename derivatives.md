# Derivatives Ontology

Option (and later, other derivative) instrument types layered on the finance Security schema. The OptionContract is identified the OCC-universal way - underlying + right + strike + expiration (+ multiplier) - with NO broker-specific contract id, because those five fields plus the underlying ticker are all any execution venue needs (IBKR's DES import takes exactly DES,\<underlying\>,OPT,\<route\>,\<YYYYMMDD\>,\<strike\>,\<Call\|Put\>,\<multiplier\>,, ). This is the schema that lets a no-margin sleeve (IRA / Roth) express a fund's short leg as a long put: the thesis horizon picks the expiration, a price cone picks the strike, delta-equivalent sizing picks the quantity. Schema only - OptionContract INSTANCES are minted on demand by the expression that needs them and are NOT added to the securities baseline (chains churn daily; minting per-contract instances there would pollute the stable instrument inventory).

- [Call](derivatives.right-call) — Right to BUY the underlying at the strike. Long calls express upside / leveraged-long views.
- [contract multiplier](derivatives.contractMultiplier) — Shares of the underlying per contract - 100 for standard US equity / ETF options. Default 100; state explicitly for non-standard (mini, or…
- [expiration date](derivatives.expirationDate) — Contract expiration as an ISO date (yyyy-mm-dd). For IBKR's DES row the same date is formatted YYYYMMDD. Must be an actually-listed expiration - snap a desired…
- [Option Contract](derivatives.~OptionContract) — A listed option on an underlying Security. Subclass of fin.Security so an OptionContract is substitutable anywhere a Security is referenced (e.g. a Holding's…
- [option right](derivatives.optionRight) — Call or Put. References an OptionRight instance.
- [Option Right](derivatives.~OptionRight) — Closed enumeration - the two option rights.
- [Put](derivatives.right-put) — Right to SELL the underlying at the strike. Long puts express downside views - the no-margin (IRA / Roth) substitute for a short leg.
- [strike price](derivatives.strikePrice) — Strike price in the underlying's quote currency.
- [underlying security](derivatives.underlyingSecurity) — The Security the option is written on (e.g. sec.tlt); its price drives the option's value. Every OptionContract has exactly one underlying.

---

*Generated from worldview.genval.ai/derivatives@1.0.0. Edit the package, not this page.*
