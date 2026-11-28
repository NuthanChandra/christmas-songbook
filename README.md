# ಕ್ರಿಸ್ಮಸ್ ಹಾಡುಗಳು - Christmas songbook

Sixteen Kannada Christmas songs with guitar chords, rebuilt from a phone scan of a printed booklet.

Each song is a small text file in [songs/](songs/).
One command turns them into a single self-contained page, [songbook.html](songbook.html), that works on a phone, a laptop and on paper.

## Open it

The book is live at <https://nuthanchandra.github.io/christmas-songbook/>, which is the easiest way to use it on a phone.
Every push to `main` runs the tests, rebuilds the page and republishes it.

To use it without a connection, open [songbook.html](songbook.html) in any browser.
It is one file with the fonts built in, so it works offline and can be sent to a phone as is.
[songbook.pdf](songbook.pdf) is the same book as a 6 page A4 printout.

What the page can do:

| You want to | Do this |
|---|---|
| Find a song | Type in the search box: a song number, part of the title, any words from the lyrics, or the romanised name (for example `yesu`). Press `/` to jump to the box. |
| Change the chord shapes | Choose the key you want to play with `Shape key - +`. The chords above the lyrics show those shapes. |
| Play with a capo | Set `Capo fret` to the fret you use. `Sounds in` shows the key the singers hear. Am shapes at fret 2 sound in Bm. |
| Sing without chords | The note button in the top bar hides and shows all chords. |
| Read from a distance | The small and large `A` buttons change the lyric size. |
| Switch light and dark | The sun or moon button. It follows your device until you choose. |
| Print or save a PDF | The printer button, or the browser's own Print. |

Your key, capo, text size and theme choices are remembered on that device.
Printing uses whatever is on screen: the keys you picked, and only the songs that match your search.
That makes it easy to print a set list in the right keys.

## Add songs from a photo or PDF

Give Claude Code a photo, a scan or a PDF of printed songs and it adds them to the book.
The skill for it lives in [.claude/skills/add-song/](.claude/skills/add-song/SKILL.md):

```text
/add-song ~/Downloads/IMG_2041.jpg
```

Where the songbook is a `christmas-songbook/` folder inside a bigger repository, the skill is called `/christmas-songbook:add-song` there.
Saying it in words works too: "add the songs in ~/Downloads/carols.pdf to the Christmas songbook".
One file can hold one song or many, and several files can be given at once.

What happens, in order:

1. The scan is cut into page images and overlapping zoomed tiles, so small print and handwritten chords can be read.
2. Each song is read into a draft song file, following the rules in [transcribing.md](.claude/skills/add-song/transcribing.md).
3. The drafts are linted: chords inside a letter, things that are not chords, invisible characters, chords that are unusual for the key, songs already in the book.
4. A second reader that has not seen the drafts reads the scan again from scratch.
5. The two reads are compared letter by letter and chord by chord, and every difference is settled by looking at the scan again.
6. You get a review page with each song's part of the scan next to the song as it will look in the book, and the open questions listed under it.
7. When you say yes, the songs go into `songs/` with the next free numbers, the book is rebuilt, and the scan is deleted.

Nothing is added to the book before step 7, and the scan is never kept or committed.
Readings the scan could not settle stay in the song file as `# Scan check` notes.

The steps are ordinary commands in [scan.py](scan.py), so they can also be run by hand:

| Command | What it does |
|---|---|
| `python3 scan.py open FILE ...` | Start an import. Page images go to `_import/pages/`, zoomed tiles to `_import/tiles/`. `--rotate 90` turns sideways pages. |
| `python3 scan.py crop PAGE L T R B` | Save a closer crop of part of a page. The edges are in percent of the page. |
| `python3 scan.py mark SONG PAGE L T R B` | Record where a draft song sits on the scan, for the review page. |
| `python3 scan.py status` | Show the pages, the tiles, the drafts and what is left to do. |
| `python3 scan.py compare` | List every difference between `_import/drafts/` (first read) and `_import/second/` (second read). |
| `python3 scan.py review` | Write `_import/review.html`, the side by side review page. |
| `python3 scan.py accept` | Add the drafts to `songs/`, rebuild, delete `_import/`. Refuses while the two reads disagree or a draft has warnings. |
| `python3 scan.py discard` | Delete `_import/` without adding anything. |

