# Voices of Advent

Two thousand years of Catholic commentary on the four readings of the **Second Sunday of Advent, Year B (6 December 2026)** — built for [POIDH bounty #1572](https://poidh.xyz/base/bounty/1572) ("Explore 2,000 years of Catholic commentary on Advent readings", Base).

## The readings (verified against the USCCB lectionary)

| Role | Citation |
|---|---|
| First Reading | Isaiah 40:1–5, 9–11 |
| Responsorial Psalm | Psalm 85:9–14 |
| Second Reading | 2 Peter 3:8–14 |
| Gospel | Mark 1:1–8 |

Full texts: <https://bible.usccb.org/bible/readings/120626.cfm>

## What's inside

- **17 verified direct quotations** from 9 distinct voices, spanning the 4th century (Jerome, Augustine, Cyril of Alexandria) to the 21st (Benedict XVI, Pope Francis):
  - Isaiah 40 — 5 (Jerome ×2, Cyril of Alexandria, Aquinas, Pope Francis)
  - Psalm 85 — 4 (Augustine, Bernard of Clairvaux, Aquinas, Benedict XVI)
  - 2 Peter 3 — 4 (Bede, Augustine, Aquinas, Catechism of the Catholic Church)
  - Mark 1 — 4 (Bede, Augustine, Aquinas, Benedict XVI)
- **Era timeline** — every voice placed on one line from c. 347 to 2017.
- **Commentary explorer** — filter all 17 quotations by era (Patristic / Medieval / Modern) and by reading.
- **Threads across the centuries** — the same verse heard by different centuries (e.g. "Prepare the way", "Mercy and truth meet", "A thousand years as one day").
- **Methodology** — how the readings were identified, how each quotation was verified, quote-vs-summary rules, the Psalm 85/84 numbering trap, and what was checked and dropped.

## Verification standard

Every quotation on the site was copied verbatim (≤50 words each) from a page actually opened on 2026-11-29 — New Advent, CCEL, vatican.va, SermonIndex, EWTN Library, ecatholic2000. Nothing is invented. Where a quotation is a quote inside a compilation (Aquinas quoting Bede, Aquinas quoting Theophylact, Bernard as quoted by Neale), the card says so. Five candidates were checked and rejected rather than included unverified (see Methodology, and `research/` in the working notes).

Key verses are quoted from the Douay-Rheims Bible (public domain). The readings at Mass use the New American Bible — see the USCCB link above.

## Run it

Any static host works — no build step, no external dependencies:

```sh
python3 -m http.server --directory site
# open http://localhost:8000/
```

## Files

- `index.html` — the whole app (renders `data.json`)
- `data.json` — all readings, commentaries, threads, and sources, with URLs
- `README.md`, `LICENSE` (MIT)

## License

MIT. Scripture key verses are Douay-Rheims (public domain). Commentary quotations remain © their sources as linked; short excerpts are reproduced for commentary and study.
