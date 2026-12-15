# 🪷 "I love you" in 124 languages: a lotus drawn with code

A Three.js animation by **CodeFluxa**. About 19,000 words in 124 languages form a blooming lotus. A storm of giant words flies in, flows across the petals, and swirls around the camera. A fake editor panel types each language's line while counters count up.

![preview](preview.jpg)

## Run it

You need a browser (Chrome, Edge or Firefox) and Python (or any static web server).

```bash
git clone https://github.com/<your-username>/codefluxa-lotus.git
cd codefluxa-lotus
python -m http.server 8000
```

Open <http://localhost:8000/> . The 25 s animation loops. Add `?dur=40` to change the length.

> Double-clicking `index.html` will not work: browsers block module imports from `file://`.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole animation: lotus geometry, word storm, code panel, counters |
| `three.module.min.js` | Three.js r170, local copy, no internet needed |

## Make it yours

Open `index.html` and search for:

- `const PROGS=` : the 124 languages and their "I love you" text. Add or change entries.
- `RINGS` / `BLOOM` : when each ring of petals opens.
- `BIGNAMES` : which languages show up as the giant flying words.
- `REG` : how fast the language counter counts up.

## Notes

- The translations were written from memory. If you spot a mistake in your language, please open an issue or a pull request. Corrections are very welcome.
- Made with Three.js (MIT licence).

## Licence

MIT. Free to use and remix; a tag @codefluxa is appreciated.
