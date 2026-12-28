# Sticky Notes by Fold

Sticky notes on your Mac's screen, with to-do lists and reminders. Free, with no account.

**It comes installed with [Fold](https://github.com/sarthakdotai/Fold)**, the free app for PDF, Word, Excel and PowerPoint files. If you have Fold, you already have Sticky Notes. Get it here if you only want the notes.

## What it does

- **A new note from any app:** press ⌃⌥⌘N, or a key you choose.
- **To-do lists and reminders:** press / on a note to see what it can add. A task can remind you at a time you set.
- **Sums:** type `=` after a sum and the answer appears.
- **All your notes on one page**, with a trash you can take them back from, and a paper shredder.
- **Your AI app, if you want:** it can add notes and reminders for you. At first it can only create notes. You decide whether it may read, edit or delete them. What it reads goes to that AI app, including the words of a file you show as a note.

Your notes are plain text files on your Mac. Sticky Notes doesn't upload them.

## Install it

Needs macOS 14 or later.

Download it from [Releases](https://github.com/sarthakdotai/Sticky-Notes-by-Fold/releases/latest), open it, and drag Sticky Notes by Fold to Applications.

Apple hasn't checked this app, so macOS blocks it the first time. Open **System Settings › Privacy & Security**, scroll down and press **Open Anyway**.

## The source code

Sticky Notes is built from the same code as Fold, so it lives in the [Fold project](https://github.com/sarthakdotai/Fold): the parts whose names start with `Sticky` in [`mac/Sources`](https://github.com/sarthakdotai/Fold/tree/main/mac/Sources), and [`web/src/notes`](https://github.com/sarthakdotai/Fold/tree/main/web/src/notes). `./mac/build.sh` there builds both apps.

Found a bug or have an idea? [Tell us in the Fold project](https://github.com/sarthakdotai/Fold/issues). A security problem? See [how to report it](https://github.com/sarthakdotai/Fold/blob/main/SECURITY.md).

## Licence

Copyright © 2026 Sarthak Menghwani (Curiosity Labs). Free to use, at home and at work, and the source is public. Without written permission, you can't sell Sticky Notes by Fold, repackage it and charge money for it, sell anything with its code in it, or use its code to compete with it. Licensed under the PolyForm Shield License 1.0.0 ([LICENSE](LICENSE)), with added terms in [NOTICE](NOTICE.md), such as the one on selling. It comes as it is, with no warranty and, as far as the law allows, no liability. The fonts inside it are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Sticky Notes by Fold isn't connected to Apple or Microsoft.
