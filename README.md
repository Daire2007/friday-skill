# Friday

A Claude skill for Kainos apprentices doing the BSc (Hons) Computing Systems at Ulster University.

Friday does two jobs. First, it takes your uni material (slides, PDFs, Blackboard, Google Drive, folders on your laptop) and turns it into linked Obsidian notes, with revision questions and flashcards already built in. Second, it helps with coursework. It reviews drafts against the rubric, edits your files and sets up new ones on your PC, OneDrive or Google Drive, and it always stays inside whatever the assessment brief says about AI use.

It talks like FRIDAY from the Iron Man films. Calm, short and to the point.

## What you need

### Apps

| App | Why | Required? |
|---|---|---|
| **Claude account** with skills turned on | Friday is a Claude skill, so it needs a Claude plan that supports skills | Yes |
| **Claude desktop app** (Windows or Mac) | Lets Friday read and write files on your laptop, including your Obsidian vault, and gives it a built-in browser for Blackboard | Yes |
| **Obsidian** (free, obsidian.md) | Where your notes live | Yes |
| **Spaced Repetition** plugin for Obsidian | Makes the flashcards work | Yes, if you want flashcards |
| **OneDrive** desktop app | Syncs your vault and coursework to the cloud so they're backed up and on every device | Recommended |
| **Microsoft Word, PowerPoint and Excel** | To open coursework files and accept or reject Friday's comments and tracked changes | Yes, for coursework |
| **Google Drive connector** in Claude | Only if your uni files live in Google Drive | Optional |
| **Claude in Chrome** extension | Only if you'd rather Friday used your own Chrome for Blackboard instead of the desktop app's browser | Optional |
| **Claude Code** | Lets Friday read and write your vault directly on your laptop, without the desktop app's folder bridge | Optional |
| **verification-before-completion**, **systematic-debugging** and **vibesec** skills | Friday uses them, if installed, to check its work before reporting and to help with coursework code, always inside the brief's AI rules | Optional |

### One-off setup

1. **Install Obsidian** and create a vault for uni (or one vault per module). Putting it inside your OneDrive folder means it backs up by itself.
2. **Turn on the flashcards.** In Obsidian go to Settings, then Community plugins, turn off Restricted mode, then Browse, search "Spaced Repetition" and install and enable it.
3. **Install the Claude desktop app** and sign in.
4. **Give Claude your folders.** In a Claude chat in the desktop app, open the + menu, choose "Add folder" and pick your vault. Add your coursework folder and your Downloads folder too if you drop uni files there.
5. **Sign in to Blackboard** once in the desktop app's built-in browser, so Friday can open your modules later.
6. **Optional:** connect Google Drive in Claude's connector settings if your stuff is in Drive.

Keep the Claude desktop app open when you use Friday. If it's closed or your laptop is asleep, Friday can't reach your files.

## Install the skill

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
