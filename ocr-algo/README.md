# ocr-algo — consensus OCR for Indian electoral rolls

The extraction pipeline described in *Making the Invisible Roll Visible* and in the Data & Policy
article *Public in law, unreadable in practice*. It reads image-only electoral-roll PDFs on a CPU,
with no paid model and no network call during recognition, and writes one row per elector card
with a confidence and uncertainty flags.

## What it does

1. **Render and classify** each page (cover, main roll, additions, deletions, modifications).
2. **Layout**: find the card grid from the printed borders (`src/image.ts`, `src/local.ts`), falling
   back to the state template only when detection fails.
3. **Field-specific recognition** with Tesseract (`src/tesseract.ts`, `src/local.ts`): the EPIC number
   at three scales with an alphanumeric whitelist and a character-level vote; names with the
   script-only model at 2×; age with a digit whitelist; gender and relation matched against closed
   vocabularies.
4. **Name consensus** (`src/consensus.ts`): a low-confidence token is repaired towards a trusted token
   only when the two differ by one edit of a kind the recogniser is known to make. A cross-document
   name memory (`src/name-memory.ts`) supplies trusted tokens seen in two or more PDFs.
5. **DELETED-stamp detection** from pixels (`stampFromPixels` in `src/local.ts`): finds cards printed
   struck through, which text recognition cannot see.
6. **Transliteration** to Roman (`src/translit.ts`, `src/translit/`): rules, a learned re-ranker and a
   lexicon; `data/translit/` holds the seed pairs, the trained model and the evaluation set.
7. **Flags and merge** (`src/validate.ts`, `src/merge.ts`, `src/csv.ts`): every card is kept and flagged,
   never dropped.

## Multilingual setup

Layout and labels are driven by one JSON template per state in `templates/` (see
`templates/README.md`): `default`, `uttar-pradesh` (Hindi), `maharashtra` (Marathi),
`andhra-pradesh` (Telugu), `goa`, `punjab` (Gurmukhi, with script conversion in
`src/translit/gurmukhi.ts`). A template names the Tesseract language models, the printed field
labels, the gender and relation vocabularies and the EPIC formats. Adding a state means adding a
template and a test page.

## Requirements

Node.js ≥ 20, Tesseract 5 with the language models you need (`hin`, `eng`, …), Poppler
(`pdftoppm`, `pdfinfo`).

```
npm ci
npm run build
npm test                                   # unit tests
node dist/cli.js ocr-eval                  # scores the synthetic test page in test/fixtures
node dist/cli.js translit-eval             # transliteration accuracy (add --rules-only / --no-lexicon)
node dist/cli.js run "<folder of roll PDFs>"   # local engine: no model, no network
```

Ablation switches (environment): `OCR_EPIC_VOTE=false`, `OCR_CONSENSUS=false`,
`OCR_NAME_LEXICON=false`, `OCR_NAME_MEMORY=false`. Clear `tmp/ocr-eval-cache` between runs.

## Test data and privacy

`test/fixtures/synthetic-page.json` and the PDF beside it are a **synthetic** roll page drawn by
`tools/make_synthetic_page.py`: invented names and EPIC numbers in the roll's layout. No real
elector's record is in this repository, and identifiers in the unit tests are invented. Electoral
rolls contain personal data; use the pipeline for aggregate analysis and do not publish extracted
rows.

## Known faults (measured in the paper)

On Uttar Pradesh rolls the first letter of some EPIC series is dropped and a following `0` read as
`O` (for example `ZYH0…` read as `YHO0…`), and house numbers of the form `B-nnn` are read as
`8-nnn`. The synthetic page reproduces both; they are in the crop and whitelist of those two passes.

## Licence

MIT. See `LICENSE`.
