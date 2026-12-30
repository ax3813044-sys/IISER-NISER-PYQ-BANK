# IISER IAT + NEST Previous-Year Question Bank

A year-wise source catalogue for IISER Aptitude Test (IAT) and NEST papers, plus dedicated folders for NewtCBT-exported test packages.

## Browse the paper catalogue

- **[IAT year-wise papers](IAT/README.md)** — known paper years: 2017–2019 and 2021–2026. 2020 is not listed as a paper year in the current archive indexes.
- **[NEST year-wise papers](NEST/README.md)** — official archive index lists 2008–2026.
- **[Source register](metadata/sources.csv)** and [machine-readable catalogue](metadata/papers.json).

## NewtCBT repository integration

- [NewtCBT import instructions](newtcbt/IMPORT.md)
- [NewtCBT package folders](newtcbt-bundles/)

**Important:** NewtCBT's External Sources feature indexes NewtCBT-compatible `.newt`, `.zip`, and `.newtbundle` packages. The year-wise catalogue links to source papers, but source PDFs and Markdown pages are not themselves launchable CBT tests. Each paper must be imported into NewtCBT, checked against its official key, and exported as a NewtCBT package before it appears as a test in External Sources.

## Folder layout

```text
IAT/<year>/source.md
NEST/<year>/source.md
metadata/sources.csv
metadata/papers.json
newtcbt/IMPORT.md
newtcbt-bundles/IAT/   # put exported .zip/.newt files here
newtcbt-bundles/NEST/  # put exported .zip/.newt files here
```

## Copyright and accuracy

The catalogue links to official or publicly accessible source records; it does not mirror third-party PDFs. Respect each publisher's terms. Always verify extracted questions, options, diagrams, answer order, and marking rules against the source before using a converted test.
