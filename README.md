# Wordle for Two

A pocket-sized Wordle clone for two people. One picks a 5-letter word, the other tries to guess it. No daily puzzle, no streaks, no leaderboard — just a tiny private game you can text back and forth with your partner.

**▶ Play it:** <https://dmerrick.github.io/wordle-for-two/>

## How it works

1. **Picker** opens the site, types a 5-letter word, clicks **Generate link**, copies the URL it spits out.
2. **Picker** sends the URL to their partner (text, email, Discord, whatever).
3. **Partner** clicks the link and tries to guess the word in 6 attempts. Green / yellow / gray feedback works like real Wordle.
4. After the round, the partner gets the familiar emoji recap and a **Send one back** button so the roles swap.

The picked word is hidden in the URL behind a layer of XOR + base64 obfuscation, so a glance at the link won't spoil the answer in iMessage previews or link cards.

## A note on privacy

This is **honor-system obfuscation, not encryption.** Anyone willing to open browser devtools can read the answer out of the URL — the obfuscation key is right there in the source. Don't pick anything you'd hate the recipient to be able to peek at if they wanted to.

## Run it locally

The whole app is a single HTML file with no build step or dependencies. To run without GitHub Pages:

```sh
git clone https://github.com/dmerrick/wordle-for-two.git
cd wordle-for-two
open index.html   # or just double-click it
```

A heads-up about local mode: the share link the picker generates points to whatever URL the picker is running from. If they're running `file:///…/index.html`, the link won't work for anyone else. Use the hosted version (or a quick `python3 -m http.server`) if both partners are on different machines.

## Project layout

- **`index.html`** — the entire app. HTML, CSS, and JS are all inline.
- **`words.js`** — two embedded `Set`s of 5-letter words:
  - `ANSWERS` (~1,300) — common words that don't trip the "uncommon word" warning when picking.
  - `VALID` (~16,000) — every recognized 5-letter English word; both picker and guesser are validated against this.
- **`LICENSE`** — MIT.

## Refreshing the word list

`words.js` was generated once and committed. To regenerate it from upstream sources:

```sh
cd /tmp
curl -sSL https://raw.githubusercontent.com/dwyl/english-words/master/words_alpha.txt \
  | tr -d '\r' | grep -E '^[a-z]{5}$' | sort -u > valid-5.txt
curl -sSL https://raw.githubusercontent.com/first20hours/google-10000-english/master/google-10000-english-usa-no-swears.txt \
  | grep -E '^[a-z]{5}$' | sort -u > common-5.txt
comm -12 valid-5.txt common-5.txt > answers-5.txt

{
  echo "// Word lists for Wordle for Two."
  echo "// Sources: dwyl/english-words (Unlicense) + first20hours/google-10000-english (MIT)."
  echo "// Regenerate with the recipe in README.md."
  echo
  echo -n "const ANSWERS = new Set(["
  awk '{printf "\"%s\",", $0}' answers-5.txt | sed 's/,$//'
  echo "]);"
  echo
  echo -n "const VALID = new Set(["
  awk '{printf "\"%s\",", $0}' valid-5.txt | sed 's/,$//'
  echo "]);"
} > /path/to/wordle-for-two/words.js
```

## Acknowledgements

- 5-letter word list distilled from [dwyl/english-words](https://github.com/dwyl/english-words) (Unlicense) and [first20hours/google-10000-english](https://github.com/first20hours/google-10000-english) (MIT).
- The whole UX is shamelessly cribbed from [Wordle](https://www.nytimes.com/games/wordle/index.html).

## License

MIT — see [`LICENSE`](LICENSE).
