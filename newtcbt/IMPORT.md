# NewtCBT External Sources — setup and package workflow

## What NewtCBT will display

NewtCBT's External tab is for public GitHub repositories containing NewtCBT-compatible **`.newt` / `.zip` test packages** and **`.newtbundle` playlists**. A plain PDF, CSV, JSON catalogue, or Markdown source page is not a launchable test. See [All Tests & Bundles docs](https://www.newtcbt.in/docs/tests-hub) and [NewtCBT changelog](https://www.newtcbt.in/changelog).

## Repository to connect

Public repository:
https://github.com/ax3813044-sys/IISER-NISER-PYQ-BANK

In NewtCBT:
1. Open **All Tests** (`/tests`).
2. Open the **External** tab (`/tests/external`).
3. Add/connect a public GitHub repository and select the folders you want to browse.
4. Use the folders `newtcbt-bundles/IAT` and `newtcbt-bundles/NEST` as the package locations.

## How each paper becomes a test

1. Open the year catalogue in `IAT/` or `NEST/` and open the source paper.
2. On NewtCBT, open [PDF to CBT](https://www.newtcbt.in/generate). Upload the question-paper PDF and its official answer key when available.
3. Generate the test. Review every extracted question, option, diagram, formula, answer, section, and marking rule against the source. Correct any extraction or key mismatch in Review Content / Pre-Test Setup.
4. Save the test, then use NewtCBT's own Share/Export workflow to download its test `.zip` or `.newt` package.
5. Upload that exported package to the matching folder:
   - `newtcbt-bundles/IAT/`
   - `newtcbt-bundles/NEST/`
6. Refresh the External tab. The exported test should then be available from the connected repository.

## Package status

The repository currently has the year-wise source catalogue and the correct NewtCBT folder structure. **It does not yet contain converted CBT packages.** The package folders contain instructions only until a test is generated and exported by NewtCBT. I cannot manufacture a valid NewtCBT package from a PDF without running its extraction/review/export workflow, and I will not fabricate questions or answers.

## Official NewtCBT references

- [All Tests & External GitHub repos](https://www.newtcbt.in/docs/tests-hub)
- [PDF to CBT generation and package import](https://www.newtcbt.in/docs/generating-tests)
- [Sharing tests and GitHub CDN links](https://www.newtcbt.in/docs/sharing-tests)
- [Changelog: External Sources](https://www.newtcbt.in/changelog)
