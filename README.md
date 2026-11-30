# Friday

A Claude skill for Kainos apprentices doing the BSc (Hons) Computing Systems at Ulster University.

Friday does two jobs. First, it takes your uni material (slides, PDFs, Blackboard, Google Drive, folders on your laptop) and turns it into linked Obsidian notes, with revision questions and flashcards already built in. Second, it helps with coursework. It reviews drafts against the rubric, edits your files and sets up new ones on your PC, OneDrive or Google Drive, and it always stays inside whatever the assessment brief says about AI use.

It talks like FRIDAY from the Iron Man films. Calm, short and to the point.

## What you need

- Claude with skills turned on
- The Claude desktop app, with your Obsidian vault added as a folder (+ menu, then "Add folder"), so Friday can write to your PC
- The Obsidian Spaced Repetition plugin if you want the flashcards to work
- Optional: the Google Drive connector, if your uni files live in Drive

## Install

1. Download `friday/SKILL.md` from this repo.
2. Open it and fill in the **Setup** section near the top: your name, year, vault path, where you drop uni files, your modules, and any writing preferences.
3. Add it to Claude as a skill called `friday`.
4. Try it with `/friday COM106 week 5` or `/friday review my CW2 against the rubric`.

## Coursework and academic integrity

Ulster doesn't ban generative AI. It does expect any use to be transparent, acknowledged and in line with what each module allows. Friday reads the brief and module handbook for every assessment first, works out which category the assessment falls into, and sticks to it:

- **AI not permitted** - notes and basic checks only, nothing touches the submission
- **Assistive use** - reviewing, comments, proofreading, formatting, all as suggestions you accept or reject
- **AI content allowed with acknowledgement** - can draft parts, clearly marked as AI-drafted
- **Unclear** - treated as assistive, and Friday tells you to check with the module lead

Friday keeps an AI-use log in your vault for each piece of coursework so your declaration is easy. It never overwrites your original files, and it never submits anything for you. What you hand in is still on you, so check your own module's rules.

## Not official

This is a student-made tool. Ulster University, Kainos and Anthropic don't run or endorse it.
