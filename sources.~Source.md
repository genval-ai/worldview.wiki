*Class*

# Source

Abstract base for a typed publisher of cited material. Never instantiated directly - authors instantiate one of the concrete Source subclasses below (Tier1WireSource, MajorNewspaperSource, OfficialReleaseSource, etc.). Carries the properties every source shares: display name, homepage URL, primariness + independence quality classifications, and distributional trust + reach estimates. The concrete subclass identifies the publishing category (wire service, newspaper, official release, ...) without needing a separate sourceType enumeration property.

- **Display Label:** [Source Name](sources.sourceName)
- **Display Summary:** [Source Homepage](sources.sourceHomepage)

---

*Generated from worldview.genval.ai/sources@1.10.0/Source. Edit the package, not this page.*
