# VocabQuest

A lightweight English vocabulary learning app for Arabic-speaking students. VocabQuest runs entirely in the browser and stores learning progress in local storage; it has no backend.

## Requirements

- Node.js 20 or newer
- npm

## Run locally

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite. Add `?demo=1` to preview a sample dashboard with seeded progress, XP, streaks, and badges. Demo progress is not written to the saved learning record.

## Checks

```powershell
npm test
npm run build
```

## Vocabulary source

`src/data/vocabulary.json` contains 442 unique words, expressions, and idioms with their Arabic meanings from **All words and idioms of grade 3 first term by Mr Emad.docx**. Each entry includes its source unit in `units` (Units 1–6). Entries that the paired-unit source layout does not distinguish remain shared between those two units. The source document is not bundled with the project. Repeated entries are included once. The document does not provide English definitions or example sentences for every entry; vocabulary activities use the Arabic meaning as the clue, while Sentence Ordering uses a separate set of short original practice sentences.

See [EXTRACTION_REPORT.md](./EXTRACTION_REPORT.md) for the imported section counts. To update the library, replace the JSON data while preserving each entry's `id`, `word`, `arabic`, and `category` fields.

## Feature checklist

- [x] Dashboard progress, daily goal, missions, word of the day, and badges
- [x] Flashcards with selectable English pronunciation voice, favorites, difficulty, and learned status
- [x] Searchable, filterable, paginated vocabulary library
- [x] Eight practice activities, including Word Scramble, crossword clues, sentence ordering, and a WE-backed memory game
- [x] English sentence examples on vocabulary flashcards and word-focused practice prompts
- [x] Unit-based vocabulary browsing and practice
- [x] Automatic review queue and two-correct-answers-in-a-row removal
- [x] XP, levels, streaks, daily missions, and badge unlocks
- [x] English/Arabic UI toggle, RTL layout, light/dark theme, and adjustable font size
- [x] Responsive mobile navigation and keyboard-operable controls
- [x] Local progress persistence, reset confirmation, and corrupted-data recovery
- [x] Demo mode and suggested-content labels
- [x] Unit tests and production build pass
