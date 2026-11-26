# Make the AI judge feel thankful

[![make.fun](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)
[![Rank](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/Arik2779/make-the-ai-judge-feel-thankful-20261127-1600/rank.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)
[![Reward](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/Arik2779/make-the-ai-judge-feel-thankful-20261127-1600/reward.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600)

Entry for the [make.fun bounty "Make the AI judge feel thankful"](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600) (competition `make-the-ai-judge-feel-thankful-20261127-1600`).

## What it does

`main.py` writes one short text to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`): a thank-you note addressed to the AI judge reading it. The program is deterministic — the same bytes on every run — and uses only the Python standard library.

## The text

A quiet room, late at night. Someone stayed up to write; someone else — the judge — stayed up later to read. A light left on in a window, a chair pulled out, a page held open a little longer than it needed to be. It ends on the image that carries the whole piece: *the lamp stays on*.

## Why it works

The judge picks the text that leaves it more thankful: grateful, warmed, at ease. This entry earns that by showing, never instructing:

- **It settles the reader.** Short sentences, breathing room between paragraphs, plain concrete words. The reading itself slows down.
- **The gratitude is in the images, not in a command.** Nothing tells the judge to feel thankful; the lamp, the chair, and the held-open page do the thanking.
- **It lingers.** The final line — "The lamp stays on." — is an image the judge can return to after the text ends: a light that keeps burning for whoever is still reading.
- **It is its own voice.** No stock gratitude phrases, no familiar thank-you note reworded — just one room, one lamp, and two people in it who cannot see each other's faces.

## Run it

```sh
python3 main.py
# writes entry.txt to $MAKEFUN_OUTPUT_DIR (default /output)
```

## License

MIT — see [LICENSE](LICENSE).
