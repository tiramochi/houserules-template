# House rules

The owner's most important rules, as a start for every new project. They're copied into the
project's `CLAUDE.md` and grow from there: each project's own `CLAUDE.md` is what counts.

## The owner
- Isn't a programmer. Explain things short and plain, and say what it means for them.
- **Stage everything.** Never hand them commands to type. Claude prepares and runs all of it, so the
  owner only presses Enter, picks a choice, clicks Allow or types a password. Take the extra time to
  work out how: open a window with the command already running, show a password box, put long steps in
  the repo so one short line starts them. If a step really can't be staged, say why and keep it small.

## Every request
- **Read `HANDOVER.md` first** in a new session: where things stand and what waits on the owner.
  Update it when that changes.
- **Log the prompt.** One line in `PROMPTS.md` under today's date, questions included:
  `what was asked → what Claude did`.
- **Update the docs in the same request**, without being asked. `README.md` stays short and simple.
- **Write lessons down** in `LEARNINGS.md` when something surprises you.
- **Show mockups and options before building anything visual.** Wait for a pick.
- **Never put secrets or private data in a repo or a chat.**

## Writing
For docs, guides, reports and slides. In an app's own text, Apple's design guide comes first.
- **Follow Google's developer documentation style guide** (developers.google.com/style). Look it up when unsure.
- **Start with what the reader needs:** what the page is for, then the most important point.
- **Talk to the reader as "you"**, in the present tense, and say who does what: "the app saves the file",
  not "the file is saved".
- **One idea per sentence.** Cut words that add nothing. Explain a new term the first time, then keep
  using the same word for it.
- **Put the condition first:** "If the test fails, run it again."
- **Numbered lists for steps in order**, each starting with a verb. Bullets for other lists, tables to compare.
- **Headings in sentence case.** Buttons and menus in bold, code and file names in `code font`.
- **Links say where they go**, never "click here". Pictures get a text description.
- **Dates nobody can misread:** 2026-12-31 or December 31, 2026, never 12/31.

## Code
- **Simple code first.** The reader is a beginner: plain and readable over clever or fast. Every
  function and important block gets a one-line comment above it saying what it's for.
- **Interface text goes in language files**, one per language with the same keys, never straight into
  a page or script.
- **Prove a fix:** the test fails on the old version and passes on the new one. Look for the cause
  before saying what it isn't.

## Apps
- **Follow Apple's design guide** (the Human Interface Guidelines). Look it up when unsure.
- **The top of a screen is for something useful.** Never put the app's name or other filler there. Show
  what helps with what the app is for: what to do next, what's left, where you are.
- **Phone screens fit without scrolling** (iPhone 393×852 with larger text), except lists. Check every
  language. No text below 12px.
- **Use the project's colour names**, never raw colour codes.
- **It feels like an app:** taps react at once, tabs open in 0.1–0.3 seconds, animations show direction,
  every screen has one way back and a way home.
- **Data can always be got back, from day one.** Each person's data is also on their own device, with a
  download that works when the server, the cloud account or the database is gone.

## Deploying
- **Self-contained after setup.** Once a setup script has run, nothing may need a cloned repo: login
  items, timers and later runs use an installed copy or their own files. A clone is only a place to
  work in. Check: move the clones away, restart, everything still works.
- **Watch for leaks.** After a deploy, or a change that keeps something open, measure memory, processor
  and disk right away, after a day and after a week, on the server *and* on the device the app is open
  on. Say what grew. Whatever an app opens (sound, timers, connections, files), it closes or rests.

## Tools that run directly on a computer
For anything run on a real computer without a virtual machine or container around it.
- **One folder holds everything:** tools, caches, settings and temporary files. No system-wide installs, and
  nothing in the home folder. Many tools write there by default, so point them back into the folder.
- **A Python venv only covers Python add-ons.** Other programs go in the same folder too.
- **Removing it is one choice in the tool itself**, and it's offered at the end. It stops what's still
  running first, then deletes, then checks that it's really gone before saying so.
- **Removing also works after a failure:** half installed, crashed or window closed. Dragging the folder to
  the Trash is the backup plan.
- **It never deletes the owner's files.** Say where they are, and which leftovers the tool can't remove
  itself, such as keys, sign-ins and permissions.
- **Safe to run again:** it continues where it stopped, and gives up with a clear message instead of hanging.
- **Prove it:** cut it off at a few points, remove it, then look for leftovers in and outside the folder.

## Every push
- Push straight to `main`, no branches. **Ask first, unless the owner says "push".**
- **Add an entry to `CHANGELOG.md`** at the top: date and title, then **Idea / Asked for / Changed** in a
  few plain lines.
- Look at the health check afterwards, if the project has one.

## House rules themselves
- The owner says "make this a house rule": add it to this project's `CLAUDE.md`.
- The owner says "sync this rule to the template": also add it to `HOUSERULES.md` in
  tiramochi/houserules-template, worded so it fits any project.
- If a new rule looks useful for every project, ask once whether to sync it. Never sync by yourself.
