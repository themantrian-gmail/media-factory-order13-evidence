# Pipeline 6 — Order 13: Final Evidence & Diff Review

Status: evidence complete, awaiting owner review. No existing files edited. No Production deploy. Proposed diffs NOT applied.

## 1. The new video (actual MP4)

- File: evidence/pipeline6-order13-new-render.mp4
- New job ID: 6e551214-2a7d-48d3-acc4-9c96ef80fcd5
- New asset ID: 78e0699a-2849-4804-aaa1-a6ffef256540
- Project (canonical, reused): fc50dc53-2892-4432-aac2-6322470229ac
- File size: 2,369,105 bytes
- SHA-256: 1f8dc7c952eeff51efc62333f01bdea9015de8a6e4e01196eb69cde56b38ccfa
- Duration: 31.5s (7 scenes x 4.5s), 1080x1920, 24 fps, H.264 + AAC
- FFprobe: see evidence/pipeline6-order13-ffprobe.txt
- Full FFmpeg decode: exit 0, no errors
- Availability: LOCAL DEVELOPMENT ONLY (local D1/R2). NOT deployed to preview storage or Production.

Baseline (untouched):
- Job: 01d81095-d317-487f-9190-a272b41d3522, asset a69ca41f-a9b4-4d7b-b65d-e430e808d4c7
- SHA-256: c716b3679d5576a6a5b4750c3d49beb31224f683ae14f491caa50993daf5c77

## 2. Visual evidence (contact sheet)

- File: evidence/pipeline6-order13-contact-sheet.png (labeled, 13 frames)
- Overview: evidence/pipeline6-order13-contact-sheet-overview.png (16 frames @ 2s)
- No tofu boxes detected by OCR on 16 frames.

## 3. Accidental duplicate project

- Project ID: d5a65b3c-714d-422c-aee1-31e51efea7f5 (local D1/R2 only)
- Owner: dev:Mantrian Global, Name: Solar Energy Repair Test
- Jobs: 2 (1 failed, 1 ready), Assets: 78
- Why created: accidental duplicate during local dev before canonical import.
- Effect on canonical: NONE.

## 4. Proposed diffs (NOT applied)

A. render-agent/render_worker.py — glyph validation (patch in evidence/)
B. lib/routes-presentation.js — sanitizer hooks (patch in evidence/)

## 5. Preservation audit

- No existing files edited. Baseline MP4 untouched. No Production deploy. No credential changes.

## 6. Final status

Implemented & verified: 5 quality modules, corrected solar package, new render, FFprobe + decode pass, OCR, contact sheet, duplicate documented, proposed diffs.
Implemented but not deployed: MP4 + contact sheet in local evidence/ only.
Proposed but not authorized: both diffs.
Not tested: real Android device, independent human visual review, baseline re-decode.
Awaiting owner review: diff approval, visual acceptance, duplicate decision.
Pipeline 6 is NOT marked production-ready.