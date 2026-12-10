# thumbforge CLI — command map

**The authoritative flag reference is `thumbforge <command> --help`** — it is
generated from code and never drifts. This file is a thin map (command → purpose
→ where to get flags). Do not memorize flag tables here; run `--help` when you
need exact flags.

Run the initial handshake from any directory: `thumbforge --help`. Use `pnpm cli`
only for commands marked repo/dev-only and only after the shared manifest check;
their flags come from `pnpm cli <command> --help`, because the thin client answers
`thumbforge <command> --help` for them with the repo/dev-only message and exit 1.

| Command | Paid? | Needs `--out`? | Purpose | Flags |
|---|---|---|---|---|
| `list-models` | no | no | repo/dev-only image models + pricing (thin: `inventory`) | `--help` |
| `list-presets` | no | no | built-in + custom presets | `--help` |
| `list-styles` | no | no | text / background / recipe styles (built-in + custom) | `--help` (`--type text\|background\|recipe`) |
| `list-expressions` | no | no | built-in + custom expression bricks and preset defaults | `--help` |
| `list-refs` | no | no | reference images on disk | `--help` (`--category`) |
| `inventory` | no | no | one-shot overview: presets + styles + expressions + models + refs | `--help` |
| `spend` | no | no | spend breakdown by provider, model and operation | `--help` (`--since`) |
| `doctor <sessionId>` | no | no | diagnose provider attempts, durations, ref formats and failed spend | `--help` |
| `profile:list` | no | no | list channel and series profiles | `--help` |
| `profile:current` | no | no | show the active profile | `--help` |
| `profile:create` / `profile:update` / `profile:delete` / `profile:reset` / `profile:switch` | no | no | repo/dev-only: channel and series tree and the active profile | `--help` |
| `profile:assign` / `profile:unassign` | no | no | repo/dev-only: override a profile's preset, style or expression assignments | `--help` |
| `profile:export` / `profile:import` | no | no | repo/dev-only: move a whole profile as Markdown (not `brand:import`) | `--help` |
| `brand:import <file>` | no | no | import a profile design.md | `--help` (`--profile`, `--overwrite`) |
| `brand:analyze` | **yes** | no | derive a brand design from 2-12 thumbnails | `--help` (`--file`, `--image`, `--profile`, `--confirm`) |
| `list-sessions` | no | no | repo/dev-only past generation sessions (thin client: Historia w aplikacji) | `--help` |
| `sessions:prune-stale` | no | no | repo/dev-only: mark stale pending sessions as failed (dry-run until `--confirm`) | `--help` (`--older-than-minutes`, `--confirm`) |
| `cost-estimate` | no | no | estimate batch cost (no provider call; cost is preset-independent) | `--help` (`--count`, `--model`, `--quality`, `--provider`) |
| `generate` | **yes** | thin: yes; dev: opt (export) | generate thumbnails (single or batch) | `--help` (`--visible-text`, `--title`, `--text-style`, `--text-color`, `--glow-color`, `--background-style`, `--expression`, `--concepts-file`, `--out-name`, `--no-profile-face`, `--confirm-profile-face <id, none albo lista>`) |
| `grid` | no | yes (`--out`) | session grid or Grid Runu | `--help` (`<sessionId>` / `--batch`, `--out-name`) |
| `preview <sessionId>` | no | yes (`--out`) | YouTube feed mockup PNG of a session image with a title (no model call) | `--help` (`--title`, `--channel`, `--duration`, `--theme dark\|light`, `--image`, `--avatar <file\|url>`) |
| `resume <sessionId>` | no | yes | thin: dokończ pobieranie sesji po timeoucie klienta | `--help` (`--out-name`) |
| `retry-image` | **yes** | yes (real run) | thin: ponów jeden nieudany wariant sesji | `--help` (`--session`, `--index`, `--out-name`) |
| `cancel <sessionId>` | no | no | stop further provider calls for an active generation | `--help` |
| `fetch-media <mediaPath>` | no | yes (file) | thin: pobierz jeden plik `/api/media` | `--help` (`--no-overwrite`) |
| `mcp` | no (płatne narzędzia za zgodą) | no | thin: lokalny serwer MCP po stdio (9 narzędzi, skille jako prompts); `mcp install --print claude\|codex\|gemini` drukuje komendę podłączenia i niczego nie zapisuje | `--help` (`--read-only`; install: `--print`, `--allow-paid`, `--name`, `--command`) |
| `reverse` | **yes** | no | analyze a competitor thumbnail → preset | `--help` (`--url`/`--file`, `--context`, `--apply`) |
| `reverse:contract` | no | no | print the analysis contract for a conversation model | `--context` |
| `reverse:import <file>` | no | no | validate a JSON analysis and save selected parts (preset / background / text / expression) | `--help` (`--save-preset [name]`, `--hidden`, `--save-background`, `--save-text`, `--save-expression [name]`) |
| `analyze-transcript` | **yes** | no | infer slot values from a scenario | `--help` (`--text`, `--preset`) |
| `analyze-titles` | **yes** | no | turn 1-3 title candidates into thumbnail concepts | `--help` (`--title`, `--titles-file`, `--context`) |
| `eval` | **yes** | yes (real run) | repo/dev-only: golden-set eval | `--help` |
| `retry` | **yes** | yes (real run) | repo/dev-only: re-run a session (obrazy do historii, do `--out` tylko kopie) | `--help` (`--session`, `--out-name`) |
| `edit` | **yes** | yes (real run) | instruction-edit an image | `--help` (`--session`, `--image`, `--provider`, `--model`, `--quality`, `--out-name`) |
| `config-set` | no | no | repo/dev-only: store an encrypted API key (thin client: Ustawienia) | `--help` (`--provider`, `--key`) |
| `upload-ref` | no | no | add a reference image | `--help` (`--file`, `--category`, `--name`) |
| `rename-ref <id>` | no | no | rename a reference display label (empty clears it) | `--help` (`--name`) |
| `move-ref <id>` | no | no | move a reference to another category | `--help` (`--category`) |
| `delete-ref <id>` | no | no | delete a reference image from the library | `--help` |
| `refs:rethumb` | no | no | repo/dev-only: rebuild reference `_thumb.png` previews | `--help` (`--category`) |
| `refs:audit` | no | no | repo/dev-only: check reference magic bytes; `--heal` repairs in place and keeps paths and ids | `--help` (`--heal`) |
| `refs:contact-sheet` | no | yes (`--out`) | repo/dev-only: labeled visual sheet for reference selection | `--help` (`--category`, `--out`) |
| `generations:rethumb` | no | no | repo/dev-only: create missing generation thumbnails | `--help` |
| `preset:slots` | no | no | repo/dev-only: a preset's slots (built-in or custom) | `--help` |
| `preset:show` | no | no | a preset's 6 spec blocks; `--block` emits one raw block | `--help` (`--block`) |
| `preset:create` | no | no | fork a built-in/custom into a custom preset | `--help` (`--from`, `--name`, `--*-style`, `--default-expression`, `--glow-color`, `--*-file`) |
| `preset:edit` | no | no | edit a custom preset (name / styles / blocks) | `--help` (`--name`, `--*-style`, `--default-expression`, `--glow-color`, `--*-file`) |
| `preset:preview` | no | no | repo/dev-only: replace a custom preset grid cover | `--help` (`--from`) |
| `preset:delete` | no | no | repo/dev-only: soft-delete a custom preset | `--help` |
| `style:create` | no | no | author a text/background style | `--help` (`--type`, `--from`, `--sentence`, …) |
| `style:edit` | no | no | edit a custom style (full-input merge) | `--help` |
| `style:delete` | no | no | soft-delete a custom style | `--help` |
| `expression:create` | no | no | author a custom expression (mina/poza) | `--help` (`--label`, `--face-fragment`, `--pose-fragment`) |
| `expression:edit` | no | no | edit a custom expression | `--help` |
| `expression:delete` | no | no | soft-delete a custom expression | `--help` |
| `lesson:list [presetId]` | no | no | list channel lessons | `--help` (`--profile`) |
| `lesson:add <presetId>` | no | no | add a lesson to a preset | `--help` (`--text`, `--profile`) |
| `lesson:edit <id>` | no | no | edit a lesson by stable id | `--help` (`--text`) |
| `lesson:delete <id>` | no | no | hide a built-in lesson or delete a custom one | `--help` |
| `lesson:restore-seeds` | no | no | restore all built-in lessons | `--help` |

