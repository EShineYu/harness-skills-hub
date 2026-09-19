---
name: tesseract-ocr-document-processing
description: Use when designing, evaluating, debugging, or operating Tesseract OCR pipelines for scanned documents, layout-aware extraction, language data, and post-processing.
---

# Tesseract OCR Document Processing

1. Characterize source images, resolution, orientation, language, script, layout, noise, privacy constraints, and the exact fields to extract before tuning OCR.
2. Make preprocessing, page segmentation mode, language packs, whitelist/blacklist, confidence thresholds, and coordinate handling explicit and reproducible.
3. Preserve provenance from source image through OCR text, confidence, bounding boxes, normalization, and downstream records; keep sensitive documents out of logs and fixtures.
4. Evaluate with representative ground truth using character/word error rates and field-level precision/recall, including handwritten, multilingual, skewed, and low-quality cases where relevant.
5. Version language data and preprocessing, monitor drift and confidence distributions, and route low-confidence pages to human review or a safe retry path.

Do not treat OCR output as authoritative without validation, silently discard low-confidence text, or expose source documents through temporary files and debug logs.
