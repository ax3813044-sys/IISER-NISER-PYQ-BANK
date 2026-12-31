# IAT 2024–2025 transcription verification

Verification performed against the uploaded ExamGOAL PDFs on 2026-12-31.

## Structural checks
- IAT 2024: 60 question blocks found in the Markdown transcription; the source PDF states 60 questions.
- IAT 2025: 60 question blocks found in the Markdown transcription; the source PDF states 60 questions.
- Subject split in both papers: 15 Biology, 15 Chemistry, 15 Mathematics, 15 Physics.

## Answer-key checks
- IAT 2024: all 60 Markdown [ANS] entries match the answer key printed on source PDF page 25.
- IAT 2025: 59 answer entries are letter-valued and match the source key; question 60 is not assigned a letter because the source key says "Scan QR". It must remain unscored/unkeyed unless an authoritative answer is obtained.

## Important limitations — not yet executable
The Markdown transcriptions are not fully visually verified. The source PDFs contain diagrams, chemical structures, plots, equations, and option artwork as page images. The existing Markdown has several questions whose visual content/options are blank or marked for visual checking. Those must be restored as image assets or transcribed from the page images before a reliable CBT can be generated.

The existing 2026 .newt export is a ZIP archive containing a versioned encrypted question-data payload (testData_*.json.enc) and page-image assets. The encryption/container details are not documented in the repository. A Markdown file or a ZIP renamed to .newt is not a valid substitute.

## Current status
- Answer-key consistency: verified (with the IAT 2025 Q60 QR-only exception).
- Question count and section count: verified.
- Diagram/option completeness: not verified.
- NewtCBT executable package export: not created.
