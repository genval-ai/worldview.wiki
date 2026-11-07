*Term Structure Indicator*

# VIX9D / VIX (front term structure)

Ratio of 9-day VIX to 30-day VIX. Below 1.0 indicates contango (calm), above 1.0 indicates backwardation (stress forming).

- **Has Band:**
  - **Upper Bound:** 0.92
  - **Contributes Vote:**
    - **Votes For:** [Quiet / contango](regimes.quiet-contango)
    - **Vote Weight:** 2
  - **Lower Bound:** 0.92
  - **Upper Bound:** 0.98
  - **Contributes Vote:**
    - **Votes For:** [Quiet / contango](regimes.quiet-contango)
    - **Vote Weight:** 1
    - **Votes For:** [Bull trending](regimes.bull-trending)
    - **Vote Weight:** 1
  - **Lower Bound:** 0.98
  - **Upper Bound:** 1.02
  - **Contributes Vote:**
    - **Votes For:** [Bull trending](regimes.bull-trending)
    - **Vote Weight:** 1
    - **Votes For:** [Choppy / range](regimes.choppy-range)
    - **Vote Weight:** 1
  - **Lower Bound:** 1.02
  - **Upper Bound:** 1.08
  - **Contributes Vote:**
    - **Votes For:** [Vol expansion](regimes.vol-expansion)
    - **Vote Weight:** 2
  - **Lower Bound:** 1.08
  - **Contributes Vote:**
    - **Votes For:** [Crisis](regimes.crisis)
    - **Vote Weight:** 3

---

*Generated from worldview.genval.ai/indicators@2.0.0/vix9d-vix-ratio. Edit the package, not this page.*
