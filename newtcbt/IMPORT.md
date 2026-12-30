# NewtCBT import workflow

This repository includes a source index and a starter data manifest. It does **not** claim that the current files are already valid NewtCBT bundles.

1. In NewtCBT, open the import/external-source area and check its current supported schema and bundle requirements.
2. Keep the source PDF and its answer key together; record year, exam, language, subject, and provenance.
3. Convert questions only where the platform's import format is known. Preserve diagrams, mathematical notation, options, negative marking, and section rules.
4. Validate every imported question against the source PDF and official key. Do not assume a key's option order matches another version of the paper.
5. Package the validated test using NewtCBT's currently documented format and test it with a small sample before importing the full set.

See `manifest.example.json` for a platform-neutral metadata example. Replace it with the exact schema required by your NewtCBT instance before upload.
