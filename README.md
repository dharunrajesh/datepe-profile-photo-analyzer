# DatePe Profile Photo Analyzer

A lightweight, browser-only profile photo quality checker. Open `index.html` in a current browser and choose one JPG, PNG, or WebP image up to 12 MB. The selected image is previewed and analyzed locally; the app does not upload it to a server.

## What the result means

The score combines five equal-weight pixel signals: light and exposure, local edge detail as a sharpness proxy, grayscale contrast, average color saturation, and image aspect ratio. It produces a 1–10 photo-quality score, a technical suitability suggestion, the strongest and weakest measured signals, and practical retake advice.

This is not an attractiveness or identity score. The app does not detect faces or assess expression, background context, authenticity, recency, or safety. A person should review those aspects themselves.

## Run locally

Open `index.html` directly in a browser. No build step, package install, account, backend, or API key is required.

## Project files

- `index.html` — the complete app.
- `submission/Sample-Report.pdf` — a one-page sample result for the local portrait; the image itself is not included.
- `submission/sample-report.html` — the editable source for the sample report.
- `submission/write-up-prompts.md` — prompts for the candidate to answer in their own words. It is not the final write-up.

## Deployment

The app is static and can be hosted with GitHub Pages or any static web host. Keep personal sample photos out of a public repository.
