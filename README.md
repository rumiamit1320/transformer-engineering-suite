# Transformer Engineering Suite

Static application with three isolated workspaces: `visualizer.html` (3D transformer physics), `designer.html` (transformer design calculations) and `efficiency-optimizer.html` (loss, load-profile and lifecycle-cost analysis). `index.html` hosts navigation and the design handoffs. The original designer/visualizer `srcdoc` architecture is retained; the optimizer is loaded lazily as a same-origin iframe.

The Designer sends typed payloads to the parent. The parent authenticates messages by the exact iframe WindowProxy (the `srcdoc` frames can have opaque `null` origins), forwards the design to the Visualizer, or transfers rated power and calculated losses to the Efficiency Optimizer.

## Build and test

```sh
npm install
npm run build:assets
npx playwright install chromium
npm test
```

Serve the repository root over HTTP. The build copies Three.js, Chart.js and local fonts from pinned npm packages and compiles Tailwind locally. No runtime CDN is required.

The Design Studio includes a visible Model assumptions and limits panel. Outputs remain preliminary estimates, not type-test or compliance certification; correlate them with manufacturer data, current standards and project tests.


## Energy efficiency optimizer

The third workspace evaluates no-load, rated load and entered auxiliary losses against a 24-hour load profile; calculates efficiency at selected load fractions, annual loss energy/cost, optimum loss-balance loading and discounted lifecycle cost. Design Studio can transfer rating, P0 and Pk to the optimizer. The transformer class, load profile, tariff and economic assumptions remain user-confirmed inputs. The sensitivity table is a parametric loss trade-off only, not a geometry/material optimizer. Detailed thermal, harmonic, dielectric, short-circuit and standards-compliance validation remain outside this screening model.
