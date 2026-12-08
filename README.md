# 🍺 Tavern Tales — a collaborative storytelling realm on Gno.land

**Tales told together, one line at a time, around the tavern fire.**

Tavern Tales is a Gno.land realm built for the **Gnome Tavern Hackathon**
(Gno.land × DoraHacks). Anyone may open a tale with a title and an opening
line; anyone else may continue it — but never twice in a row. The previous
storyteller must pass the mug first. A tale is sealed forever once it
reaches 12 lines. A storyteller board ranks patrons by lines told.

Every line is a real on-chain transaction, and the whole book of tales is
rendered by the realm itself on gnoweb. There is no backend and no
off-chain state. The realm holds no coins and moves no funds — it is a
book, not a bank.

## How it works

| Function | What it does |
| --- | --- |
| `OpenTale(title, opening)` | Starts a new tale; the caller's opening text becomes line 1. Returns the tale ID. |
| `AddLine(taleID, text)` | Appends a line. Rejects if the tale is sealed, the text is empty/over 280 chars, or the caller told the last line. Seals the tale at 12 lines. |
| `Render("")` | The hall: all tales with progress and state. |
| `Render("tale/<id>")` | One tale, line by line, with its storytellers. |
| `Render("board")` | The storyteller leaderboard. |
| `TaleCount` / `LineCount` / `Status` / `TitleOf` / `LinesBy` / `TopStoryteller` | Read-only getters. |

User-supplied titles and lines are neutralized before rendering, so a
patron's line cannot forge markdown structure (headings, links) in the
realm's pages. The realm has **no external package dependencies** — Gno
stdlib only — so it deploys as a single self-contained package.

## Run it locally

Prerequisite: the Gno toolchain, **v1.8.0** (the version this realm is
developed and tested against).

```sh
# Install the toolchain (precompiled binaries, no Go required)
curl -fsSL https://raw.githubusercontent.com/gnolang/gno/master/misc/install.sh | sh -s -- --version v1.8.0
export PATH="$PATH:$HOME/.gno/bin"

# The precompiled binaries look for the Gno stdlibs under GNOROOT.
# Point it at a checkout of the matching release:
git clone --depth 1 --branch v1.8.0 https://github.com/gnolang/gno.git ~/gno-src
export GNOROOT="$HOME/gno-src"

cd realm
gno fmt .
gno lint .
gno test . -v     # 5 tests: open/turn-taking/sealing/guard rails/render
gnodev .          # local devnet + web UI on http://localhost:8888
```

## Deploy (Onyx testnet)

See `PLAN.md` for the full runbook. In short: create a testnet-only key
with `gnokey add`, fund it at <https://faucet.gno.land> (network: Onyx,
chain ID `onyx-1`), re-path the module to your address namespace
(`gno mod init gno.land/r/<your-g1-address>/taverntales`, and update
`selfPath` in `render.gno` to match), then
`gnokey maketx addpkg -pkgpath gno.land/r/<your-g1-address>/taverntales -pkgdir . ...`.

## Layout

```
realm/            the realm package (module gno.land/r/cryptorelic/taverntales)
  gnomod.toml
  taverntales.gno        tale state machine + getters
  render.gno             gnoweb pages ("", "tale/<id>", "board")
  taverntales_test.gno   unit tests
PLAN.md           hackathon plan, submission checklist, deploy runbook
```

## License

MIT
