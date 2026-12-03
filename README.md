# OCR for India's electoral rolls

India's electoral rolls are published as image-only PDFs. This repository holds an open pipeline
that reads them on an ordinary CPU, and the analysis that was run on one complete district.
Anyone can repeat the work in four steps.

1. **Download** the roll PDFs for a constituency from the Election Commission's public site.
2. **Read** them with the pipeline in [`ocr-algo/`](ocr-algo/): `node dist/cli.js run "<folder of PDFs>"`.
   It needs Node.js, Tesseract and Poppler, no GPU, no paid model and no network connection.
3. **Store** the output however you like. The pipeline writes one CSV per polling station with one
   row per elector card; load it into a spreadsheet, SQLite, a database or nothing at all.
4. **Analyse**: count. The scripts in [`analysis/`](analysis/) show the counts behind the paper
   (additions, deletions, duplicate identity numbers, consistency checks), and
   `analysis/data/gbn_stats.json` holds the booth-level results for Gautam Buddh Nagar.

Templates for Hindi (Uttar Pradesh), Marathi, Telugu and Gurmukhi rolls are in `ocr-algo/templates/`.

Electoral rolls contain personal data. Use the pipeline for aggregate analysis; do not publish
extracted rows. No elector-level data is in this repository, and the test page is synthetic.

Licence: MIT.
