# Canonical data model

## Proposed record

```json
{
  "id": "stable-internal-id",
  "headword": "кітап",
  "language": "kk",
  "translations": {
    "en": ["book"],
    "my": ["စာအုပ်"],
    "ru": ["книга"]
  },
  "senses": [
    {
      "sense_id": "sense-1",
      "gloss": "a written or printed work",
      "context": "general"
    }
  ],
  "part_of_speech": "noun",
  "categories": ["education", "objects"],
  "example": {
    "kk": "Мен кітап оқып отырмын.",
    "translations": {
      "en": "I am reading a book.",
      "my": "ကျွန်တော် စာအုပ်ဖတ်နေတယ်။",
      "ru": "Я читаю книгу."
    }
  },
  "media": {
    "image": null,
    "audio": null
  },
  "provenance": {
    "source": "curated",
    "source_record_id": null,
    "notes": ""
  },
  "review_status": "draft",
  "created_at": "YYYY-MM-DD",
  "updated_at": "YYYY-MM-DD",
  "record_version": 1
}
```

## Field guidance

- `id`: permanent ID. Do not change when translations or examples are edited.
- `headword`: canonical Kazakh Cyrillic form.
- `translations`: independently editable language-keyed values.
- `senses`: multiple meanings/context labels where needed.
- `part_of_speech`: grammatical category.
- `categories`: one or more controlled topic labels.
- `example`: Kazakh example and optional translations.
- `media`: optional image/audio references, added later.
- `provenance`: where the record came from and notes.
- `review_status`: `draft`, `checked`, `verified`, `needs_review`.
- `record_version`: increment when the record changes materially.

## Current AlgoApp mapping

| Canonical field | AlgoApp field |
|---|---|
| `id` | `knol_id` (external stable ID) |
| `headword` | `Kazakh` |
| `translations.en` | `English` |
| `translations.my` | `Burmese` |
| `translations.ru` | `Russian` |
| `categories` | `Category` |
| `part_of_speech` | `Part of speech` |
| `example.kk` | `Example` |

The AlgoApp deck is a prototype publishing destination, not the canonical database.
