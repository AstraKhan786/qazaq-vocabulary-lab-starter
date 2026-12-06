# Product requirements — v0.1

## Product idea

A portable Kazakh vocabulary system with a study interface that allows the learner to choose the explanation language independently of the learning language.

## Main user flow

1. Choose Kazakh as the language being learned.
2. Choose one explanation language: English, Burmese or Russian.
3. Study a Kazakh headword.
4. Reveal only the selected translation, plus part of speech and a useful Kazakh example.
5. Search, filter by category, mark progress and review.
6. Export or back up personal vocabulary in an open format.

## MVP requirements

- Vocabulary list and search
- Category/topic filters
- Learning-language selector (initially Kazakh)
- Explanation-language selector (English / Burmese / Russian)
- Flashcard front: Kazakh headword
- Flashcard back: selected translation, part of speech, concise example
- Add/edit record with duplicate warning
- Stable IDs and update-in-place behavior
- CSV and JSON import/export
- Import preview, validation and conflict report
- Basic spaced repetition
- Visible dataset version and backup/export action

## Out of scope for the first version

- Social feed and leaderboards
- Large AI tutor or chat system
- Video platform
- Subscription/payment system
- User marketplace
- Custom sync infrastructure before existing tools are tested

## Design principle

Translations are separate fields in one canonical record. Do not make separate duplicate cards for English, Burmese and Russian. The interface selects which translation field to display.
