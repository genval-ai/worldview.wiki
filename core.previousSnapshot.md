*Object Property*

# Previous Snapshot

Optional explicit reference to the WorldviewSnapshot this snapshot succeeds. The conventional package version chain (1.0.0 -\> 1.0.1 -\> 1.0.2) implicitly carries succession order, but this property makes it machine-walkable without inferring from version numbers and handles non-linear cases (a forked experimental branch that diverges and rejoins, or a regime-shift major version bump that skips intermediate patches). Time-series transformations should prefer this property when present; fall back to semver order when absent. If absent for a package's first snapshot, that's correct (no predecessor).

- **Domain:** [Worldview Snapshot](core.~WorldviewSnapshot)
- **Range:** [Worldview Snapshot](core.~WorldviewSnapshot)

---

*Generated from worldview.genval.ai/core@2.1.0/previousSnapshot. Edit the package, not this page.*
