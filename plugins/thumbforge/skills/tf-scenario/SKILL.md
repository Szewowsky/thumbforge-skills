---
name: tf-scenario
description: >-
  Turn a video scenario or transcript into thumbnail concepts with the thumbforge
  CLI. Use when the user has the script/transcript of a video and wants
  thumbnail ideas from it — "/tf-scenario", "mam scenariusz, zrób miniatury",
  "z tego transkryptu zrób thumbnail". Needs the script text in hand.
argument-hint: "<scenario text or file> [--preset <id>]"
allowed-tools: Bash, Read
---

# tf-scenario

Scenario/transcript → concepts → (separately) generated thumbnails → preview grid.

**The analysis is done in-context, by you, for free.** You already hold the
transcript in context, so you reason over it directly — that beats the paid
`analyze-transcript` CLI extractor on quality, handles the full text (no shell argv
limit), costs nothing, and never hits a free-tier rate wall. The paid
`analyze-transcript` command stays available as a **fallback** (headless/automation,
or when the transcript isn't in context). Image generation is **always** a separate
paid stage with its own consent.

## Not for

- A plain topic with no scenario → `tf-generate`.
- Extracting the content of a YouTube URL or local media file → suggest
  `/tf-transcript`; never invoke it automatically.
- Cloning a competitor's thumbnail → `tf-reverse`.

## Step 0 — Bootstrap thin-first

Run `thumbforge --help` (free). If it fails: „Uruchom aplikację Thumbforge; CLI instaluje się samo, a w razie potrzeby użyj tray → Zainstaluj CLI.”
Then follow the shared [Bootstrap thin-first contract](../thumbforge/SKILL.md#step-0--bootstrap-thin-first); do not inspect repo files or guess a machine path before the handshake.

Triple lock for each real generation (step 3): env `THUMBFORGE_ALLOW_PAID_CALLS=1`
(inline, never `export`) + `--confirm` + dry-run-first. Consent is per-call. The
running app owns the configured keys; do not inspect or source secret/config
files. Full rules: `../thumbforge/references/paid-call-protocol.md`.

## Workflow

### 1. Read the scenario (free)

If the user pasted the text, use it. If they pointed at a text file, `Read` it — the
full text, no truncation. A video URL or media file is not scenario text. Route by
intent: content/scenario of the film → suggest `/tf-transcript`; visual appearance of
an existing thumbnail → `/tf-reverse`. Never invoke `/tf-transcript` automatically.

### 2. Discover this account's inventory (free — BEFORE you propose)

Proposing from memory or the static archetype map hides this account's own custom
presets/styles. So discover the live set first — these are the **only** ids you may
put in the concept table:

```bash
thumbforge list-presets    # built-in + custom archetypes (custom prints its fork base)
thumbforge list-styles     # TEXT / BACKGROUND / RECIPE ids (built-in + custom)
thumbforge list-refs       # face / icon / screen / inspiration refs that exist
```

Full rule (how to consume the output, built-in vs custom, batch format):
`../thumbforge/references/discovery-contract.md`.

If refs are not obvious from the list, use `thumbforge list-refs` as the
thin-client index and inspect the relevant `_thumb.png` previews before putting
them in a concept. In repo/dev only, you may also run
`pnpm cli refs:contact-sheet --category <category> --out <dir>`. Pick by visible
content — face, logo, UI, style — not by filename/display name alone.

### 3. Analyze in-context → concepts (free, DEFAULT — no consent needed)

You are the analyzer. Do it yourself, in context:

1. **Condense the scenario** to its essence: the hook, the core promise, the few
   beats that actually sell the click. This short version is what the user reviews.
2. **Propose ~4 DIVERSE concepts**, applying the craft rules and avoiding the traps:
   - `../thumbforge/references/thumbnail-craft.md` — layout, text, archetype→preset
     map (reasoning only — pick the real id from step 2), hooks, continuity toolkit.
   - `../thumbforge/references/gotchas.md` — what kills a thumbnail.
   - Concepts should differ in angle/composition, not be four phrasings of one idea.
   - **Every `preset`, style, and ref id you cite must have appeared in step 2's
     lists** (fold custom presets in via their fork base).
3. **Pick references** per the continuity toolkit (face = `character-primary`, brand
   logo = `icon`, previous episode's final = `inspiration`, UI shot = `screen`) from
   the `list-refs` output and visual preview; add assets via **/tf-assets** if
   missing.

Present the concepts as a table so the user can pick/refine before any spend (the
`topic` is shared across the batch, so it's stated once above the table, not per row):

| # | preset | visible_text + text-style | refs | risk | est. cost |
|---|--------|---------------------------|------|------|-----------|

Use `thumbforge cost-estimate --model <model> --refs <liczba-referencji-konceptu>` (free) to fill
the cost column for each concept; `--refs` is the number of references per call,
not paths, and their cost is part of the estimate. `cost-estimate` nie
czyta Ustawień, więc podaj `--model` modelu, którego użyje Run (model z Ustawień
pokazuje darmowy dry-run). `cost-estimate` liczy tylko podane `--refs` i nie wie o Twarzy profilu: czy koncept bez jawnych referencji dostanie twarz, mówi dopiero linia `twarz profilu:` dry-runu (jeden z pięciu stanów, tylko `dołączona` dodaje zdjęcie i jego koszt), więc kolumna jest tylko orientacyjna.
Kwotę do zgody i wynik twarzy bierz z planu (dry-runu) każdego konceptu, nie z `cost-estimate`. Respect the channel's
own wording/voice — ask if unsure; don't impose a house style.

### 4. Generate concepts (PAID — separate stage, per-call consent)

This is its own paid stage. Either hand the chosen concepts to **/tf-generate**, or
run them here under the triple lock. Cost-smart shape:

- **Round 1:** the ~4 concepts at a quality chosen from the selected model's
  registry entry (usually `medium` for comparison).
- **Final:** the chosen winner at a quality chosen from that same `inventory`
  catalog; the catalog shows client models and is not proof of account access.
  Sunburst and Flare (2.5 and 2.6) each additionally offer `xhigh`, `max`, and `auto` when
  listed (`auto` is orientational, not a guaranteed cost ceiling). If the user
  already supplied model/quality, preserve it and let the dry-run validate the
  target before a paid call.

**Model i jakość:** domyślnie model z Ustawień aplikacji. Bez `--model`
i `--provider` cienki klient bierze go z Ustawień, a dry-run drukuje
`model: <dostawca>/<model> (<jakość>, źródło: ustawienia aplikacji)`; dev CLI
drukuje `plan: <dostawca>/<model> @ <jakość>`. Na prośbę usera (np. „na Nano
Bananie”) weź inny model z katalogu `thumbforge inventory`, np.
`--model gemini-nano-banana-2.1` bez `--provider`: dostawcę CLI bierze z katalogu,
a dry-run pokazuje `źródło: flaga`. Jakość to jeden z tierów wybranego modelu
w katalogu. Drabinka `gemini-nano-banana-2.1`:
- `low` - 1K, myślenie minimal: najtańsze szybkie szkice.
- `medium` - 1K, myślenie medium: domyślna jakość, ustawienie zalecane przez Google.
- `high` - 1K, myślenie high: lepsze trzymanie się promptu.
- `xhigh` - 2K, myślenie high: ostrzejszy obraz i RAW 2K.
- `max` - 4K, myślenie high: RAW 4K, najdroższy tier.
Wśród modeli Google domyślny jest `gemini-nano-banana-2.1`.
Drabinka `gemini-nano-banana-3` (Nano Banana 3):
- `low` - 1K, myślenie minimal.
- `medium` - 1K, myślenie medium: domyślna jakość modelu.
- `high` - 1K, myślenie high.
- `xhigh` - 2K, myślenie high.
Drabinka `gemini-3-pro-image` (Nano Banana Pro):
- `1k-2k` - 2K: domyślna jakość modelu.
- `4k` - 4K.
**Kiedy który:** bez prośby usera zostań przy modelu z Ustawień. Nano Banana 3
bierz na prośbę usera albo do porównania z modelem domyślnym; `high` i `xhigh`
kosztują wyraźnie więcej przez myślenie (thinking). Nano Banana Pro tylko na
wyraźną prośbę: najdroższy z tych trzech przy domyślnej jakości, a `4k` daje 4K.
Kwotę do zgody podaje plan (dry-run każdego konceptu, w MCP plan `tf_generate`), nie skill; `cost-estimate` (MCP: `tf_cost_estimate`) służy tylko do porównania modeli przed dry-runem.
„Nano Banana 3 Pro” nie istnieje; najbliższy jest Nano Banana Pro (`gemini-3-pro-image`).

**Slug odcinka:** przed dry-runem zaproponuj 2-4 słowa z roboczego tytułu odcinka
(ASCII, małe litery, myślniki, max 30 znaków, np. `codex-sdk`) i pokaż slug
w podsumowaniu dry-runu przed płatnym wywołaniem, żeby user mógł go zmienić
jednym słowem. Katalog to `$HOME/Downloads/<slug>`: każda komenda odkładająca PNG
dostaje `--out "$HOME/Downloads/<slug>" --out-name <slug>`, a
kolejne rundy odcinka używają tego samego sluga i katalogu (numeracja idzie
dalej, bez podkatalogów rund).

**Batch-first.** The four concepts differ in preset/text/refs, so generate them as
ONE logical Run with `--concepts-file` — not a loop of single `generate` calls.
The CLI may split that Run into review-sized sessions of ≤4 images and prints a
combined `/sessions/batch/<runId>` review URL. One dry-run + one consent covers
the whole batch. Write the concepts (ids from step 2) to an absolute JSON file
per `../thumbforge/references/discovery-contract.md`, then:

```bash
THUMBFORGE_ALLOW_PAID_CALLS=1 thumbforge generate \
  --topic "<shared topic>" --concepts-file /abs/path/concepts.json \
  --provider <dostawca z planu> --model <model z planu> --quality <jakość z planu> \
  --out "$HOME/Downloads/<slug>" --out-name <slug> \
  --confirm-profile-face <wartość z podpowiedzi dry-runu> \
  --confirm
```

`--confirm-profile-face` przypina wynik Twarzy profilu z dry-runu: przy pliku konceptów
lista po przecinku, po jednej wartości (id twarzy albo `none`) na koncept; szczegóły
w `../thumbforge/references/paid-call-protocol.md`.

The thin client requires the absolute `--out <absDir>` export directory; only
verified repo/dev mode may omit it and use separate dev storage. Do płatnego
wywołania zawsze dodaj `--provider`, `--model` i `--quality` z linii planu dry-runu,
także gdy model pochodzi z Ustawień: bez nich cienki klient bierze model z Ustawień
w chwili startu. Kopie lądują jako `<slug>-<n>.png`
w kolejności konceptów, a CLI wypisuje przy każdym obrazie linię
`<plik> -> koncept <k>, <preset>, wariant <w>, sesja <id>`: pokaż ją jako tabelę.

`provider`/`model`/`quality`/`topic` are global (shared by the batch); per-concept
`preset`/`visibleText`/`textStyle`/`glowColor`/`refs` live in the JSON. Dry-run first
(no `--confirm`), show the plan with its cost, model, quality and the `twarz profilu:` line of each concept, wait for the user's yes *this turn*.
Kod nie porównuje kwoty z zaakceptowaną: CLI czyta plik konceptów od nowa przy starcie, więc inne `quantity` albo zmiana Ustawień po dry-runie może dać inną kwotę bez odmowy. Startuj zaraz po zgodzie; po zmianie pliku konceptów albo Ustawień zrób nowy dry-run i poproś o zgodę od nowa.
For a single concept, a plain `--preset` call is fine.

### 5. Preview grid (ALWAYS, for 2+ images)

When you run the batch **here** (not via /tf-generate, which already does this),
ALWAYS compose a review grid of the finals and open it right after the run — the
user expects one side-by-side preview of the variants every time:

```bash
thumbforge grid <sessionId> --out "$HOME/Downloads/<slug>" --out-name <slug>
```

> **Recovery after a client-side timeout.** Batch 4 wariantów w wysokiej jakości
> może przekroczyć okno pollingu cienkiego klienta: CLI drukuje „Sesja … nadal ma
> status pending”, a aplikacja generuje dalej. Finały nie przepadają i nie
> odpalasz drugiego płatnego calla: uruchom wydrukowane
> `thumbforge resume <sessionId> --out "$HOME/Downloads/<slug>" --out-name <slug>`
> (darmowe, kopie numerują dalej), złóż grid jak wyżej albo pobierz jeden plik
> wydrukowaną linią
> `thumbforge fetch-media /api/media/generations/<sessionId>/<plik>.png --out "<plik z podpowiedzi>" --no-overwrite`.

Use the `sessionId` printed by the paid run. `grid` is **free** (no model call)
and writes one PNG from the server's final images as `<slug>-grid-<n>.png` next
to the copies. Skip the grid only for a **single** image. Surface the grid path
when you deliver the session id + finals.

## Fallback — paid `analyze-transcript` (headless / transcript not in context)

Use this only when you genuinely cannot read the transcript into context (headless
automation), or you explicitly want the CLI extractor. It infers one preset's slot
values, so it **requires `--preset`**. Dry-run first (free — shows which slots will
be inferred), then the paid run:

```bash
THUMBFORGE_ALLOW_PAID_CALLS=1 thumbforge analyze-transcript \
  --text "<scenario>" --preset <id> --confirm
```

- **Long transcripts are fragile through `--text`** (shell argv: escaping + length).
  Condense before passing — which is exactly why in-context analysis is the default.
- Default extractor is `gemini-3.5-flash-lite` (free-tier — may `429`; pass `--model`).
- This infers slots only; the image is still a separate `generate` run.

## Load-bearing rules

- **Discover before you propose.** Every preset/style/ref id in the concept table
  comes from step 2's `list-*` output, including this account's custom presets/styles
  — never from the static archetype map alone. See `discovery-contract.md`.
- **Visual refs before concepts.** If a category has several plausible refs, inspect
  the thumbnails and skip misleading crops. A named-person ref is not automatically
  a good face ref.
- **Concepts ≠ images.** Generation is always its own paid stage.
- **Each paid stage = its own consent.** analyze→generate is two stages; one yes
  never authorizes the next. One batch generate = one consent for that batch.
- **Batch the round, don't loop.** >1 concept → one `--concepts-file` session, not N
  single `generate` calls.
- **Don't hand-build prompts or reorder slots** — the resolver owns prompt assembly.
- **The headline complements the title, doesn't repeat it** (see craft §8).

## Flags — `analyze-transcript` (confirm with `thumbforge analyze-transcript --help`)

| Flag | Use |
|---|---|
| `--text <scenario>` | the scenario/transcript text (the only input channel) |
| `--preset <id>` | preset whose slots to infer — **required** |
| `--model <id>` | extractor model (default `gemini-3.5-flash-lite`) |
| `--confirm` | spend money (also needs the env) |

`analyze-transcript` has no `--out` and no file/stdin input — only `--text`.

## Errors

See `../thumbforge/references/troubleshooting.md`. `429` → Google free-tier wall on
the default extractor; pass `--model` or use in-context analysis instead. Missing
`--preset` → the fallback command needs one; pick a preset first.

## Cienki klient (tester) i tryb dev

Komendy w tym skillu wołają domyślnie **`thumbforge`** — cienki klient HTTP.
`pnpm cli <komenda>` wolno użyć tylko w dev-mode wykrytym wspólnym kontraktem po
manifeście `package.json` z `name === "thumbforge"` w cwd.

Które komendy ma cienki klient, a które są repo/dev-only, mówi [sekcja routera](../thumbforge/SKILL.md#cienki-klient-tester-i-tryb-dev).
Modele sprawdzaj przez `thumbforge inventory` zamiast repo/dev-only `list-models`.
