# iVoca hands-on test — 2026-12-06

## Verified in an isolated public browser session

- Kazakh is selectable as the learning language.
- Myanmar (Burmese) is selectable as the explanation language.
- Russian is selectable as the explanation language.
- Applied Kazakh → Burmese; the page remained accessible and reflected the pair.
- Switched to Kazakh → Russian; the page remained accessible and reflected the pair.

This verifies public UI language switching. It does not prove that custom vocabulary records persist across language-pair changes.

## Import form inspected

Page: https://ivoca.io/en/learn/kk/personal/new

Visible fields:
- Learning language
- Translation language
- Column separator
- Word list

Import methods:
- Paste a delimited list
- Upload CSV
- Search iVoca vocabulary

Separator options observed:
- Detect automatically
- Tab
- Comma
- Semicolon
- Pipe
- Spaced dash

Preview action: `Preview vocabulary`

The inspected page described a CSV limit of 2 MB, up to 1,000 rows and 200,000 characters. Supported column order:
`word, translation, image_url, definition, definition_translation, example, example_translation`

## Not yet verified

- Actual CSV preview and import
- Whether Kazakh → Burmese custom records remain available after switching to Russian
- Whether the same record stores multiple translation languages or whether data is pair-specific
- Whether review progress survives edits and language-pair changes
- JSON export/recovery behavior
- Android app and offline behavior

## Test file

`data/samples/ivoca-kazakh-burmese-import-test-20.csv`

Use this sample first. Inspect the preview carefully before committing the import.
