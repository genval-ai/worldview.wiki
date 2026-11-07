*Object Property*

# Citation Source

Typed reference to the publisher of the citation - the src.Source instance whose trust and reach estimates carry the publisher-level metadata. Use alongside \`citation\` (the specific URL) to address both who-published and what-specifically. Renderers use the citationSource's brandHue, trustEstimate, and reachEstimate to render source-aware visualizations: trust-weighted evidence card sizing, source-network graphs, echo-chamber detection, and per-source trajectory pages. Pinning citationSource to a versioned src.Source URI freezes the publisher's trust profile at the time of the snapshot - subsequent sources@N.x.y bumps that revise the trust estimate do not retroactively alter past evidence assessment.

- **Domain:** [Evidence](core.~Evidence)
- **Range:** [Source](sources.~Source)

---

*Generated from worldview.genval.ai/core@2.1.0/citationSource. Edit the package, not this page.*
