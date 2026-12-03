# RFQ line → catalog matching demo

A single-page, in-browser demo of matching messy RFQ lines (customer shorthand, OCR-damaged part numbers, cross-reference part numbers) to an industrial parts catalog. A match is auto-accepted only when it can be explained; everything else goes to a reviewer with the reason and the candidates.

- Synthetic data: 30-SKU catalog and a 30-line RFQ email. The numbers illustrate the method; they are not a benchmark.
- No build step and no dependencies. Open `index.html`, or serve it with GitHub Pages.

Live: https://ranjita-naik.github.io/rfq-matching-demo/
