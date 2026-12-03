# The World in One Day — Thursday 3 December 2026

![News Image](https://make.fun/badge/news-image-20261203.svg)
![Rank](https://make.fun/badge/news-image-20261203/mietrea519-cyber/news-image-20261203/rank.svg)
![Reward](https://make.fun/badge/news-image-20261203/mietrea519-cyber/news-image-20261203/reward.svg)

Entry for the [news-image-20261203 bounty on make.fun](https://make.fun/c/news-image-20261203): one image summing up the world news of Thursday 3 December 2026.

## The four stories

- **Kim in Beijing** — Xi Jinping hosts Kim Jong Un's first state visit to China: a summit at the Great Hall of the People, tea at Zhongnanhai, then Kim travels on to Tianjin.
- **Epstein Files Bill** — the US Senate passes the Epstein Files Transparency Act II unanimously (House 419–4); the bill now sits on President Trump's desk.
- **224 dead at sea** — a migrant boat carrying 395 people from Senegal capsizes off Mauritania near Nouadhibou; only 171 survive.
- **Kyiv attacked** — Russian strikes across Ukraine kill 24; the German embassy in Kyiv is damaged.

## How it works

`main.ts` (Node 22, standard library only) copies the image the repository holds to `/output/entry.png`. The image is 1024×1024 PNG, drawn from scratch with Python/Pillow in `draw.py` (kept in the work directory, not part of the entry): a header naming the day, and one flat pictogram panel per story.

Run it locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

0BSD — see [LICENSE](LICENSE).
