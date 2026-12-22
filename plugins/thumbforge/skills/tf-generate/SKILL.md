---
name: tf-generate
description: >-
  Generate YouTube thumbnail candidates with the thumbforge CLI from a topic and
  a preset. Use when the user wants thumbnail images for a video idea —
  "/tf-generate", "zrób miniaturę o…", "wygeneruj thumbnail", or gives a topic
  plus optional reference images and wants candidates.
argument-hint: "[topic] [--preset <id>] [--refs <paths>] [--variants N]"
allowed-tools: Bash, Read
---

# tf-generate

Topic + preset + references → 1..N thumbnails, via `thumbforge generate`. The user
triggers; you operate. The flow is always: discover inputs → pick defaults →
estimate cost → dry-run → get consent → paid run → preview grid → feed preview →
deliver paths.

## Not for

- Cloning/adapting a competitor's thumbnail from a URL or image → `tf-reverse`.
- A thumbnail from a video scenario/transcript → `tf-scenario`.
- Editing an already-generated image by instruction → `tf-edit`.
- Inventing an original concept / freeform prompt → `tf-brainstorm`.
- Comparing title candidates before choosing the generation concept → `tf-titles`.

## Step 0 — Bootstrap thin-first

Run `thumbforge --help` (free). If it fails: „Uruchom aplikację Thumbforge; CLI instaluje się samo, a w razie potrzeby użyj tray → Zainstaluj CLI.”
Then follow the shared [Bootstrap thin-first contract](../thumbforge/SKILL.md#step-0--bootstrap-thin-first); do not inspect repo files or guess a machine path before the handshake.

Triple lock for the real run: env `THUMBFORGE_ALLOW_PAID_CALLS=1` (inline, never
`export`) + `--confirm` + dry-run-first. Consent is per-call: never re-run a
`--confirm` command without fresh approval. The running app owns the configured
provider key; do not inspect or source secret/config files. Full rules:
`../thumbforge/references/paid-call-protocol.md`.

## Workflow

1. **Discover before you choose (free).** Discover each dimension you are about to
   pick on the user's behalf — skip only the dimensions the user gave explicitly
   (a named `--preset`, a named style, explicit ref paths). The ids you pass MUST
   have appeared in these lists this session (the CLI does not reject an unknown
   preset — it silently falls back to a generic prompt, so the gate holds here):
   ```bash
   thumbforge list-presets                              # archetype (built-in + custom)
   thumbforge list-styles                               # text/background/recipe ids
   thumbforge list-expressions                          # built-in + custom mina/poza ids
   thumbforge list-refs --category character-primary    # the host's face
   thumbforge list-refs --category character-secondary  # guest/persona (collab-duo / host-plus-persona)
   thumbforge list-refs --category icon
   ```
   `list-refs` prints `/references/<category>/<id>.png` paths — pass those to
   `--refs`. Two-subject presets need one `character-primary` (host, first) + one
   `character-secondary` (guest/persona, second). Full rule (built-in vs custom, how
   to consume the output): `../thumbforge/references/discovery-contract.md`.
   When multiple refs in a category could fit, use `thumbforge list-refs` as the
   thin-client index, then inspect the relevant `_thumb.png` previews before
   picking. In repo/dev only, you may also run
   `pnpm cli refs:contact-sheet --category <category> --out <dir>`. Do not choose a
   face/icon/screen solely because the id or display name sounds right.
   **Twarz profilu:** generacja bez żadnej referencji i bez rezygnacji przy
   presecie z miejscem na twarz (slot `face_ref` albo w prompcie presetu
   dosłowny fragment `FACE_LOCK` lub `FACE_LOCK_DUO`; sam nagłówek
   `[FACE LOCK]` nie wystarcza) może dostać Twarz profilu,
   czyli najstarszą referencję `character-primary` profilu generacji, tak samo
   w dev CLI (repo/dev), w cienkim kliencie (`thumbforge generate`)
   i w narzędziu MCP `tf_generate`; bez takiej referencji w profilu generacji
   twarzy nie ma. Decydują referencje, z którymi koncept
   naprawdę idzie. W obu CLI to `--refs` i referencje w `--set-slot`, a przy
   pliku konceptów wpis konceptu: pusta lista `refs` we wpisie przesłania
   globalne `--refs`, a dev CLI przy `--concepts-file` pomija globalne
   `--set-slot`. W `tf_generate` decyduje pole `refs` (pusta lista to brak
   referencji) i referencje w `setSlot`. Źródłem prawdy jest dry-run: przed
   zgodą sprawdź linię `twarz profilu:` każdego konceptu (w MCP pole
   `profileFace` planu).
   Rezygnacja: w obu CLI flaga `--no-profile-face`. W `tf_generate` pole
   `profileFace: false`. Rezygnacja wygrywa także z jawnymi referencjami (stan
   `wyłączona`); bez niej koncept z referencjami ma stan `jawne referencje`
   i twarz profilu nie dochodzi. Rezygnacja wyłącza tylko automatyczne
   dołączenie twarzy: pozostałe kontrole planu (odmowy z kroku 4) działają dalej,
   więc nie wraca plan sprzed Twarzy profilu.
   Dry-run obu CLI drukuje na koncept linię `twarz profilu:`, przy dołączonej
   twarzy z id i nazwą: `twarz profilu: dołączona (<id> "<nazwa>")`. Plan
   `tf_generate` mówi to samo w polu `profileFace` (stan, przy dołączonej id,
   nazwa i ścieżka). Pozostałe stany: `brak twarzy w profilu`, `wyłączona`,
   `jawne referencje`, `preset bez miejsca na twarz`; brak twarzy nie jest
   błędem. Cienki klient i `tf_generate` biorą twarz z biblioteki aktywnego
   profilu aplikacji: gdy koncept bierze twarz, a profil generacji nie jest
   aktywny w aplikacji, stan `brak twarzy w profilu` ma dopisek; wtedy podaj
   twarz jawnie albo przełącz profil w aplikacji.
   Dołączona twarz liczy się w koszcie jak 1 referencja (krok 3).
   Jeśli temat, headline albo prompt wymienia markę lub logo, `list-refs
   --category icon` jest obowiązkowe. Gdy pasujący ref istnieje, podepnij go do
   slotu icon/ref; gdy nie istnieje, powiedz to userowi przed opisaniem marki
   słowami.
   **Bramka discovery:** before you build any template, verify aloud that you have
   (a) discovered live preset/style/ref ids, (b) read and applied
   `../thumbforge/references/thumbnail-craft.md`, and (c) read and applied
   `../thumbforge/references/gotchas.md`. PRZED budową template
   przeczytaj+zastosuj `../thumbforge/references/thumbnail-craft.md` +
   `../thumbforge/references/gotchas.md`; if you cannot name the layout/text
   choice those docs imply, stay in discovery.
   **Profil i dziedziczenie:** bez `--profile` cienki klient używa aktywnego
   profilu aplikacji; gdy user wskazał id, przekaż je jawnie przez `--profile`.
   Powiedz przed planem: `Dziedziczę z profilu <id lub aktywny>: design system,
   scalar overrides oraz lekcje`. Po dry-runie nazwij konkretne cue widoczne w
   resolved prompt: paletę/typografię/tło/reguły oraz lekcje. Nadpisania jednego
   runu rób flagami `--text-style`, `--text-color`, `--background-style` i
   `--glow-color`; inny profil wybieraj przez `--profile`, nie przez zmianę
   zapisanych ustawień.
2. **Pick defaults.** Choose a preset that fits the topic (see
   `../thumbforge/references/presets-catalog.md`) and explain the design reason in
   craft terms: text-left/face-right or justified exception, one clear headline,
   no important element in the timestamp corner, and no clutter beyond the Rule of
   3 unless the preset explicitly needs it. Pick `--text-style` (and any background
   / recipe direction) from the `list-styles` output of step 1, not from memory —
   that is how this account's custom styles get used.
   **Headline gate:** jeden koncept ma jeden headline. Dodatkowe linie wolno
   dodać tylko wtedy, gdy odkryty styl tekstu definiuje je jako jeden układ
   (np. sandwich lub badge), nigdy jako drugi komunikat.
   **Ekspresja (mina/poza):** default = the preset's own mina (GUI „Domyślna") —
   omit `--expression` unless the user asks for a mood. Override with a built-in
   brick id from `list-expressions` (e.g. `skeptical`, `thinking-hand-on-chin`) or
   a `custom-expression-*` id you created/saw this session. A brick = face
   fragment (mina) + optional pose fragment (poza); the pose applies only on
   presets that opt in (`allowsExpressionPose`) — elsewhere only the mina lands.
   **Model i jakość:** domyślnie model z Ustawień aplikacji. Bez `--model`
   i `--provider` cienki klient bierze go z Ustawień, a dry-run drukuje
   `model: <dostawca>/<model> (<jakość>, źródło: ustawienia aplikacji)`; dev CLI
   drukuje `plan: <dostawca>/<model> @ <jakość>`. Na prośbę usera (np. „na Nano
   Bananie”) weź inny model z katalogu `thumbforge inventory`, np.
   `--model gemini-nano-banana-2.1` bez `--provider`: dostawcę CLI bierze z katalogu,
   a dry-run pokazuje `źródło: flaga`. Inventory to katalog modeli klienta, nie
   dowód dostępu konta. Jakość to jeden z tierów wybranego modelu w katalogu.
   Drabinka `gemini-nano-banana-2.1`:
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
   When the catalog lists them, `gpt-image-2.5-sunburst`, `gpt-image-2.5-flare`,
   `gpt-image-2.6-sunburst`, and `gpt-image-2.6-flare` are explicit choices
   with `low`, `medium`, `high`, `xhigh`, `max`, and `auto`. An older app may
   not support 2.6, and a beta54 app may not list Flare. Do not promise or pass
   an unsupported model; confirm support with a dry-run. When Settings hold no saved
   model and a custom preset names none, the OpenAI default is `gpt-image-2.6-sunburst`;
   a model saved in Settings still wins, and an older app may default to 2.5, so the
   dry-run is binding.
   **Quality gate:** jeśli user podał już model i jakość, zachowaj je bez ponownego
   pytania. W innym przypadku zanim wycenisz albo zbudujesz dry-run, zapytaj o jakość zgodną
   z katalogiem wybranego modelu. Dla GPT Image 2.5 i 2.6 dostępne są `low`, `medium`,
   `high`, `xhigh`, `max`, `auto`; `auto` ma wyłącznie orientacyjny max-output
   estimate i nie jest gwarantowanym limitem. Rekomenduj jawny `--quality`;
   CLI nie wybiera jakości po cichu.
   Dla Image 2 zachowaj prezentację: `a) medium - testy/porównania (rekomendowane),
   b) low - odradzane: niemiarodajne, c) high - finał`.
   **ILE OBRAZÓW — mapowanie liczby (load-bearing):** >1 koncept/wariant ⇒ ZAWSZE jedna batch-sesja, nigdy pętla runów.
   User chce N kandydatów
   JEDNEGO konceptu („zrób 4 miniatury", „batch 4 sztuk") ⇒ `--variants N` w
   JEDNYM runie — jedna sesja `0/N ready`. N RÓŻNYCH konceptów (inne
   presety/teksty/refy) ⇒ `--concepts-file`. `--variants 1` TYLKO gdy user nie
   podał żadnej liczby. NIGDY nie tłumacz „N miniatur" na N osobnych runów
   `generate` — to daje N sesji `0/1` w historii, N consentów i N szans na
   fail w połowie. Confirm real values with `thumbforge generate --help` and
   `thumbforge inventory`. State the choices to the user; don't over-ask.
   **Duo gate:** gdy wybrany preset ma `face_ref` + `guest_face_ref`, zatrzymaj
   budowę komendy i zapytaj: „Kto ma być po lewej, kto po prawej? Kto ma być
   wyższy/główny?”. Dopiero po odpowiedzi przypisz osoby pozycyjnie przez
   powtarzalne `--set-slot`; nie polegaj na kategorii primary/secondary:
   ```bash
   --refs /references/<kategoria>/<osoba-lewa>.png,/references/<kategoria>/<osoba-prawa>.png \
   --set-slot face_ref=/references/<kategoria>/<osoba-lewa>.png \
   --set-slot guest_face_ref=/references/<kategoria>/<osoba-prawa>.png
   ```
   Oba zdjęcia podaj też w `--refs`: referencja w slocie, której nie ma
   w referencjach konceptu, daje odmowę przed zgodą.
   `face_ref` jest pierwszym refem i stoi po LEWEJ, `guest_face_ref` jest drugim
   i stoi po PRAWEJ. Preferencję wzrostu/głównej osoby zapisz jako krótkie,
   jawne ograniczenie kompozycji w `--topic` (np. „LEFT person visibly taller
   than RIGHT person”), a potem potwierdź jego obecność w resolved prompt dry-runu.
   **Tło: profil czy oryginał (presety z reverse):** a custom preset saved from
   a competitor analysis (tf-reverse) carries the source background as its own
   custom style, but at generation time the active profile's background (and
   palette / typography) replaces it; unset profile properties keep the
   source's. Default = profile; say so in the plan line. When the user wants
   the ORIGINAL background for this run, read the preset's
   `defaultBackgroundStyle` id from `thumbforge preset:show <presetId>` and pass
   it explicitly with `--background-style <id>` - that choice is per run, kept
   for retry, and never edits the saved preset. A `⚠` / `ostrzeżenie` line in
   the dry-run plan about a STYLE sentence mixing background with an object
   means the profile cannot replace that background: fix the preset with
   `/tf-preset` (`preset:edit --style-file`) before paying.
