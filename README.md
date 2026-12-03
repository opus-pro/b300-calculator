# B300 Calculator

A buy-vs-lease calculator for NVIDIA HGX B300 GPU nodes. It works out the real cost per GPU-hour of owning B300 hardware (hardware, deployment, sales tax, operations, financing and resale value) and compares it with 1-, 2- and 3-year reserved lease rates.

**Live site:** https://opus-pro.github.io/b300-calculator/

- Every input is editable, and every number updates as you change it.
- Lease benchmarks come from public provider listings (October 2026). Each one links to its source.
- Resale-value defaults are estimates based on the H100 / A100 pattern. Check them against a reseller quote before you rely on them.

It is a single static `index.html` with no build step and no tracking.