Notes:
- Stale names that DON'T exist: `list`, `cost`. Use `list-presets`/`list-models`/
  `list-refs` and `cost-estimate`. `list-sessions` is a real name, but only on
  `pnpm cli` (repo/dev); the thin client has no such command.
- Paid commands (`generate`, `reverse`, `analyze-transcript`, `analyze-titles`, `brand:analyze`, `eval`, `retry`,
  `retry-image`, `edit`) need the triple lock - see `paid-call-protocol.md`.
- `edit` resolves the selected image's saved target, then the session for legacy NULL metadata;
  `--provider`, `--model`, and `--quality` are one-edit overrides and persist on the new version.
  `thumbforge edit --help` describes flags accepted by the thin client, while `thumbforge inventory`
  shows the client model catalog. Inventory alone does not prove
  account access or edit support in an older app. The edit dry-run is the live capability check and
  refuses an older app before a positive plan or POST. Documentation recommendation: Sunburst for
  precise edits, Flare for fast daily iterations. An override model is the source image's model
  or its successor, Sunburst or Flare (2.5 or 2.6), or Nano Banana 3 (`gemini-nano-banana-3`,
  `low`..`xhigh`). `gemini-nano-banana-2.1` and Nano Banana Pro (`gemini-3-pro-image`, `1k-2k`
  or `4k`) are not alternate targets: they accept an image from that same model or from a retired
  ID they succeed (an image from `gemini-3-pro-image-preview` accepts `gemini-3-pro-image`).