3. **Estimate cost (free).**
   ```bash
   thumbforge cost-estimate --count <variants> --model <model> --quality <q> --refs <liczba-referencji-na-wywołanie>
   ```
   W `cost-estimate` `--refs` to liczba referencji na wywołanie, nie ścieżki, a koszt referencji jest częścią szacunku.
   `cost-estimate` nie czyta Ustawień (bez `--model` liczy domyślny model
   dostawcy): podaj `--model` modelu, którego użyje Run; model z Ustawień
   pokazuje darmowy dry-run (krok 4).
   Generacja bez referencji z dołączoną Twarzą profilu ma 1 referencję: w CLI
   szacuj ją z `--refs 1`, a bez twarzy z `--refs 0`; pewność daje linia
   `twarz profilu:` w dry-runie. W MCP szacuj wywołanie `tf_generate` bez `refs`
   w `tf_cost_estimate` z `refCount: 1` tylko wtedy, gdy plan dołączy Twarz
   profilu, a bez twarzy z `refCount: 0`; pewność daje plan `tf_generate`
   (pole `profileFace`).
4. **Dry-run (free).** Run `generate` WITHOUT `--confirm` to surface the resolved
   prompt + plan.
   **Slug odcinka:** przed dry-runem zaproponuj 2-4 słowa z roboczego tytułu odcinka
   (ASCII, małe litery, myślniki, max 30 znaków, np. `codex-sdk`) i pokaż slug
   w podsumowaniu dry-runu przed płatnym wywołaniem, żeby user mógł go zmienić
   jednym słowem. Katalog to `$HOME/Downloads/<slug>`: każda komenda odkładająca PNG
   dostaje `--out "$HOME/Downloads/<slug>" --out-name <slug>`, a
   kolejne rundy odcinka używają tego samego sluga i katalogu (numeracja idzie
   dalej, bez podkatalogów rund).
   **Tytuł filmu tylko od usera:** `--title` dostaje tytuł, który user napisał albo
   wybrał w `tf-titles` spośród swoich tytułów. Bez takiego tytułu pomiń flagę
   i pracuj na samym temacie.
   ```bash
   thumbforge generate --preset <id> --topic "<topic>" \
     [--profile <id>] [--visible-text "<headline>"] [--title "<tytuł użytkownika>"] \
     [--refs <p1,p2>] [--variants N] --quality <q> \
     --out "$HOME/Downloads/<slug>" --out-name <slug>
   ```
   **Wierność dry-runu:** resolved prompt i wycena pochodzą z procesu aplikacji.
   Paid run zachowuje argumenty ostatniego planu bajt w bajt i dodaje tylko
   inline env, `--confirm`, `--confirm-profile-face` z podpowiedzi dry-runu
   (akapit „Przypięcie twarzy”) oraz model z planu; zmiana profilu, refów lub override wymaga nowego
   dry-runu i zgody.
   **Model z planu:** do wywołania z `--confirm` zawsze dodaj `--provider`, `--model` i `--quality` z linii planu dry-runu, którą widział user (cienki klient: `model: <dostawca>/<model> (<jakość>, ...)`, dev CLI: `plan: <dostawca>/<model> @ <jakość>`), także gdy dry-run wziął je z Ustawień.
   Bez `--provider` i `--model` cienki klient bierze przy `--confirm` model z Ustawień w chwili startu (dev CLI: model domyślny), więc zmiana Ustawień po zgodzie może dać inny model i inną kwotę.
   Bez `--quality` cienki klient kończy kodem 2 z listą poziomów i ich kosztów, a dev CLI w terminalu otwiera menu jakości (poza terminalem też kończy kodem 2): to wybór jakości, nie modelu.
   **Kwota bez gwarancji:** kod nie porównuje kwoty z zaakceptowaną: ani przypięcie twarzy, ani te same argumenty, ani `--confirm` nie utrzymują kwoty.
   CLI czyta plik `--concepts-file` od nowa przy starcie (zmiana `quantity` może dać inną liczbę obrazów i inną kwotę).
   Model bez flag cienki klient bierze z Ustawień aplikacji w chwili startu (gdy Ustawienia nie podają modelu: domyślny model presetu albo katalogu), a dev CLI bierze domyślny model z katalogu.
   Rób dry-run tuż przed prośbą o zgodę i startuj zaraz po niej; gdy po dry-runie zmienił się plik konceptów, Ustawienia albo argumenty, zrób nowy dry-run i poproś o zgodę od nowa.
   **Przypięcie twarzy (zawsze):** dry-run obu CLI kończy się podpowiedzią
   `przy --confirm dodaj --confirm-profile-face <wartość>, żeby start poszedł tylko z wynikiem twarzy z tego planu`.
   Do płatnego wywołania z `--confirm` zawsze dodaj `--confirm-profile-face` z wartością z tej podpowiedzi, dla każdego stanu:
   id twarzy przy `dołączona`, `none` przy `brak twarzy w profilu`, `wyłączona`,
   `jawne referencje` i `preset bez miejsca na twarz`, a przy wielu konceptach
   listę po przecinku w kolejności konceptów (np. `<id>,none`). Start idzie tylko
   wtedy, gdy wynik twarzy każdego konceptu w chwili startu równa się
   przypiętemu; zmiana między stanami bez twarzy (np. `brak twarzy w profilu` na
   `wyłączona`) zostawia wynik `none` i przechodzi. Inny wynik albo lista innej
   długości niż liczba konceptów to odmowa przed płatnym krokiem (nic nie
   wysłano) z nowym planem: linie `twarz profilu:`, koszt planu i nowa wartość
   flagi. Pokaż userowi ten plan (twarz i kwotę) i dopiero po jego nowej zgodzie
   ponów z nową wartością. Bez tej flagi `--confirm` wybiera twarz od nowa
   w chwili startu, a linia `twarz profilu:`, którą oba CLI drukują przed
   płatnym startem, tylko informuje i niczego nie zatrzymuje.
   **Odmowy przed zgodą (nic nie wysłano):** referencja w slocie `--set-slot`,
   której nie ma w referencjach konceptu, daje odmowę „Slot "<slot>" wskazuje
   referencję "<wartość>", której nie ma w referencjach konceptu”: dodaj ją
   także do `--refs` albo usuń przypisanie slotu. Więcej referencji, niż
   przyjmuje model, daje odmowę („Model "<model>" obsługuje maksymalnie N
   referencji”): usuń nadmiar z `--refs`. W cienkim kliencie limit liczy listę
   po lokalnej regule presetu: zdjęcie wycięte tą regułą nie liczy się do limitu
   i nie daje odmowy limitu (przy własnym prompcie konceptu reguła nie działa,
   więc liczą się wszystkie podane referencje). Gdy plan aplikacji pominąłby
   referencję z listy żądania albo wysłał ich mniej, odmowa przychodzi przed
   zgodą; gdy pominąłby samą Twarz profilu, odmowa każe ją wyłączyć flagą
   `--no-profile-face`. Nie każde wycięte zdjęcie daje odmowę: w cienkim
   kliencie lokalna reguła presetu (np. ikona w `screen-show` przy zerowej
   liczbie ikon) usuwa zdjęcie przed porównaniem z planem, chyba że koncept
   ma własny prompt (`--custom-prompt` albo `customPrompt` we wpisie pliku
   konceptów): wtedy reguła niczego nie wycina. Skutek wycięcia zależy od
   presetu i przypięć do slotów: odmowa slotu z początku tego akapitu
   (zdjęcie przypisane w `--set-slot` albo `slotValues`), odmowa, gdy bez
   `--no-profile-face` w koncepcie nie zostaje żadna podana referencja, albo
   plan bez tego zdjęcia. Źródłem
   prawdy jest linia `refs:` dry-runu: przed zgodą porównaj ją z tym, co
   podałeś. W cienkim kliencie `--variants` (albo `quantity` w pliku konceptów)
   powyżej 4 na koncept daje odmowę przed planem; dev CLI przycina tę liczbę do 4.
   The dry-run also prints a **pre-flight checklist** (key / secret / `--out`) -
   resolve those `⚠` before asking for consent.
   **Strażnik napisu:** dry-run ocenia napis i drukuje ostrzeżenia zaczynające się
   od „Napis”: cienki klient jako linie `ostrzeżenie: Napis ...` w planie, dev CLI
   jako `⚠ Napis ...` w sekcji `checklist:`. Powtórzenie tytułu sprawdza tylko
   z `--title`. Pokaż te ostrzeżenia userowi przed prośbą o zgodę; to podpowiedź,
   nie blokada: user poprawia napis albo zostawia go bez zmian.
   Show the user the plan with the plan's cost, model and quality (kwota do zgody pochodzi z planu dry-runu, nie z `cost-estimate`), then **wait for explicit consent**.
