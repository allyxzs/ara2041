# ARA 2041 · Decontamination Robot Lab

[Português](README.pt-BR.md) · [Español](README.es.md)

![demo](assets/demo.gif)

<img src="assets/logo.svg" width="96" alt="logo">

**Map the hot zone before any robot rolls in.**

A local-first ARA agent. It runs only on your machine, with zero dependencies and no external network.

## What it does

Plan hazardous-cleanup robot missions zone by zone: contamination, coverage, battery and shielding turn into a readiness score with exclusion flags.

## How scoring works

Each item is scored 0–100 as a weighted mean of its four metrics (inverted metrics count as `100 − value`). Bands: ≥80 excellent, ≥65 good, ≥50 watch, below that critical. Any metric whose effective value is under 40 is flagged.

Contamination 30% (inv.), Coverage 30%, Battery 20%, Shielding 20%.

## Demo (deterministic, offline)

`./bin/ara2041 demo` — fixed fictional data, same output every run:

| Cleanup zones | Contamination | Coverage | Battery | Shielding | Score | Band |
|---|---|---|---|---|---|---|
| North Bay | 82 | 64 | 71 | 58 | **50.4** | Watch |
| Solvent Store | 64 | 78 | 83 | 72 | **65.2** | Good |
| Reactor Annex | 91 | 52 | 66 | 49 | **41.3** | Critical |
| Loading Dock | 38 | 88 | 90 | 81 | **79.2** | Good |
| Waste Pit | 76 | 59 | 54 | 63 | **48.3** | Critical |
| Clean Corridor | 22 | 94 | 95 | 88 | **88.2** | Excellent |

## Screenshot

![print](assets/print.png)

## Chart

![grafico](assets/grafico.svg)

## Run it

```sh
./bin/ara2041 demo
./bin/ara2041 assess exemplo/items.json
./bin/ara2041 grafico assets/grafico.svg
./bin/ara2041 serve          # http://127.0.0.1:20410
./bin/ara2041 --version
```

The web interface is trilingual (EN/PT/ES) with a visible selector; English is
the default and your choice is saved in `localStorage`.

## API

- `GET /api/health` → `{"ok":true,"agente":"ara2041","porta":20410}`
- `GET /api/demo` → scored demo items as JSON
- `POST /api/assess` with `{"items":[{"name":"…", …metrics 0–100}]}` → scored result

## Tests

```sh
make check   # tests (incl. EN/PT/ES i18n) + deterministic chart diff + demo + example
```

## Privacy

The server binds only to `127.0.0.1`. No account, no telemetry, no CDN, no external requests: your inputs never leave this machine.

## Honest limits

Honest limits: this lab only reasons over numbers you type. It does not measure radiation or chemicals, does not replace hazmat professionals or official exclusion-zone rules, and the demo zones are fictional.

## License

MIT © 2026 allyxzs — see [LICENSE](LICENSE).
