# Transparent V12 in three.js, written by GPT-6.2

A see-through 60-degree V12 that runs in the browser. One HTML file, with three.js loaded from a CDN; nothing to install or build.

**Live demo:** https://iammonzurul.github.io/transparent-v12/ (press F for the film)

- Firing order 1-12-5-8-3-10-6-7-2-11-4-9: one cylinder fires every 60 degrees of crank, each at its own top dead centre.
- Two overhead camshafts per bank, turning at half crank speed, with four valves per cylinder.
- Press **F** for the 40-second film: the engine builds itself part by part, starts, runs, slows down for a close-up of one cylinder, shuts down and comes apart again. It loops.

## Run it

Serve the folder with any local web server and open `index.html` in Chrome, for example:

```
npx serve .
```

| Key or option | What it does |
|---|---|
| **F** | plays the film |
| **H** | hides or shows the panel |
| `?studio=cool` or `?studio=dark` | a cooler light backdrop, or a dark studio |
| `?labels=film` | part names during the film |
| `?quality=cinema` | a heavy, offline-quality mode for frame-by-frame rendering |

Options combine, for example `index.html?studio=cool&labels=film`.

## How it was made

GPT-6.2 in ChatGPT wrote all of `index.html`; nothing in it was edited by hand. It started from one prompt, `prompts/brief.md`, and `prompts/follow-ups.md` sums up the 7 follow-ups that built on it.

## License

MIT, see `LICENSE`.
