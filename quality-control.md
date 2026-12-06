# Linguistic and structural quality control

## Before adding a batch

1. Normalize Unicode to NFC.
2. Trim leading/trailing whitespace.
3. Compare normalized headwords case-insensitively for exact duplicates.
4. Flag possible spelling variants and near-duplicates for human review.
5. Check Kazakh spelling and lexical form.
6. Check English, Burmese and Russian translations independently.
7. Confirm part of speech.
8. Check that the example is grammatical and natural Kazakh.
9. Check whether the headword has multiple senses that belong on one record.
10. Mark uncertain records `needs_review` rather than guessing.

## Duplicate policy

- Exact same headword: one record only.
- Multiple meanings of one headword: normally one record with multiple senses.
- Inflected forms: do not add as independent vocabulary unless there is a clear learning reason.
- Genuine derived lexemes: may be separate records if their lexical meaning/function is distinct.
- Homographs: flag for review; do not automatically merge or split.
- Stable record IDs are the primary identity. Headword matching is a safety check.

## Review statuses

- `draft`: generated or imported, not yet checked.
- `checked`: reviewed for spelling, translations and example by the project maintainer.
- `verified`: reviewed by a competent human language reviewer; record who/when in provenance notes.
- `needs_review`: uncertain meaning, translation, grammar or usage.

## Batch workflow

1. Retrieve the latest master snapshot.
2. Build the current normalized headword set.
3. Draft 30–60 records at a time.
4. Run duplicate and schema checks.
5. Review translations and examples.
6. Save approved records with stable IDs.
7. Append a changelog entry.
8. Export versioned JSON, CSV and Markdown.
9. Back up to Box.
10. Publish to study apps only after review.

A structural duplicate check does not certify linguistic accuracy.
