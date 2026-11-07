*Object Property*

# Invalidation Condition

The structured machine-evaluable condition under which this thesis is invalidated. A \`Condition\` is a tagged-union expression tree (see Condition / ConditionForm below). When a rules engine evaluates the condition tree against current data and the engine returns \`satisfied\`, the thesis SHOULD be flagged for human review and a status flip to \`cp.invalidated\`. Partial / unsatisfied / unknown states are diagnostic inputs to thesis-confidence decisions but do not auto-mutate state.

- **Domain:** [Worldview Thesis](core.~WorldviewThesis)
- **Range:** [Condition](core.~Condition)

---

*Generated from worldview.genval.ai/core@2.1.0/invalidationCondition. Edit the package, not this page.*