5. **Paid run (only after consent).** The secret auto-loads — just run:
   ```bash
   THUMBFORGE_ALLOW_PAID_CALLS=1 thumbforge generate \
    --preset <id> --topic "<topic>" \
    [--profile <id>] [--visible-text "<headline>"] [--title "<tytuł użytkownika>"] \
    [--refs <p1,p2>] [--variants N] \
     --provider <dostawca z planu> --model <model z planu> --quality <jakość z planu> \
     --out "$HOME/Downloads/<slug>" --out-name <slug> \
     --confirm-profile-face <wartość z podpowiedzi dry-runu> \
     --confirm
   ```
   `--out` is an **export policy, not a lock** (ADR 0005): default it to an
   absolute `$HOME/Downloads/<slug>` so the user always knows where the PNGs
   are (override on request). The thin client requires `--out`; only verified
   repo/dev mode may omit it and rely on its separate dev storage. The cost lock
   stays `--confirm` + `ALLOW=1`. Z `--out-name <slug>` kopie lądują płasko jako
   `<slug>-1.png`, `<slug>-2.png`; następna runda numeruje od największego numeru
   w katalogu + 1 i niczego nie nadpisuje. Przy każdym obrazie CLI wypisuje linię
   `<plik> -> koncept <k>, <preset>, wariant <w>, sesja <id>`.
   **MCP (`tf_generate`), oba tryby:** przed pierwszym wywołaniem `tf_generate`, które może otworzyć okno zgody, pokaż userowi zdjęcia, które sam przekazujesz (`refs` i referencje w `setSlot`), oraz model i jakość: z oknem zgody pierwsze wywołanie po „Tak” startuje od razu, a okno pokazuje liczbę obrazów, model z jakością, preset, kwotę i Twarz profilu, bez listy zdjęć.
   Każde wywołanie `tf_generate` (pierwsze i każde ponowienie) podaje jawnie `provider`, `model` i `quality`, nigdy z Ustawień, a ponowienie dokładnie efektywne wartości z pierwszego planu (pytanie okna zgody i pierwsza odmowa z planem podają `model <dostawca>/<model> (<jakość>)`; wycofany model plan liczy jako następcę, np. `gemini-2.5-flash-image` `standard` jako Nano Banana 2.1 `medium`): bez nich MCP bierze model i jakość z Ustawień w chwili wywołania (gdy Ustawienia ich nie podają: model domyślny presetu albo katalogu, jakość domyślna), a zmiana Ustawień między wywołaniami może dać inny model albo jakość niż zaakceptowane.
   Zdjęcia do zgody pokazuj jako listę sprawdzoną w bibliotece (id i nazwa, np. z `thumbforge list-refs`), a w `refs` przekazuj ich id albo ścieżki `/references/<kategoria>/<id>.png` (oba CLI i MCP zamieniają je na ścieżkę z biblioteki przed planem), a w `setSlot` wyłącznie ścieżki: plan rozpoznaje przypisanie slotu po ścieżce, więc id w slocie może dać w planie inną kolejność osób niż w płatnym starcie. Nigdy nazwy wyświetlane: nazwę można przenieść na inne zdjęcie, a id się nie zmienia. Bez dostępu do biblioteki (MCP nie ma narzędzia do jej listy) przekazuj tylko id albo ścieżki podane przez usera.
   `refs` z wejścia to zdjęcia przekazane, nie lista wysyłana do modelu: lokalna reguła presetu (np. ikona w `screen-show` przy zerowej liczbie ikon) wycina zdjęcie (skutek zależy od presetu i przypięć do slotów: odmowa slotu dla zdjęcia przypisanego w `setSlot`, odmowa, gdy bez `profileFace: false` z `refs` nie zostaje żadne zdjęcie, albo plan bez tego zdjęcia), a okno zgody i odmowa nie pokazują listy wynikowej.
   Podawaj w `refs` tylko zdjęcia, których preset użyje; listę po regułach presetu pokazuje linia `refs:` dry-runu cienkiego klienta (`thumbforge generate` z tymi samymi argumentami, bez `--confirm`).
   **MCP bez okna zgody:** pierwsze wywołanie zwykle zwraca odmowę z planem:
   liczbę obrazów, model z jakością, preset, kwotę, pole `profileFace` (stan, przy
   `dołączona` id, nazwa i ścieżka) oraz wartości do ponowienia `confirmCost`
   i `confirmProfileFace`.
   Ponawiaj tylko po odmowie, która niesie plan, kwotę i wartości do ponowienia.
   Odmowa po „Nie”, odmowa z powodu wyczerpanego budżetu sesji MCP (sprawdzana
   przed zgodą) i błąd planu nie niosą kwoty ani wartości do ponowienia: to
   koniec wywołania.
   Przed zgodą pokaż userowi efektywny model i jakość z pierwszej odmowy z planem (linia `model <dostawca>/<model> (<jakość>)`, nie własne argumenty: wycofany model plan liczy jako następcę), zdjęcia z listy sprawdzonej w bibliotece oraz Twarz profilu albo jej brak i kwotę z odmowy: odmowa nie pokazuje listy zdjęć, a odmowa z nową kwotą także modelu i jakości.
   Dopiero po jego zgodzie na model, jakość, zdjęcia, twarz i kwotę ponów z tymi samymi argumentami, z `provider`, `model` i `quality` równymi efektywnym wartościom z pierwszego planu, z `confirmCost` równym kwocie i `confirmProfileFace`: id z `profileFace.id` przy `dołączona`, `"none"` przy planie bez twarzy.
   Gdy odmowa mówi „Zgoda dotyczyła innej Twarzy profilu” (twarz zmieniła się,
   pojawiła albo zniknęła) albo podaje nową kwotę, niesie nowy plan: pokaż go
   userowi w całości (model i jakość, które przekazujesz, zdjęcia, twarz albo jej brak i kwotę z odmowy), także gdy kwota się nie
   zmieniła, i dopiero po jego ponownej zgodzie przekaż `confirmCost`
   i `confirmProfileFace` z tej odmowy. Nigdy nie ponawiaj automatycznie:
   ponowienie uruchamia płatną generację. Z oknem zgody odpowiedź „Nie” kończy wywołanie odmową „Brak zgody użytkownika: nic nie wygenerowano.” z polem `profileFace`, bez kwoty do ponowienia: to koniec, nie plan do ponowienia.
   Pole `profileFace` mają odmowy z planem (także ta po „Nie”) i wynik nowego startu.
   Wynik nowego startu ma `reused: false` i `profileFace`; sesja odzyskana z aplikacji (`reused: true`) ma `note` zamiast `profileFace`.
   Powtórka z tym samym `clientRequestId` w tym samym procesie MCP oddaje bez nowego startu dokładnie odpowiedź pierwszego udanego wywołania, z jej polami: po nowym starcie `reused: false` i `profileFace`, po odzyskaniu sesji z aplikacji `reused: true` i `note`.
   Odmowy bez planu (wyczerpany budżet, błąd planu) pola `profileFace` nie
   mają. Referencja ze slotu w `setSlot` musi być też w `refs`, inaczej odmowa
   przed zgodą. Więcej referencji, niż przyjmuje model, to odmowa przed planem
   (liczona na liście po lokalnej regule presetu, więc zdjęcie wycięte tą regułą
   odmowy limitu nie daje), a gdy plan pominąłby samą Twarz profilu, odmowa każe ją wyłączyć polem
   `profileFace: false`.
