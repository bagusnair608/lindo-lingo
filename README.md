<h1 align="center">Lindo Lingo - Vocabulary and Pronunciation Trainer for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a7ea4?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Lindo Lingo - language learning app, vocabulary drills, spaced repetition, pronunciation practice</i></p>

<p align="center"><img src="./assets/cover.png" alt="Lindo Lingo on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://bagusnair608.github.io/lindo-lingo/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Lindo Lingo

Lindo Lingo is a Windows language learning application from Lindo Software. It combines vocabulary drills, a spaced repetition review queue, and microphone-based pronunciation practice in a single desktop program for building and retaining a new language.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit, version 1809) | Windows 11 (64-bit, 22H2 or later) |
| CPU | Dual-core 1.8 GHz | Quad-core 2.4 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU or network | DirectX 11 GPU, network for lesson sync | DirectX 12 GPU, 10 Mbps connection |
| Storage | 1.5 GB free space | 3 GB free space on SSD |
| Audio | Any input device for pronunciation drills | Headset microphone with noise filtering |

## Recipes

### Recipe 1: Build a custom vocabulary deck from a CSV word list

Import your own word pairs instead of starting from a bundled deck.

1. Open **Decks > New Deck** and name the deck.
2. Choose **Import Words**, then select your UTF-8 `.csv` file with columns for term and translation.
3. Map each CSV column to the Term and Translation fields in the import dialog.
4. Click **Import** and confirm the row count matches your file.

**Gotcha:** Files saved as "CSV (Comma delimited)" by some spreadsheet apps use a locale separator, so save as UTF-8 CSV first or the columns will merge.

### Recipe 2: Run a daily spaced repetition review session

Clear the cards the scheduler has queued for today.

1. Open the **Review** tab and check the due-card counter.
2. Click **Start Session** to load due cards in scheduling order.
3. Grade each card with **Again**, **Hard**, **Good**, or **Easy**.
4. Finish the session and leave the remaining cards for tomorrow's queue.

**Gotcha:** Grading every card **Easy** pushes intervals far into the future and empties your queue for weeks, so grade honestly.

### Recipe 3: Practice pronunciation with the microphone drill
​
Check your accent against the reference recording for a target word.

1. Open **Pronunciation** and pick a deck or a single word list.
2. Click the speaker icon to hear the reference audio.
3. Hold **Record** and say the word, then release.
4. Compare the waveform overlay and the score, and retry if it is below your target.

**Gotcha:** A weak or distant microphone lowers scores regardless of accuracy, so run **Settings > Audio > Test Microphone** before drilling.

### Recipe 4: Set a daily study goal and reminder

Keep sessions consistent with a target and a notification.
​
1. Open **Settings > Study Plan**.
2. Set **Daily New Cards** and **Daily Review Limit** to your preferred numbers.
3. Enable **Reminder** and choose a time.
4. Click **Save**, then verify the goal appears on the Home dashboard.

**Gotcha:** Raising the new-card limit mid-week does not retroactively add cards, so the change applies from the next day's queue.

### Recipe 5: Export your progress and deck to a backup file

Keep a portable copy of decks and review history.

1. Open **File > Export**.
2. Select the decks and check **Include Review History**.
3. Choose the `.llpack` format and a destination folder.
4. Click **Export** and confirm the file size looks reasonable.

**Gotcha:** Exported `.llpack` files do not include pronunciation recordings, so back up the audio folder separately if you need those.

### Recipe 6: Reset a deck's scheduling after a long break

Returning after weeks away leaves a large overdue backlog; reset cleanly.

1. Open **Decks**, right-click the deck, and choose **Scheduling Options**.
2. Select **Reset Intervals** and pick either full reset or a capped interval.
3. Confirm the warning dialog.
4. Run one **Review** session to confirm the due counts look sane.
​
**Gotcha:** A full reset erases interval history for every card in the deck and cannot be undone, so export a backup first.

## FAQ

### How does Lindo Lingo schedule review cards?

It uses a spaced repetition scheduler that assigns each card an interval based on your Again, Hard, Good, and Easy grades. Intervals grow as you answer correctly and shrink after lapses, and due cards appear in the Review tab each day.

### Can I practice pronunciation without a microphone?

Yes. The pronunciation screen plays reference audio and shows the target phonemes even if no input device is detected. Recording and scoring require a working microphone selected under Settings > Audio.

### What file formats can I import for vocabulary?

Lindo Lingo imports UTF-8 `.csv` and `.txt` files with paired term and translation columns. You map columns during import, so header names do not need to match a fixed template.

### How do I move my decks to another Windows PC?

Use **File > Export** to produce a `.llpack` file, copy it to the other machine, then use **File > Import** there. Review history is included only if you check the option during export.

## Notes

Lindo Lingo is a product of Lindo Software. Windows is a trademark of Microsoft Corporation. Feature names, menus, and file formats described here reflect the current release and may differ in earlier or later versions.

<!-- m:960a17b091 -->

