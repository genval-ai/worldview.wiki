*Class*

# Evidence

Abstract base for any typed claim that supports or weakens a thesis. Never instantiated directly - authors instantiate one of the typed subclasses (PolicyEvidence, GeopoliticalEvidence, OfficialStatementEvidence, EconomicDataEvidence in this package; finance-specific subclasses in worldview.genval.ai/finance; future climate-specific subclasses in a climate package). Picking the most specific subclass is what lets future query tooling slice "show me all AnalystEvidence about gold targets in Q1" or "show me all GeopoliticalEvidence involving Iran in 2026".

<!-- LookRenderer.Details: no properties -->

---

*Generated from worldview.genval.ai/core@2.1.0/Evidence. Edit the package, not this page.*
