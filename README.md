# Nederlands A1 + A2 Pro

**Version 1.6 · December 2026**

A free interactive platform for studying Dutch at A1 and A2. Start by choosing a level, then study grammar, vocabulary, everyday phrases, and practice activities in a separate course page.

[Open the live demo](https://hatemkobicy.github.io/nederlands-a2-pro/)

## What's new in version 1.6

- Mobile polish after a full responsive audit (320–1024px): the appearance panel now stays on-screen in both RTL and LTR, tap targets are at least 40px in the main content, and inputs use 16px text to prevent iOS focus zoom.
- Added creator credit (Hatem Kobicy), email, and a WhatsApp contact button for error reports and suggestions on the level-choice screen and in the footer on every page.

## What's new in version 1.5

- Strengthened A1 to match A2: vocabulary doubled from 64 to 128 words (16 per theme), every word now has a real example sentence, daily phrases grew from 26 to 40, and word-order practice from 5 to 12 sentences with varied subjects.
- A1 now has one exam per theme (8 exams x 6 questions, 48 total) with a theme selector, best scores, and pass tracking in overall progress, mirroring the A2 exams. Fixed a duplicated vocabulary word and made lesson titles consistently Dutch.

## What's new in version 1.4

- Added a spaced-repetition review section (🔁 المراجعة / Review) covering vocabulary plus A2 irregular verbs or A1 daily phrases. Cards are graded Again / Hard / Good / Easy and rescheduled with growing intervals (10 minutes, 1, 3, 7, 16, then 35 days), with due counts, mastered totals, and a day streak. Marking an item as learned also schedules its first review for tomorrow.

## What's new in version 1.3

- Multiple-choice options are shuffled on every visit and retry, so the correct answer is no longer always in the same place.
- Overall progress now combines grammar, vocabulary, irregular verbs or daily phrases, and passed exams.
- Resetting all progress also clears the A1 word-order answers.
- Appearance controls (font size, colour palette, dark mode) moved behind one ⚙️ button to keep the header focused on learning.
- Switching between A1 and A2 now happens in place without a page reload.
- Shareable deep links to a level, section, lesson, or exam, for example `?level=A1#/A1/grammar/A1.3`, plus a copy-link button on every lesson.
- Added a page description, social preview text, and a site icon.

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
