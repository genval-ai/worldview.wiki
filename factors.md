# Macro Factor Ontology

The ontology for macro drivers and how worldview theses load onto them. Defines the Driver class (a persistent latent force), the reified DriverLoading (a thesis's distributional loading on a driver), and the hasDriverLoading / loadingDriver / loadingStrength / loadingRationale properties. The concrete Driver INSTANCES live in the separate worldview.genval.ai/drivers package, so the driver set can be version-bumped (drivers added) without touching this stable schema - the same split as finance (schema) versus securities (instances).

- [Driver](factors.~Driver) — A persistent underlying force that drives macro and market outcomes - e.g. inflation/debasement, the rate path, geopolitical conflict. Drivers are structural…
- [Driver Loading](factors.~DriverLoading) — One reified thesis-to-driver edge: how strongly, and how confidently, a given Driver drives a WorldviewThesis. Embedded as a list entry of hasDriverLoading.…
- [has driver loading](factors.hasDriverLoading) — Links a WorldviewThesis to the Drivers it expresses, each as a reified DriverLoading carrying a distributional strength. Authored as a list at thesis formation…
- [loading driver](factors.loadingDriver) — The Driver this loading is about. References a Driver instance from worldview.genval.ai/drivers.
- [loading rationale](factors.loadingRationale) — Markdown prose explaining why this driver drives the thesis and the chosen mean / width. Supports embedded \[<!-- -->\[reference\]\] placeholders.
- [loading strength](factors.loadingStrength) — Distributional strength of this driver's loading on the thesis. Embedded as { estimateMean ..., estimateStdDev ... }. Mean in \[0, 1\]: 0 = this driver does not…

---

*Generated from worldview.genval.ai/factors@1.0.0. Edit the package, not this page.*
