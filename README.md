# Word Storm

Word Storm is an arcade-style grammar game. Words fall from the top of the screen and learners shoot only the ones that match the target, such as nouns or adverbs. It has six levels, from vowels and consonants up to adverbs and proper nouns, and suits English and Functional Skills English sessions. Learners can play it on a computer, tablet or phone.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The whole game: the page, the levels and the word lists. |
| `README.md` | This guide. |

Word Storm is a single file, so `index.html` is the only file you need to upload.

## How the game works

- **Pick a level.** The home screen lists all six levels. Learners can start on any of them.
- **A briefing before each level.** It explains the rule and shows four example words to shoot and four to leave. Some levels also show a tip, such as the -ly trap on Adverb Ambush.
- **Shoot the target words.** A correct hit scores points. Hitting several correct words in a row scores more.
- **Wrong hits raise the wall.** Each wrong hit shows a message explaining what the word actually is (for example "ruthless is an adjective, not a noun") and pushes the wall at the bottom of the screen up. After 7 wrong hits the wall passes the breach line and the level ends.
- **Don't let a target land.** If a target word reaches the wall, the level ends straight away.
- **Clear the level** by hitting 12 targets (15 on the vowels level). Words fall faster as the learner gets closer to the goal.
- **A results screen.** This shows the score, best score, accuracy, a list of "What went wrong" with an explanation for each mistake, and the words they hit correctly. Learners can try again, go to the next level or go back to the level list.

### The levels

| Level | Learners shoot | Learners leave |
|---|---|---|
| 1. Vowel Strike | Vowels (A, E, I, O, U) | Consonants |
| 2. Noun Lockdown | Nouns | Verbs, adjectives, adverbs |
| 3. Verb Rush | Verbs | Nouns, adjectives, adverbs |
| 4. Adjective Alert | Adjectives | Nouns, verbs, adverbs |
| 5. Adverb Ambush | Adverbs | Adjectives ending in -ly (elderly, costly) and other words |
| 6. Proper or Common | Proper nouns (Shakespeare, Tokyo) | Common nouns (playwright, city) |

### Controls

| | Keyboard | Mouse | Touch screen |
|---|---|---|---|
| **Move** | Left and right arrows, or A and D | Move the mouse | Drag |
| **Fire** | Space, up arrow or W | Click | Tap |
| **Pause** | P or Esc | Pause button | Pause button |

The game pauses by itself if the learner switches to another tab or window. There is a **Sound** button at the top to turn the sound effects off, which is handy in a classroom.

### Where scores are saved

Each learner's best score for each level is saved in their browser on their device (`localStorage`). There are no logins and no data is sent anywhere. If a learner uses a different device or browser, or clears their browser data, their best scores start again from zero.

## Hosting on GitHub Pages

1. Add `index.html` to a repository, either in its own folder or in the root.
2. In the repository, open **Settings > Pages**. Choose **Deploy from a branch**, then pick your branch and folder.
3. After a minute or two the game will be live, for example at `https://<your-username>.github.io/<repo>/` or `.../<repo>/<folder>/`.

## Embedding in SharePoint

1. Edit the SharePoint page and add an **Embed** web part.
2. Paste an iframe that points to your GitHub Pages address:

   ```html
   <iframe src="https://<your-username>.github.io/<repo>/" width="100%" height="700" style="border:0" title="Word Storm"></iframe>
   ```

3. If SharePoint says embedding from that site isn't allowed, a site admin needs to add `github.io` under **Site settings > HTML Field Security**.

The game fills the frame, so a taller frame gives learners more time to react. A height of 600 to 800 works well.

## Adding it to Teams

1. In the Teams channel, select **+** (Add a tab) at the top.
2. Choose **Website**.
3. Give the tab a name, such as "Word Storm", and paste your GitHub Pages address.
4. Select **Save**.

## Editing the levels and words

The words are inside `index.html`. Open it in any text editor, such as Notepad or VS Code, and look for the line `const LEVELS = [`, near the start of the `<script>` section. Each level looks like this:

```js
{
  name: 'Noun Lockdown', short: 'nouns', targetLabel: 'noun',
  rule: 'Shoot the nouns: words that name a person, place, animal or thing.',
  targets: ['algorithm','verdict','government', ...],
  others: [L_('reluctantly','adverb'),L_('ruthless','adjective'), ...],
  goal: 12, speed: 0.058, interval: 1.6, ratio: 0.45
},
```

- **`targets`** are the words learners should shoot. Each word goes in single quotes, with a comma between words.
- **`others`** are the words learners should leave. Each one is written as `L_('word','what it is')`, such as `L_('ruthless','adjective')`. The second part is used in the feedback, for example "ruthless is an adjective, not a noun", so make sure it is correct.
- **`name`** is the level title. **`short`** is shown in the "Target:" box at the top while playing. **`targetLabel`** is used in the feedback messages.
- **`rule`** is the instruction shown on the briefing and pause screens.
- **`note`** (optional) is a tip shown on the briefing screen. Adverb Ambush and Proper or Common have one.
- **`goal`** is how many correct hits clear the level.
- **`speed`** is how fast words fall. A small change makes a big difference, so change it by about 0.005 at a time.
- **`interval`** is the number of seconds between new words. A bigger number gives learners more time.
- **`ratio`** is the share of falling words that are targets. 0.45 means just under half.

Some tips:

- Words can contain spaces, but keep them short so they fit on a phone screen.
- Don't use an apostrophe inside a word, because it ends the quotes. If you need one, put a backslash before it, like `'don\'t'`.
- You can add a new level by copying a whole level, from `{` to `},`, and pasting it underneath. The level list and numbering update by themselves.
- Best scores are saved by level position. If you reorder or remove levels, learners' best scores will show against the wrong level.

After editing, open `index.html` in your browser to check it still loads and you can see the level list. If the page is blank or the levels are missing, look for a missing quote, bracket or comma near your change.

## Good to know

- The game uses two fonts from Google Fonts. If a college network blocks Google Fonts, the game still works and uses similar fonts that are already on the computer.
- The game always uses its dark colour scheme, even if the device is set to light mode.