- `--out` is **optional** for `generate` only in the verified **dev CLI** (export policy, ADR
  0005): omit it and the images still land in `public/generations`; pass it to
  ALSO copy the finals there. In **thin-client mode** (installed launcher → running
  app) `--out` is **REQUIRED** for `generate` — the CLI can't reach the app's
  userData, so omitting it errors `--out <absDir> jest wymagany`. It also stays
  **required** for `grid`, `preview`, `resume`, the real run of `retry`, `retry-image`,
  `edit`, and `eval`. `reverse` and `analyze-transcript` have no `--out`.
- **Slug odcinka (`--out-name <slug>`):** każda komenda odkładająca PNG do `--out`
  (`generate`, `retry`, `retry-image`, `edit`, `resume`, `grid`, tam gdzie dany CLI ją ma)
  dostaje `--out "$HOME/Downloads/<slug>" --out-name <slug>`. Kopie lądują płasko jako
  `<slug>-<n>.png`, od największego numeru w katalogu + 1, i nigdy nie nadpisują pliku;
  grid do tego katalogu to `<slug>-grid-<n>.png`. Bez `--out-name` prefiks to 3 pierwsze
  słowa tematu; `--out-name` bez `--out` daje jedno zdanie ostrzeżenia i żadnej kopii.
  Kolejne rundy odcinka używają tego samego sluga i katalogu, bez podkatalogów rund.
- `list-refs` prints `/references/<category>/<id>.png` paths — feed those to
  `--refs`.
- `refs:rethumb` is free and repo/dev-only (`pnpm cli`): it rebuilds display
  thumbnails only and never rewrites the original reference PNG paths stored
  by sessions. The thin client answers that the command is repo/dev only.
- `refs:contact-sheet` is free and repo/dev-only (`pnpm cli`): it composes
  existing `_thumb.png` previews into a labeled PNG (`id` + display name) so
  agents choose refs by visible content, not filenames.
- **Headline text:** `generate --visible-text "..."` now bakes the headline. With
  no `--text-style` it defaults to the preset's text style (or `heavy-bold`);
  `--text-style none` keeps a clean text-less base. `--text-color` is `#RRGGBB`.
