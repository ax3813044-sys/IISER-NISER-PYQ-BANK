# IISER IAT + NEST Previous-Year Question Bank

A source-linked archive layout for IISER Aptitude Test (IAT) and NEST previous-year papers, answer keys and NewtCBT-ready practice sets.

## Contents

- `IAT/` — IISER Aptitude Test papers and answer keys, organised by year.
- `NEST/` — NEST papers and answer keys, organised by year.
- `metadata/` — source register and import manifest.
- `newtcbt/` — NewtCBT packaging notes and sample manifest.

## Important

This repository starts as an organised index and import scaffold. A year is marked **available** only after its paper/answer key has been verified from a public source and added. Do not treat a placeholder as an actual paper.

## Official starting points

- IISER Admissions: https://www.iiseradmission.in/
- NEST: https://www.nestexam.in/
- NEST previous-year question papers: https://www.nestexam.in/previous_year_question_papers.html

Use the official portal for the latest notices, papers and answer keys. Third-party mirrors should be clearly labelled and linked to their original source where possible.

## Folder convention

```text
IAT/
  2026/
    paper-source.md
    answer-key-source.md
  2025/
    ...
NEST/
  2026/
    paper-source.md
    answer-key-source.md
  2025/
    ...
metadata/
  sources.csv
  papers.json
newtcbt/
  IMPORT.md
  manifest.example.json
```

## NewtCBT

See [NewtCBT import notes](newtcbt/IMPORT.md). Import compatibility depends on the format accepted by your NewtCBT instance. Keep original PDFs alongside converted question data; conversion should be checked against the source paper before use.

## Copyright and attribution

Prefer official public downloads and links. Do not redistribute copyrighted PDFs unless the issuing body or licence permits redistribution. Where redistribution is not permitted, store metadata and source URLs instead of copying the file.
