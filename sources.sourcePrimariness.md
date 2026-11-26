*Object Property*

# Source Primariness

Whether the source typically reports first-hand (primary), reports on another source's reporting (secondary), or aggregates multiple secondary sources (tertiary). A primary report of a Fed statement is a Federal Reserve press release; a secondary is Reuters reporting on it; a tertiary is a Yahoo Finance roundup citing several wires. Modeled as a property pointing at an enum (rather than as another layer of subclassing) because primariness is a quality attribute of the editorial process, orthogonal to publisher category.

- **Domain:** [Source](sources.~Source)
- **Range:** [Source Primariness](sources.~SourcePrimariness)

---

*Generated from worldview.genval.ai/sources@1.10.0/sourcePrimariness. Edit the package, not this page.*