- **Brand glow:** `--glow-color <#RRGGBB>` tints the `[STYLE]` background, rim
  light and accents toward a brand hue (e.g. `--glow-color #14B8A6` = teal glow).
  Additive over the preset background (biases palette, never replaces look); hex
  only, non-hex silently dropped like `--text-color`. On `preset:create` /
  `preset:edit`, the same flag stores the fork's default glow; on `generate`, it
  is a one-run override.
- `grid` is free and server-composed (no provider): use `<sessionId>` for one
  session or `--batch <batchId>` for the whole Run. Arbitrary `--images` is a
  repo/dev-only legacy surface.
- `preview <sessionId>` is free and server-rendered (no model call, no spend): a
  YouTube feed mockup PNG of the session's first final image (`--image <id>` picks
  another image of that session), title cut at about 60 characters. `--title`
  takes only the user's title; without it the mockup shows the session topic as
  placeholder text and the CLI adds an `uwaga:` line. `--channel` defaults to the
  session Profile's channel (no Profile: the active one); `--duration` and
  `--theme dark|light` style the mockup.
  `--out` is a `.png` file or a directory that gets `feed-preview-<theme>.png`,
  replaced by the next preview there.
  Without `--avatar` the mockup takes the avatar and the name from the session
  Profile's channel (no Profile: the active one); a channel without a saved
  avatar gets the initial. The CLI prints the source as
  `avatar: override|profile|initial`. `--avatar <file|url>` only overrides the
  photo in this one PNG and never changes the Profile: an `http(s)://` value is a
  channel link (the server reads the page's public `og:image`), anything else a
  local PNG/JPG/WebP file up to 10 MB. Pass only a file or link the user gave;
  never guess a channel URL.
- **Caption guard (`generate --title "<user's title>"`):** the title feeds only the
  caption guard and never reaches the prompt, session, spend or file names. The
  dry-run warns when the headline repeats the title, has a line over 5 words or
  20 characters, or has Polish diacritics at quality `low`: thin client
  `ostrzeżenie: Napis ...` lines in the plan, dev CLI `⚠ Napis ...` under
  `checklist:`. Warnings never block; without `--title` the repeat check is silent.
- **Styles:** `list-styles` shows built-in + this account's custom text/background/
  recipe styles. `generate` has `--text-style`, `--text-color`, `--glow-color`, and
  `--background-style` (single-concept); for **batch** set the same per-concept in
  `--concepts-file` (`textStyle`/`textColor`/`glowColor`/`slotValues.background_style`).
  A **recipe** must still be decomposed into bg + text + colors by hand (no `--recipe`).
- **Batch:** `generate --concepts-file <abs.json>` runs many concepts (≤4, ≤16
  images) as one logical Run. The CLI splits >4 images into review-sized
  sessions and prints `/sessions/batch/<runId>`; prefer it over looping single
  `generate` calls. Per concept: `preset`/`visibleText`/`textStyle`/`textColor`/
  `glowColor`/`refs`/`slotValues`/`quantity`; `provider`/`model`/`quality`/
  `topic` may be per concept; the top-level `--topic` remains a fallback.
- **Discovery:** before proposing, list the dimension you're about to pick, or run
  `inventory` for presets, styles, expressions, models and refs at once. See `discovery-contract.md`.
- **Expressions (mina/poza):** `list-expressions` shows built-in and custom ids,
  labels, pose markers and preset defaults. `generate --expression <id>` overrides the
  preset's default expression for one run (per-concept `expression` in a
  `--concepts-file`). Unknown ids fail before a paid call. A brick's pose fragment
  lands only on presets that opt into poses. Custom preset defaults use
  `preset:create|edit --default-expression <id|none>`.
- **Custom presets/styles/expressions (free):** `preset:*` / `style:*` /
  `expression:*` are file/SQLite CRUD —
  no model call, no `--out`, no paid lock. A custom preset is a FORK of a built-in
  (name + default styles + the editable `[COMPOSITION]`/`[ELEMENTS]`/`[STYLE]`
  blocks; slots + locks frozen). Edit a block by starting from `preset:show <id>
  --block <name>`. Full workflow → **tf-preset**.
