*Object Property*

# Status Transition Evidence

Optional reference to the Evidence instance that triggered the most recent status transition (active -\> retired, or active -\> invalidated). Set when status changes; left absent on initial-active status. Time- series visualizations use this to annotate the timeline ("thesis invalidated by $evidence on $date") rather than parsing the invalidationCondition tree to figure out which condition fired. May be a list in v2 if multiple evidence trigger together; v1 single ref is the simpler case and covers most patterns.

- **Domain:** [Worldview Thesis](core.~WorldviewThesis)
- **Range:** [Evidence](core.~Evidence)

---

*Generated from worldview.genval.ai/core@2.1.0/statusTransitionEvidence. Edit the package, not this page.*
