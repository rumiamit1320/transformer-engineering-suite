# Transformer Engineering Suite

Static application with two iframe workspaces: `visualizer.html` (3D transformer physics) and `designer.html` (power-transformer design calculations). `index.html` hosts navigation and the handoff. The two-iframe architecture is retained; workspace HTML is fetched from the same origin and assigned to each iframe's `srcdoc`.

The Designer sends a typed payload to the parent. The parent checks sender and origin, forwards it to the Visualizer, and reports success only after the Visualizer acknowledges the applied design.

## Build and test

```sh
npm install
npm run build:assets
npx playwright install chromium
npm test
```

Serve the repository root over HTTP. The build copies Three.js, Chart.js and local fonts from pinned npm packages and compiles Tailwind locally. No runtime CDN is required.

The Design Studio includes a visible Model assumptions and limits panel. Outputs remain preliminary estimates, not type-test or compliance certification; correlate them with manufacturer data, current standards and project tests.
