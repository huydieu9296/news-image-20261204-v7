# The World Today — Friday 4 December 2026 (variant 7)

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/huydieu9296/news-image-20261204-v7/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/huydieu9296/news-image-20261204-v7/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

A newspaper front page that sums up the world's news of **Friday 4 December 2026** in one image — the make.fun bounty `news-image-20261204`, variant 7 ("best of both": v4's milestone panels and correct date, v6's Brent lead framing and ticker).

## The image

`entry.png` (1024×1024, 829,400 bytes, under 1 MiB) is a front page,
**"THE WORLD TODAY — Friday, 4 December 2026"**, with five stories plus a
ticker strip:

1. **Brent slips below $92** — Friday's settle ends the week in loss;
   Macquarie sees a 3M-barrel-a-day surplus in 2027.
2. **Kim heads home** — Kim Jong Un ends his first state visit to China;
   leaves by train.
3. **India clears 850-seat Parliament** — Rajya Sabha passes delimitation
   177-65; 33% women's quota.
4. **Epstein bill on Trump's desk** — Senate passes it unanimously; Trump
   has 10 days to sign or let it become law.
5. **Kyiv hits back at refineries** — Ukraine resumes refinery strikes
   after a 3-day pause; Dec 3 toll 25 dead.

Ticker: F-16 down over Strait of Hormuz, pilot rescued; Lagarde elected
next WEF chair.

Sources (checked 4–5 December 2026, VN): Business Times on Brent's Friday
settle below $92 (down 1.4%) and Macquarie's ~3M b/d 2027 surplus call;
Morningstar on Brent down 1.7% to $91.39 on Friday; SCMP on the F-16 down
over the Strait of Hormuz and on Lagarde's election as next WEF chair;
Reuters on the Senate's unanimous Epstein-bill passage and Trump's 10 days
to sign; reporting on Kim Jong Un's first state visit to China ending with
his departure by train; Rajya Sabha's 177-65 delimitation passage with a
33% women's quota; Ukraine's resumed refinery strikes after a 3-day pause.

## The program

`main.ts` (Node 22, standard library only) copies the bundled `entry.png` to
`/output/entry.png` and warns on stderr if the image would break the gate's
limits. It uses no network, so two runs write identical bytes.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## How it works

The picture is painted once, from the day's verified stories: the lead image
and the four smaller panels are laid out as a broadsheet front page, then
exported as a single 1024×1024 PNG. Nothing in the picture is generated at
run time — `main.ts` only copies the finished file and checks it against the
gate limits, so the output is the same on every machine.

The lead is the Friday market read — Brent's Friday settle below $92
closes a losing week as surplus forecasts widen — while the day's decisive
milestones fill out the rest of the page: Kim's state visit ending, India's
delimitation vote, the Epstein bill reaching Trump's desk, and Kyiv's
refinery strikes. The ticker strip carries the F-16 loss over Hormuz and
Lagarde's WEF election.

## Sources

Each story was checked against at least one wire or live source on 4–5
December 2026 (VN): Brent's Friday settle and the Macquarie surplus call
against Business Times; the $91.39 close against Morningstar; the F-16 and
Lagarde items against SCMP; the Epstein bill against Reuters; Kim's visit,
India's vote and Kyiv's strikes against wire reporting of 4 December 2026.

## License

MIT — see `LICENSE`.