6. **Preview grid (ALWAYS, for 2+ images).** After a successful paid run that
   produced **two or more** images, ALWAYS compose a review grid and open it — the
   user expects a single side-by-side preview every time, not just on request.
   For one session use its `sessionId`:
   ```bash
   thumbforge grid <sessionId> --out "$HOME/Downloads/<slug>" --out-name <slug>
   ```
   Use the `sessionId` printed by the paid run. `grid` is **free** (no model call)
   and uses the server's final images for that session. Skip the grid only for a
   **single** image (a 1-up grid is pointless). Grid rundy ląduje obok kopii jako
   `<slug>-grid-<n>.png` z osobnym licznikiem, więc nowa runda nie nadpisuje
   podglądu poprzedniej. Surface the grid path in the delivery alongside the
   individual finals.
   A `--concepts-file` Run planning **more than 4 images** splits into several
   sessions (≤4 images each) and prints one `batchId`. Compose exactly one **Grid
   Runu** from all final images:
   ```bash
   thumbforge grid --batch <batchId> --out "$HOME/Downloads/<slug>" --out-name <slug>
   ```
   **Grid Runu dla batcha >4 = jedno `grid --batch`, nigdy grid per sessionId; 4 obrazy = ładne 2×2.**
7. **Podgląd w feedzie (ALWAYS, free).** Po każdym udanym płatnym runie zrób makietę
   feedu YouTube z pierwszym finalnym obrazem sesji (przy batchu z pierwszej sesji,
   inne na prośbę usera) i otwórz ją, przy 2+ obrazach obok gridu:
   ```bash
   thumbforge preview <sessionId> --title "<tytuł użytkownika>" --out "$HOME/Downloads/<slug>"
   ```
   `preview` nie woła modelu. Zapisuje `feed-preview-dark.png` w katalogu odcinka
   (kolejny podgląd go podmienia) i drukuje `✓ podgląd feedu (obraz <id>, motyw dark) → <plik>`.
   `--title` to ten sam tytuł usera co w dry-runie. Bez tytułu pomiń flagę: makieta
   pokaże temat sesji jako tekst zastępczy, a CLI dopisze linię `uwaga: bez --title ...`;
   powiedz wtedy userowi jednym zdaniem, że w miejscu tytułu stoi temat.
   Gdy user poda zdjęcie kanału (plik) albo link do swojego kanału, dodaj do tej linii
   `--avatar "<plik albo link>"`: makieta pokaże je w kółku tylko w tym PNG, Profil
   zostaje bez zmian. Pliku ani linku nigdy nie zgaduj; bez flagi CLI bierze avatar
   z Profilu albo inicjał i podaje źródło w linii `avatar:`.
