# City Work & Income Organizer · ARA 6077

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6077/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6077/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="City Work & Income Organizer logo">

**Register of resumes sent and interviews.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Register of resumes sent and interviews. The demo is offline and deterministic: same input, same output, every time.

- Register company, role, date and channel for every resume: when the phone rings, you know exactly which door is opening.
- Interviews are data too: log what they asked and what you would answer better next time, while it is fresh.
- Progress is information, not pressure: a slower week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60770> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Applications to send** = `30.0`
- **Resumes already sent** = `12.0`
- **Applications sent per week** = `3.0`
- **Weeks of applications** = `4.0`

Outputs:

- **Still to send**: `18.0`
- **Needed per week**: `4.5`
- **Projected sent**: `24.0`
- **Progress so far (%)**: `40.0`

```console
$ ./bin/ara6077 demo
City Work & Income Organizer
{"agent": "ara6077", "name": "City Work & Income Organizer", "inputs": [30.0, 12.0, 3.0, 4.0], "result": [18.0, 4.5, 24.0, 40.0]}
$ ./bin/ara6077 calculate 30.0 12.0 3.0 4.0 1
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6077","port":60770}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers. Unknown routes answer JSON 404, wrong methods on known routes JSON 405, invalid input JSON 400.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, and no income or job-search data leaves this device. It does not guarantee a job or income and is not personalized financial advice; figures are your own estimates. Interviews are data too: log what they asked and what you would answer better next time, while it is fresh.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, variant factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
