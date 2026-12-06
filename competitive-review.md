# Competitive product review — initial desk research

This is a product teardown based on publicly described features and observed public UI, not source-code reverse engineering. Vendor claims should be validated hands-on.

## iVoca.io

Useful documented/observed features:
- Separate learning and explanation language selection.
- Kazakh and Burmese are both present in the language catalog.
- Public UI switching verified for Kazakh → Burmese and Kazakh → Russian.
- Topic vocabulary, review, personal vocabulary and CSV import are described.
- JSON personal-data export is described in public documentation.

Research links:
- https://ivoca.io/en/learn/kk
- https://ivoca.io/en/learn/my
- https://ivoca.io/en/learn/kk/personal/new
- https://ivoca.io/en/learn/my/personal

Critical unresolved question: does a custom Kazakh word keep all target-language translations in one reusable record, or does each language pair have a separate vocabulary list?

## Anki / AnkiDroid

Official manual: https://docs.ankiweb.net/importing/text-files.html

Useful capabilities:
- UTF-8 text imports with comma, semicolon or tab delimiters.
- Arbitrary note fields and field mapping.
- Duplicate detection and update-in-place behavior.
- Media references for images and audio.

Potential role: portable, flexible fallback if iVoca's multilingual custom-vocabulary model is insufficient.

## Quizlet

Official guides:
- https://help.quizlet.com/hc/en-us/articles/360029780752-Creating-flashcard-sets
- https://help.quizlet.com/hc/en-us/articles/360029977151-Creating-sets-by-importing-content

Useful capabilities:
- Term/definition sets, import from pasted or spreadsheet-like content, language settings and study modes.

Potential limitation: a basic term-definition set is less suitable as our canonical multilingual data model.

## Tobo

Public site: https://www.toboapp.com/

Keep it in the comparison set. A detailed teardown still requires hands-on testing of language switching, personal imports, exports, edit behavior and review progress.

## Decision

Test iVoca first, AnkiDroid second. Build a custom interface only for demonstrated gaps.
