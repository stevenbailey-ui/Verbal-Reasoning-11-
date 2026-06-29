# 11+ Verbal Reasoning — Revision App

A self-contained, browser-based revision app for children aged 9–11 preparing for **11+ Verbal Reasoning** exams (GL Assessment / Bond / CEM formats).

**Live URL:** `https://stevenbailey-ui.github.io/vr-11plus/`

No install. No login. No internet required after first load. Progress (streak, accuracy per topic) saves automatically in the browser via `localStorage`.

---

## Source materials used

| Publisher | Paper |
|-----------|-------|
| Bond (Oxford University Press, 2015) | 11+ Verbal Reasoning Practice Test — 85 questions, 50 min |
| Bond | Mark scheme (all 85 answers) |
| CGP (2012) | Sample 11+ Assessment Test — Verbal Reasoning (GL format) |
| CGP | Sample 11+ Assessment Test — Verbal Reasoning (CEM format) |
| Stockport Grammar School | Sample Verbal Reasoning Paper |

---

## Question types covered (17 types)

| Type | Count in app | Description |
|------|-------------|-------------|
| Synonyms | 12 | Two words closest in meaning, one from each group |
| Antonyms | 10 | Two words most opposite in meaning |
| Odd One Out | 10 | Two words that don't belong in a group of five |
| Double Meanings | 8 | One word that fits two separate pairs |
| 3-Letter Insert | 10 | Three-letter word added to capitals to complete a word/sentence |
| Letter Link | 10 | One letter that ends word 1 and starts word 2 in both pairs |
| Hidden Word | 8 | 4-letter word hidden across a word boundary in a sentence |
| Move a Letter | 9 | Remove one letter from word 1, add to word 2, make two new words |
| Word in Middle | 8 | Middle word derived from letters in two outer words |
| Letter Series | 10 | Complete a letter/letter-pair sequence using the alphabet |
| Analogies | 10 | "X is to A as Y is to B" — identify the relationship |
| Number Series | 10 | Find missing numbers in a sequence |
| Number Triplets | 8 | Middle number follows a consistent rule from the outer two |
| Letter Codes | 6 | Letters represent numbers — solve and give answer as a letter |
| Word Codes | 4 | Match 4-digit codes to 4-letter words by cross-referencing |
| Logic | 6 | Read a passage and identify which conclusion must/cannot be true |
| Compound Words | 12 | Join one word from each group to form a compound word |

---

## Mock Test

Replicates the **Bond / GL format**:
- 85 questions
- 50-minute countdown timer
- Questions drawn from all 17 types with the same approximate weighting as the real paper
- Score and feedback shown at the end

---

## How to use

### View locally
Open `index.html` in any modern browser (Chrome, Safari, Edge, Firefox). No server needed.

### Deploy to GitHub Pages

This app is designed to live at `stevenbailey-ui.github.io/vr-11plus/`.

```bash
# Option A — new repo
# 1. Create repo 'vr-11plus' on github.com/stevenbailey-ui
# 2. Enable GitHub Pages (Settings > Pages > Deploy from branch: main / root)
# 3. Upload index.html as the root file

# Option B — add to existing iseb-revision repo as a subfolder
mkdir vr-11plus
cp ~/Downloads/index.html vr-11plus/index.html
git add vr-11plus && git commit -m "Add 11+ VR revision app" && git push
```

Live within ~60 seconds.

### Updating the app

1. Download the new `index.html` from Claude
2. Open the file in the GitHub editor (pencil icon on the file page)
3. Select all → paste → Commit changes

---

## Progress tracking

Stats are stored in `localStorage` per device/browser:
- Correct/attempted count per topic
- Running streak counter
- Total correct tally

Clearing browser data will reset stats. Stats do not sync across devices — pick one browser for consistent tracking.

---

## Links between apps

Add a button in `iseb-revision/index.html` to link here:

```html
<a href="https://stevenbailey-ui.github.io/vr-11plus/" style="...">🔤 VR 11+</a>
```

---

## Notes

- All question content is taken from published sample/practice papers intended for pupil use.
- Word-in-middle and word-code questions are presented with verified mark-scheme answers from the Bond 2015 paper.
- Letter series answers for Bond Q58–62 use the mark-scheme answers directly.
- The mock test timer runs client-side; closing the browser tab pauses it.
