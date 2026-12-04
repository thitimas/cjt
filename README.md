# What's Missing? Career Journey Tracker (CJT)

Session page and static demo for the CUNY IT Conference talk
"What's Missing? Using AI to Connect Career Goals, Advising Notes and the Degree Map."

- `index.html`: the page the QR code opens (https://thitimas.github.io/cjt/)
- `demo/`: the Career Journey Tracker, exported as a static site that runs in the browser (https://thitimas.github.io/cjt/demo/). `?tour=1` on the caseload starts the guided tour.
- `.nojekyll`: lets GitHub Pages serve `demo/_next/`.

To rebuild `demo/`, from the `static-demo` branch of `career-journey-tracker`:

```bash
npx tsx src/demo/build-dataset.mts
DEMO_BASE_PATH=/cjt/demo npx next build
rsync -a --delete out/ ../cjt/demo/
```

All student data in this repository is fictional.