`scan.py` needs two Python packages, `pillow` for photos and `pypdfium2` for PDFs:

```bash
python3 -m pip install pillow pypdfium2
```

iPhone HEIC photos are converted with the `sips` tool that comes with macOS.

## Add a new song by hand

```bash
python3 build.py new silent-night
```

This creates `songs/17-silent-night.cho` from the template, using the next free song number.
Open that file, replace the sample lines with your song, then rebuild:

```bash
python3 build.py
```

Refresh `songbook.html` and the song is in the book and in the contents.
To refresh the PDF as well:

```bash
python3 build.py pdf
```

Building the book needs Python 3.11 or newer and nothing else.
The `pdf` command additionally needs Chrome, Chromium or Edge installed.

To remove a song, delete its file and rebuild.
To reorder songs, rename the files: the number at the start of the file name is the song number.

## How a song file is written

Song files use the [ChordPro](https://www.chordpro.org/) format, so they also open in other chord apps.
This is all of [songs/_template.cho](songs/_template.cho):

```text
{title: ಹಾಡಿನ ಶೀರ್ಷಿಕೆ}
{key: D}

{start_of_chorus}
[D]ಪಲ್ಲವಿಯ ಮೊದಲ [G]ಸಾಲು
[A]ಪಲ್ಲವಿಯ ಎರಡನೇ [D]ಸಾಲು (2)
{end_of_chorus}

{start_of_verse}
[D]ಮೊದಲ ಚರಣದ ಮೊದಲ [Bm]ಸಾಲು
[G]ಮೊದಲ ಚರಣದ ಎರಡನೇ [A]ಸಾಲು
{end_of_verse}
{chorus: ಪಲ್ಲವಿಯ ಮೊದಲ}
```

| Write this | To get this |
|---|---|
| `{title: ...}` | The song title, shown on the song and in the contents. |
| `{key: D}` | The key the chords are written in. Optional, but it makes the `Shape key` control show real key names. |
| `{capo: 2}` | A capo position the song starts with. Optional. |
| `[D]` before a letter | The chord D above that letter. |
| `{start_of_chorus}` ... `{end_of_chorus}` | A chorus, shown highlighted. |
| `{start_of_verse}` ... `{end_of_verse}` | A verse. Verses are numbered automatically. |
| `{start_of_bridge}` ... `{end_of_bridge}` | A bridge or second refrain. |
| `{chorus: first words}` | The "back to the chorus" cue under the section before it. |
| `(2)` at the end of a line | A repeat mark. |
| A line that is only chords, like `[E] [A] [B7]` | An instrumental chord row. |
| `{comment: ...}` between sections | A short visible note, such as "slow down here". |
| A line starting with `#` | A private note. It never appears in the book. |

Lines outside any section are shown as a plain stanza, which suits short songs with no verses.

### Placing chords in Kannada text

A chord goes between letters, never inside one.
A Kannada letter is often several keystrokes: a consonant, a joiner, a vowel sign.
`ದಿನದ[G]ಲ್ಲಿ` is right.
`ದಿನದಲ್[G]ಲಿ` splits the letter ಲ್ಲಿ in two and would render broken.
You do not have to check this by eye: `python3 build.py` warns about it and tells you the file and line.
To see where chords may go in a word, ask for its letters:

```bash
python3 build.py letters "ದಿನದಲ್ಲಿ"
```

That prints `ದಿ | ನ | ದ | ಲ್ಲಿ`, and a chord may go at any `|`.

The build also warns about a missing `{end_of_...}`, a misspelled directive, anything in square brackets that is not a chord, and invisible characters that crept in with pasted text.
Warnings do not stop the build.
`python3 build.py --strict` does stop on them, which is useful before sharing the book.

## Check the songs

```bash
python3 build.py check
```

This lints every song without building, or only the files you name (`python3 build.py check songs/17-silent-night.cho`).
It reports three kinds of line:

| Line starts with | Meaning |
|---|---|
| `warning:` | Something to fix: the build warnings above, plus two songs that start with the same words. The command fails when there is one. |
| `hint:` | A chord that is unusual for the song's `{key: ...}`, such as `F#` in the key of D where `F#m` is the usual chord. Songs do borrow chords, so this is only a prompt to look at that chord again. |
| `note:` | A `# Scan check` comment in a song file: a reading of the original that could go more than one way. |

## Change the look or the wording

| File | What it controls |
|---|---|
| [songbook.toml](songbook.toml) | Book title, subtitle, and the words used on the page (ಹಾಡು, ಪರಿವಿಡಿ, ಪಲ್ಲವಿ). |
| [theme/songbook.css](theme/songbook.css) | Colours, sizes and the print layout. The two colour blocks at the top are the light and dark themes. |
| [theme/page.html](theme/page.html) | The page skeleton: top bar, cover, contents. |
| [theme/songbook.js](theme/songbook.js) | Search, transposing, capo and the display buttons. |
| [theme/review.css](theme/review.css) | The extra styling of the import review page. |
| [theme/fonts/](theme/fonts/) | Noto Serif Kannada, embedded into the page at build time. |

`songbook.html` and `songbook.pdf` are generated.
Edit the files above and rebuild instead of editing them by hand.

## Where the songs came from

The lyrics and chords were transcribed from a three page scan, "Christmas songs with chords".
The lyrics follow the print as it is, including its spelling.
That includes one odd letter in song 5: the hum line of verse 2 is printed ಅ...ಅ...ಅ...ಆ...ಅ... with an ಆ in fourth place.
Three lines that the narrow printed column had wrapped mid-phrase were joined back into one line (song 9 verse 1, song 12 chorus, song 13 chorus).
Song titles are the first line of each song, because the print only numbers them.
The `{key: ...}` lines are inferred from the chords, they are not in the scan.

Only songs 3, 4, 5, 6, 11 and 16 have chords in the scan.
The other ten are lyrics only, ready for chords to be added.

The chords are handwritten, and a few could be read more than one way.
They are kept as written and marked with a `# Scan check` note in the song file:

| Song | Where | As transcribed | Could also be |
|---|---|---|---|
| 3 | Verses 1 and 2, second chord | `B` | `Bm`, which is what the chorus has at the matching spot. |
| 4 | Chorus, line 3, over ನಮ್ಮ | `D` | The small handwritten D touches the printed letter, so it may not be a chord at all. |
| 5 | Verses 1 and 2, over ಕಾಯುವಾಗ and ಜನನ | `F#` | `F#m`, which is what the chorus has. The one in verse 2 carries a small extra mark. |
| 5 | Verse 2, first chord | `D/Bm` | Written as `D\|Bm`, read as "D or Bm". |
| 6 | Verse 1, line 1 | one `A` over ಲೋಕದಿ | Two `A` marks are written there, the first heavily overwritten. |
| 6 | Verse 1, line 2, over ಸಮಾಧಾನ | `E` | `G`. |
| 16 | Line 2, over ಸಾರು | `Am` then `B7` | The `B7` could be a `D7`, and the two are squeezed together so the exact syllables are a best reading. |

To change one, edit the chord in the song file and rebuild.
`python3 build.py check` lists these notes for the whole book, including songs added later.

## Tests

```bash
python3 -m unittest -v
```

The tests cover the song file parser, chord placement checks, the lint rules, the page output, and that every song in `songs/` and the template build without warnings.
They also cover the import: opening photos and PDFs, comparing two reads, the review page, and accepting or discarding.
Tests that need a package or tool that is not installed are skipped and say which one.

## Licence note

The embedded font is Noto Serif Kannada, used under the SIL Open Font License 1.1.
The licence text is in [theme/fonts/OFL.txt](theme/fonts/OFL.txt).
