# Poker OCR Illumination Equalization — 2026-11-27

## Change
Added `equalize_for_ocr()` at the OCR preprocessing boundary in
`poker/tools/screen_operations.py` and called it at the start of
`prepareImage()`, before grayscale resize + binarize + tesserocr.

Mirrors the proven KZ pattern (`kz_ocr_nav_20261004.py:_equalize_for_ocr`,
cutoff=2 autocontrast) which already passed end-to-end on KZ (see
`kz-ocr-illumination-equalization-test-results-20261126.md`).

## Implementation
- Import: `from PIL import Image, ImageGrab, ImageOps`
- New function `equalize_for_ocr(img)`: `convert('L')` → `ImageOps.autocontrast(g,
  cutoff=2)` → `convert('RGB')`
- Fail-open: on any PIL/ImageOps exception, logs and returns the original
  image unchanged so OCR never breaks because of preprocessing.
- Wired into `prepareImage()`: `img_orig = equalize_for_ocr(img_orig)` before
  the grayscale/resize/binarize chain.

## Verification
- `python3 -m py_compile poker/tools/screen_operations.py` → COMPILE OK
- `equalize_for_ocr` tested standalone with PIL (tesserocr not installed in
  this env, but preprocessing path is pure PIL):
  - bright input → RGB preserved
  - dark/low-contrast input → RGB preserved (autocontrast stretches it)
  - grayscale input → RGB output
  - invalid (None) input → fail-open returns input unchanged, no crash

## Risk
Low. Fail-open guarantees the OCR pipeline behaves exactly as before if
equalization raises. No other callers of `prepareImage` exist outside the
OCR chain (`table_scraper.py` `ocr()` → `get_ocr_float()` → `get_ocr_number()`
→ `prepareImage()`).

## Status
Implemented + tested. Not committed / not pushed (STEP 5).
