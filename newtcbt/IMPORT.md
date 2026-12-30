# NewtCBT import workflow

NewtCBT's documented workflow supports test ZIP packages and GitHub External Sources. The External Sources feature lets you link a GitHub repository and organise ZIP packages in folders; NewtCBT can then pull available tests dynamically. See the [NewtCBT changelog](https://www.newtcbt.in/changelog) for the External Sources and bundle-import release notes.

## Recommended repository layout

Store each validated NewtCBT test ZIP in a predictable folder, for example:

```text
newtcbt-bundles/
  IAT/
    IAT-2024-English.zip
    IAT-2023-English.zip
  NEST/
    NEST-2025.zip
    NEST-2024.zip
```

## Workflow

1. Obtain the paper and answer key from the official exam portal or a clearly attributed public source.
2. In NewtCBT, use its PDF-to-CBT workflow to convert the question paper. Keep the answer-key PDF available for checking and correcting answers in Review Content.
3. Check every question, option, diagram, mathematical expression, section, and marking rule against the original paper and official key. Be especially careful with shuffled question/option order.
4. Export or download the completed test as a NewtCBT test ZIP using the platform's own export/share workflow.
5. Put that ZIP in the matching `newtcbt-bundles/<exam>/` folder in this repository.
6. In NewtCBT, open Dashboard → External Sources and add this public GitHub repository. Use the repository's folder structure to browse the test packages.

## Important status note

The current repository contains source indexes and setup documentation only. It does **not** yet contain converted NewtCBT ZIPs or verified question-by-question data. The example JSON file is metadata documentation, not an importable NewtCBT test.

See [NewtCBT changelog](https://www.newtcbt.in/changelog) and [Pre-Test Setup documentation](https://www.newtcbt.in/docs/pre-test-setup) for current platform features.
