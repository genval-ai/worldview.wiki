*Class*

# Alignment

Sentinel class for a complete alignment package. Exactly one Alignment instance per package version, named view (mirroring the snapshot sentinel convention). Carries the observedAt timestamp, a derivedFromSnapshot pointer identifying the exact WorldviewSnapshot version this alignment was built against, an alignmentNarrative summarizing the regime read, and a hasAlignment list linking to all ThesisAlignment instances in the package. Each package version is self-contained - alignment is freshly derived from the source snapshot every refresh, NOT carried forward from prior versions. Historical alignment lives in older package versions; current alignment reflects current evidence.

<!-- LookRenderer.Details: no properties -->

---

*Generated from worldview.genval.ai/alignment@1.0.0/Alignment. Edit the package, not this page.*
