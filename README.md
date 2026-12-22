# FlashCard

FlashCard is an Android app for studying with flashcards. Create cards yourself or import them from files, study with multiple-choice options, listen to questions and answers read aloud, and track your progress.

Everything stays on your phone. There are no accounts, no ads and no analytics. See the [privacy policy](privacy.html). See the [guides](guide.html).

**Get the app:** [FlashCard on Google Play](PASTE_YOUR_PLAY_STORE_LINK_HERE)
See the guide [privacy policy](privacy.html)

\---

## Contents

1. [What you can do](#what-you-can-do)
2. [Free plan and Premium](#free-plan-and-premium)
3. [The four tabs](#the-four-tabs)
4. [Create cards](#create-cards)
5. [Import files](#import-files)
6. [Write your own file](#write-your-own-file)
7. [Study](#study)
8. [Auto play and read-aloud](#auto-play-and-read-aloud)
9. [Progress](#progress)
10. [Save and back up your files](#save-and-back-up-your-files)
11. [Merge and delete files](#merge-and-delete-files)
12. [Settings](#settings)
13. [Troubleshooting](#troubleshooting)
14. [Contact](#contact)
15. [Basic Guide] (#Flash Card Guide)

\---

## What you can do

* Create flashcards by typing them in, or import them from files.
* Add optional answer options, so a card works as a multiple-choice question.
* Add an optional explanation that shows with the answer.
* Study with flip cards, shuffle, a weak-cards mode and a "due today" count.
* Have the app read the question, answer and explanation aloud, with auto play from card to card.
* See your results by day, by week and by file.
* Save your files and restore them later.

## Free plan and Premium

||Free|Premium|
|-|-|-|
|Files (decks)|Up to 3|Unlimited|
|Cards studied|20 different cards every 5 hours|No limit|
|Saving files (`.fcard`)|No|Yes|
|Colour themes|Default theme|All themes|
|Replay buttons beside Question, Answer and Explanation|No|Yes|

When the free limit is reached, the Study tab shows how long to wait. To unlock Premium, open **Settings** and go to the **Purchase** section. Payments are handled by Google Play, and you can cancel any time in Google Play.

## The four tabs

|Tab|What it is for|
|-|-|
|**Create Cards**|Your files. Create, import, edit, save, merge and delete.|
|**Study**|Study a file with flip cards, options and read-aloud.|
|**Progress**|Statistics: right, wrong, viewed, accuracy and missed cards.|
|**Settings**|Speech, auto play timing, theme, Premium and privacy.|

\---

## Create cards

A "file" is a deck of cards. Open the **Create Cards** tab and tap the **+** button. You can choose:

* **New entry** – type your own cards.
* **Import a file** – bring in one file.
* **Import multiple files** – bring in several files at once.
* **Import question \& answers (no options)** – for files that only have questions and answers.

### Type your own cards

1. Tap **+**, then **New entry**.
2. Enter a **File name**.
3. Write the **Question** and the **Answer**.
4. Optional: tap **Add options (optional)** and enter the choices with **Add option**. The answer should match one of the options.
5. Optional: add an **Explanation**. It shows when the card is flipped.
6. Tap **Add entry** to add the next card.
7. Tap **Save** when you are done.

To change a file later, tap the **pencil** icon on the file to edit all its entries, or the **+** icon on the file to add more cards. Use **Go to question** to jump to a question number in a long file.

\---

## Import files

You can import these file types:

|Type|Notes|
|-|-|
|`.md` and `.txt`|Plain text or Markdown. See [Write your own file](#write-your-own-file).|
|`.html`|Quiz pages and exported study pages.|
|`.pdf`|Text PDFs are read directly. Scanned PDFs are read with text recognition.|
|`.docx`|Word documents.|
|Images (`.png`, `.jpg`, `.webp` and more)|Text is read from the picture with text recognition.|
|`.fcard`|FlashCard's own backup file.|

How to import:

1. Open **Create Cards**, tap **+**, then choose **Import a file** or **Import multiple files**.
2. Pick the file or files using Android's file picker.
3. The new file appears in your list.

Reading text from images and PDFs happens on your phone. Nothing is uploaded.

### Questions and answers without options

If your file only has questions with answers underneath, choose **Import question \& answers (no options)**. A line such as `Q1. What is DNS?` or `1. What is DNS?` starts a card. The text underneath, up to the next question, becomes the answer.

### Check a file for missed questions

Inside the file editor, **Check a file for missed questions** compares a file with your deck, so you can add any question that was not picked up.

\---

## Write your own file

The easiest way to write many cards at once is a plain text or Markdown file with labels. The app reads these labels:

|Label|Meaning|
|-|-|
|`Q:` or `Question:`|The question|
|`O:` or `Option:`|One answer option (one per line)|
|`A:` or `Answer:`|The correct answer|
|`E:` or `Explanation:`|The explanation (optional)|

Options and explanations are optional. Leave a blank line between cards.

Numbered questions with lettered options (`A.`, `B.`, `C.`, `D.`) and an `Answer:` line work too, as shown below.

### Example

Here is a file with four questions. Each question is numbered, has lettered options, and ends with `Answer:` and an explanation:

```text
1. Which event began with the storming of the Bastille on 14 July 1789?
A. French Revolution
B. Russian Revolution
C. American Civil War
D. Industrial Revolution
Answer: A — French Revolution. The Bastille was a royal fortress and prison; its storming became a symbol of the uprising against the French monarchy.

2. In which year did the Titanic sink?
A. 1905
B. 1912
C. 1918
D. 1923
Answer: B — 1912.
Explanation: The Titanic struck an iceberg and sank in the North Atlantic on 15 April 1912.

3. Who was the first person to walk on the Moon?
A. Yuri Gagarin
B. Buzz Aldrin
C. Neil Armstrong
D. Michael Collins
Answer: C — Neil Armstrong. 
Explanation: As commander of Apollo 11, Armstrong became the first human to step onto the Moon on 20 July 1969.

4. The D-Day landings on 6 June 1944 took place in which region?
A. Normandy, France
B. Sicily, Italy
C. Crete, Greece
D. Flanders, Belgium
Answer: A — Normandy, France.
Explanation: The Allied invasion of Normandy opened a major Western Front against Nazi-occupied Europe during World War II.
```

The app reads the letter in the answer (`A —`), finds the matching option, and puts the text after it in the explanation.

The same first question written with the labels from the table above:

```text
Q: Which event began with the storming of the Bastille on 14 July 1789?
O: French Revolution
O: Russian Revolution
O: American Civil War
O: Industrial Revolution
A: French Revolution
E: The Bastille was a royal fortress and prison; its storming became a symbol of the uprising against the French monarchy.
```

Save the file as `.md` or `.txt`, copy it to your phone, and import it.

\---

## Study

Open the **Study** tab.

1. Choose a file from the drop-down at the top, or **All files**.
2. Read the question. If the card has options, tap one to answer. You see right or wrong straight away.
3. Tap the card to **flip** it and see the answer and explanation.
4. Use **PREV** and **NEXT** to move between cards.

Controls on the Study screen:

|Control|What it does|
|-|-|
|**Pencil icon** (top)|Edit the current card|
|**Shuffle icon** (top)|Study the cards in random order|
|**Sliders icon** (top)|Show speech rate, pitch and auto play settings|
|**Weak cards (n)**|Study only the cards you got wrong last time|
|**Due today**|How many cards are waiting for review today|
|**Options ON / OFF**|Show or hide the answer options|
|**Knew it / Missed it**|Mark a card without options after you flip it|
|**Replay this card**|Read the card again from the start|

The small replay buttons beside **Question**, **Answer** and **Explanation** read only that part again.

\---

## Auto play and read-aloud

FlashCard reads cards aloud with your phone's own speech engine. The order is: question, then options, then answer, then explanation, then the next card.

Use the buttons under the card:

|Button|What it does|
|-|-|
|**Play**|Start reading|
|**Pause**|Pause. The countdown pauses too.|
|**Resume**|Carry on from where you paused|
|**Stop**|Stop reading and stop auto play|

Turn **Auto play** on to move through cards automatically. The countdown text, such as "Starting in", shows how long the app waits. Tap the countdown to skip the wait.

In **Settings** you can change:

* **Speech rate** and **Speech pitch**
* **Language**
* **Starting in**, **Answered in**, **Next question in** and **Auto play continue** (seconds to wait)
* **Read the question** and **Read the explanation** (how many times each is read)
* **Test voice**, to hear your choices

If you hear no voice, check that a text-to-speech engine and voice data are installed in your phone's system settings.

\---

## Progress

The **Progress** tab shows how you are doing:

* **Right, Wrong, Viewed, Not checked** and **Accuracy**
* **This week** and a daily chart of cards by status
* **Progression** for the selected file
* **Cards at a glance** and the list of **Files** with right and wrong counts
* **Question \& answer cards you missed**, with how many times each was missed

Switch between **All files** and **Single file** at the top. **Start new statistics** clears the numbers and starts again, so use it only when you want a fresh start.

\---

## Save and back up your files

Premium users can save files to a `.fcard` file. This is FlashCard's own format. It keeps your questions, options, answers and explanations together.

* **One file:** on the **Create Cards** tab, tap the **save** icon on the file, then **Save as .fcard**.
* **Everything:** tap the **save** icon at the top of the screen, then **Save everything as .fcard**.

Choose where to store it, for example your phone storage or Google Drive. To restore or move to a new phone, copy the `.fcard` file to the phone and use **Import a file**.

`.fcard` files are encrypted, so other apps and text editors cannot read them.

\---

## Merge and delete files

**Merge files**

1. On **Create Cards**, tap the **checklist** icon at the top. You need at least two files.
2. Tap the files you want to combine.
3. Tap **Merge**, enter a **New file name**, and confirm.

The originals are removed and duplicate cards are dropped.

**Delete a file:** tap the **bin** icon on the file and confirm with **Delete**. Deleted files cannot be restored unless you saved a `.fcard` first.

\---

## Settings

|Section|What you find|
|-|-|
|**Theme**|Colour themes. The default theme is free, the others need Premium.|
|**Speech and auto play**|Rate, pitch, language, timings and repeat counts|
|**Purchase**|Monthly and yearly Premium, managed through Google Play|
|**About \& privacy**|App version, the privacy policy and the crash report|

## Troubleshooting

**The app says "Free limit reached".** The free plan allows 20 different cards every 5 hours. Wait for the time shown, or unlock Premium in **Settings → Purchase**.

**An import found no cards.** Check that the file has questions and answers with the labels shown above. For files with no options, use **Import question \& answers (no options)**. For scanned PDFs and photos, use a clear, well-lit image, because text recognition works best on sharp text.

**No sound.** Raise the media volume and check that your phone has a text-to-speech voice installed. Use **Test voice** in Settings.

**The app crashed.** A crash report is saved on your phone. Open **Settings → About \& privacy → Crash report** to read it, and email it to the address below if you want it looked at. Nothing is sent unless you send it.

## Contact

Questions or suggestions: a5.worlds.uni@gmail.com

\---

[Privacy policy](privacy.html)