8. **Deliver.** Report the session id, UI path (`/history` / `/sessions/<id>`),
   exported PNG dir, the preview-grid path (step 6), the feed-preview path (step 7),
   and a one-line summary (preset, model, quality, variants, cost). Z linii mapy CLI
   pokaż tabelę plik -> koncept, preset, wariant, sesja. No JSON dumps.

## Flags (confirm with `thumbforge generate --help`)

| Flag | Use |
|---|---|
| `--preset <id>` | preset archetype (`list-presets`) |
| `--topic <t>` | the video topic (quote it) |
| `--visible-text <text>` | headline baked on the thumbnail (defaults to the preset's text style) |
| `--title <text>` | tytuł filmu od usera (wpisany albo wybrany w `tf-titles`): tylko dla strażnika napisu w dry-runie, nie trafia do promptu |
| `--text-style <id>` | `<id>` from `thumbforge list-styles --type text` (built-in + custom); `none` keeps a text-less base |
| `--text-color <hex>` | headline color `#RRGGBB` (default `#FFFFFF`) |
| `--glow-color <hex>` | brand glow / rim-light color `#RRGGBB` — tints background, rim light & accents (e.g. teal `#14B8A6`); hex only, non-hex dropped |
| `--background-style <id>` | background style id from `thumbforge list-styles --type background` (built-in + custom), or a reverse preset's own `defaultBackgroundStyle` from `preset:show` to force the source background for this run; replaces the preset's default background sentence and wins over the profile background |
| `--expression <id>` | expression brick z `list-expressions`: mina + opcjonalna poza; nadpisuje default presetu; w `--concepts-file` = pole `expression` per koncept |
| `--set-slot <name=value>` | jawne wiązanie slotu; powtarzaj dla `face_ref` i `guest_face_ref`, aby ustawić lewą/prawą osobę niezależnie od kategorii refa; referencję w slocie podawaj jako ścieżkę `/references/<kategoria>/<id>.png`, nie id ani nazwę (plan rozpoznaje slot po ścieżce) |
| `--refs <p1,p2>` | comma-separated reference paths (order matters — see below); podawaj id albo ścieżki z `list-refs`, nie nazwy wyświetlane (nazwę można przenieść na inne zdjęcie) |
| `--provider openai\|google` | w dry-runie zwykle pomiń: `--model` wyznacza dostawcę z katalogu, a bez obu flag działa model z Ustawień; do wywołania z `--confirm` zawsze dostawca z planu dry-runu |
| `--model <id>` | model z katalogu `inventory` (np. `gemini-nano-banana-2.1`); domyślnie model z Ustawień aplikacji; do wywołania z `--confirm` zawsze model z planu dry-runu |
| `--quality <tier>` | jakość z katalogu `inventory`; Sunburst/Flare: low / medium / high / xhigh / max / auto when listed; 2.1: low..max |
| `--profile <id>` | jawny profil marki; bez flagi thin używa aktywnego profilu aplikacji |
| `--variants <n>` | images per preset (default 1) |
| `--concepts-file <abs.json>` | batch mode: one logical Run with per-concept preset/text/refs/glow/quantity; >4 images split into ≤4-image sessions |
| `--out <absDir>` | required thin-client export dir (`$HOME/Downloads/<slug>`); optional only in verified repo/dev mode |
| `--out-name <slug>` | Slug odcinka: kopie `<slug>-<n>.png`, numeracja ciągła między rundami; bez `--out` tylko ostrzeżenie i brak kopii |
| `--confirm` | spend money (also needs the env) |

## Load-bearing rules

- **Ref ordering is positional.** For `collab-duo` and `host-plus-persona`, the
  host is `character-primary` and must be the FIRST character-role ref in
  `--refs`; the guest/persona is `character-secondary` and goes second. The
  resolver clusters refs by role and preserves order within the character bucket,
  so don't interleave other character refs between them and don't pass the guest
  as `character-primary` — either way the model swaps host and guest.
- **Duo świadomie nadpisuje role.** Gdy user poda strony, przekaż oba refy przez
  `--refs <LEWA>,<PRAWA>` i `--set-slot face_ref=<LEWA> --set-slot guest_face_ref=<PRAWA>`, gdzie
  `<LEWA>` i `<PRAWA>` to ścieżki `/references/<kategoria>/<id>.png` (w slocie nie id ani nazwa). Sloty, nie
  etykiety primary/secondary, wyznaczają wtedy `refPaths[0]` i `refPaths[1]`;
  nie zmieniaj kolejności presetowych slotów ani globalnej listy `--refs`.
- **Visual ref choice.** `list-refs` is discovery, not eyesight. Run
  `refs:contact-sheet` or inspect ambiguous `_thumb.png` previews before selecting
  refs, especially face slots where a named person might be a torso/hoodie crop
  rather than a usable face.
- **NO_TEXT_GUARD.** If the user wants text on the thumbnail, pass `--visible-text`.
  An empty visible text triggers a guard in the resolver — that's intended.
- **Expression ids come from `list-expressions`.** Dev i thin CLI odrzucają
  nieznane id przed płatnym callem; nadal wybieraj wyłącznie id odkryte w tej
  sesji, aby plan pokazał właściwy label i status pozy.
- **`--out`** must be absolute — it is an export copy, not a cost lock (ADR 0005).
  In the **dev CLI** it is optional: the CLI writes the canonical session files to
  `public/generations`, so history and previews work whether or not `--out` is
  passed. In **thin-client mode** (the installed `thumbforge` launcher driving the
  running desktop app) `--out` is **REQUIRED** — the CLI can't write into the app's
  userData, so it needs an export dir or `generate` errors `--out <absDir> jest
  wymagany`. Either way, default it to `$HOME/Downloads/<slug>` with
  `--out-name <slug>` for a tidy hand-off so the run never fails on a missing `--out`.
- **Batch mode — variants ≠ concepts.** N kandydatów JEDNEGO konceptu ⇒
  `--variants N` w jednym runie (jedna sesja, bez JSON-a). N RÓŻNYCH konceptów
  dla jednego filmu ⇒ `--concepts-file <abs.json>` (jeden logiczny Run, jeden
  dry-run, jeden consent). NIGDY pętla pojedynczych runów `generate` — tworzy
  niepowiązane sesje `0/1` i zaśmieca historię. The discovery gate + JSON
  format live in `../thumbforge/references/discovery-contract.md`.
- Don't reorder slots, don't hand-build prompts — the CLI resolver owns that.

## Errors

See `../thumbforge/references/troubleshooting.md`. If a path in `--refs` 404s,
re-run `list-refs` for the current paths. `command not found` means a stale name
— it's `cost-estimate`/`list-presets`, never `cost`/`list`.

## Cienki klient (tester) i tryb dev

Komendy w tym skillu wołają **`thumbforge`** — cienki klient HTTP i domyślną
powierzchnię. `pnpm cli <komenda>` wolno użyć tylko w dev-mode wykrytym wspólnym
kontraktem po manifeście `package.json` z `name === "thumbforge"` w cwd.

Które komendy ma cienki klient, a które są repo/dev-only, mówi [sekcja routera](../thumbforge/SKILL.md#cienki-klient-tester-i-tryb-dev).
Modele sprawdzaj przez `thumbforge inventory` zamiast repo/dev-only `list-models`.
