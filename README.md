# Nederlands A1 + A2 Pro

**Version 1.2 · December 2026**

A free interactive platform for studying Dutch at A1 and A2. Start by choosing a level, then study grammar, vocabulary, everyday phrases, and practice activities in a separate course page.

[Open the live demo](https://hatemkobicy.github.io/nederlands-a2-pro/)

## What's new in version 1.2

- Added Arabic and English language selection on the welcome screen.
- Added a resume button that returns to the last saved course and lesson.
- Kept the main section navigation visible while scrolling and made grammar display controls collapsible on small screens.
- Added eight A1 listening dialogues with audio and transcripts that learners can reveal after listening.
- Added a clickable audio table for Dutch numbers from 0 to 20.
- Added five A1 sentence word-order exercises; answers and scores are saved with A1 progress.
- Clarified the A1 use of `bestellen` (“to order”) and the basic order of the subject, verb, time, and place.

## Courses

### A1 — Beginner Dutch

The A1 course follows the eight subject areas in the supplied *TaalCompleet A1* book. It includes:

- 16 lessons across eight themes, with examples and source page references.
- 64 vocabulary words and 26 everyday phrases.
- Eight short dialogues with Dutch audio and revealable translations.
- A spoken number table from 0 to 20.
- Eight multiple-choice questions and five sentence-building exercises.
- Present-tense examples with regular verbs only. The A1 course has no past-tense lessons or irregular-verb section.

### A2 — Continuing Dutch

The existing A2 course includes:

- 47 grammar lessons across eight everyday themes.
- 184 vocabulary words with example sentences and translations.
- A reference of 118 irregular verbs, including past forms and perfect-tense auxiliaries.
- Eight theme exams covering listening, reading, grammar, writing, and vocabulary.
- 94 lesson quiz questions with immediate feedback.

## Study tools

- Arabic interface with Dutch and English support, or English interface with Dutch; the page switches between RTL and LTR layouts.
- Dutch text-to-speech pronunciation using the browser's Web Speech API.
- Search across lessons, vocabulary, phrases, and A2 irregular verbs.
- Vocabulary sorting, theme filters, and self-test mode.
- Five color palettes, dark mode, and adjustable font size.
- Separate saved progress for A1 and A2, including lesson, answers, and learned items.
- Responsive layout with a compact mobile navigation bar.
- Optional live visitor counter powered by Firebase Realtime Database.

## Run locally

1. Keep `index.html` and `a1-content.js` in the same folder.
2. Open `index.html` in a modern browser. No build step or local server is required.

The page uses the Tailwind CSS CDN and browser speech voices, so an internet connection and Dutch voice support may be needed for all features. Course progress is saved in the browser's local storage.

## Deploy on GitHub Pages

1. Push `index.html`, `a1-content.js`, and `README.md` to the repository.
2. In GitHub, open **Settings → Pages**.
3. Choose the `main` branch and the root folder, then save.
4. Open the published Pages URL after deployment completes.

## Project files

```text
├── index.html      # Application, A2 curriculum, interface, and course logic
├── a1-content.js   # A1 lessons, vocabulary, dialogues, and practice content
└── README.md       # Project overview and version notes
```

## Technologies

- HTML5 and CSS3
- Tailwind CSS via CDN
- Vanilla JavaScript
- Web Speech API for Dutch pronunciation
- Web Storage API for saved progress
- Firebase Realtime Database for visitor statistics

## Author

Created by **Hatem Kobicy**.

Feedback and suggestions are welcome.
