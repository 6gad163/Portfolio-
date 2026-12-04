# MetricSnap — Screenshot Metric Editor

Precision client-side editor for updating analytics screenshot metrics at native `1080 × 2400` resolution with lossless PNG export.

## Features

- Live pixel-accurate canvas compositing for **Views**, **Likes**, **Comments**, **Shares**, and **Subscribers**
- **Edited**, **Split Compare**, and **Original** comparison modes
- **Fit View** and **100% Native** (`1080 × 2400 px`) zoom inspection
- Optional uppercase `K` / `M` suffix formatting
- Lossless `1080 × 2400` PNG export

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

- `npm run dev` — Start the Vite development server on port 3000
- `npm run build` — Build the production bundle into `dist/`
- `npm run preview` — Preview the production build locally
- `npm run lint` — Type-check with `tsc --noEmit`
- `npx tsx --test src/utils/screenshotMetrics.test.ts` — Run metric layout unit tests
