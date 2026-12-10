# Paid-call protocol (triple lock)

The whole point: the agent must **never** spend the user's money without his
explicit, in-the-moment consent. The CLI enforces a triple lock; this protocol is
how you operate within it safely.

## The triple lock

A paid command runs for real only when ALL THREE hold:

1. env `THUMBFORGE_ALLOW_PAID_CALLS=1`
2. flag `--confirm`
3. the dry-run default is thereby overridden

Paid commands: `generate`, `reverse`, `analyze-transcript`, `analyze-titles`,
`brand:analyze`, `eval`, `retry`, `retry-image`, `edit`. `eval` and `retry`
exist only on the repo/dev CLI; the thin client retries one variant with
`retry-image`. `brand:import` stays free. Everything else (`list-*`,
`cost-estimate`, `upload-ref`) is free / local. `config-set`, `list-sessions`,
`refs:rethumb` and `refs:contact-sheet` are free too, and repo/dev-only
(`pnpm cli`). The thin client does not run them: keys go in the app Settings,
past sessions are in Historia.

## Environment

The thin CLI inherits provider/analyzer keys from the running app. Do **not**
inspect or source secret/config files. The direct repo CLI has separate dev
configuration, but it is available only after the shared cwd manifest check.
In both modes keep `THUMBFORGE_ALLOW_PAID_CALLS=1` inline and ephemeral.

## Five rules that keep it safe

1. **Dry-run first, always.** Run the command WITHOUT `--confirm`, show the user the
   plan + its cost (for `generate` the amount comes from the dry-run plan; `cost-estimate` is only a
   rough guide that does not know the profile face), and wait.
2. **Consent is per-call, not per-session.** Only run the paid command after
   the user says yes *in this turn*. Never re-issue a `--confirm` command without
   fresh consent — not on retry, not after an error, not after Ctrl-C, not
   "because he approved a similar one earlier".
3. **`THUMBFORGE_ALLOW_PAID_CALLS=1` stays inline** on the single command line.
   Never `export` it or add it to any persistent env. A parent-env `ALLOW=1`
   would make `--confirm` the only remaining lock — half the protection gone.
4. **Chained flows = separate consent per stage.** `reverse → generate` and
   `analyze-transcript → generate` are multiple paid stages. Each gets its own
   dry-run, its own cost line, and its own approval. One yes never authorizes the
   next paid stage.
5. **Show cost before asking.** The amount the user approves comes from the dry-run plan
   (for `generate` the plan of each concept, with the profile face; in MCP the `tf_generate` plan),
   so he approves with the price in front of him. `cost-estimate` is free but only compares models
   before the dry-run; it is never the amount for consent.

## Shape: dry-run → confirm

```bash
# 1) dry-run (free) - show the plan + cost + Slug odcinka, then WAIT
thumbforge generate --preset hero-pointing --topic "..." --quality low --refs /references/character-primary/<id>.png \
  --out "$HOME/Downloads/<slug>" --out-name <slug>
thumbforge cost-estimate --count 1 --model <model> --quality low --refs 1   # orientacyjnie; kwota do zgody z planu

# 2) only after the user approves in this turn:
THUMBFORGE_ALLOW_PAID_CALLS=1 thumbforge generate \
  --preset hero-pointing --topic "..." \
  --provider <dostawca z planu> --model <model z planu> --quality low \
  --refs /references/character-primary/<id>.png \
  --out "$HOME/Downloads/<slug>" --out-name <slug> \
  --confirm-profile-face none \
  --confirm
```

W `cost-estimate` `--refs` to liczba referencji na wywołanie, nie ścieżki, a koszt referencji jest częścią szacunku.
`cost-estimate` nie czyta Ustawień, więc podaj model z linii dry-runu (cienki
klient: `model: <dostawca>/<model> (<jakość>, źródło: ustawienia aplikacji)`,
dev CLI: `plan: <dostawca>/<model> @ <jakość>`).

Podsumowanie dry-runu, które pokazujesz przed prośbą o zgodę, podaje proponowany
Slug odcinka (2-4 słowa z roboczego tytułu odcinka, np. `codex-sdk`) i katalog
`$HOME/Downloads/<slug>`, żeby user mógł zmienić slug jednym słowem. Płatne
wywołanie powtarza argumenty dry-runu i dodaje tylko inline env, `--confirm`, przypięcie twarzy
oraz `--provider`, `--model` i `--quality` z linii planu dry-runu, także gdy model pochodzi z Ustawień
(bez `--provider` i `--model` cienki klient bierze przy `--confirm` model z Ustawień w chwili startu;
bez `--quality` cienki klient kończy kodem 2 z listą poziomów, a dev CLI w terminalu otwiera menu jakości).
Kwotę do zgody bierz z planu dry-runu. Kod nie porównuje kwoty z zaakceptowaną: ani przypięcie twarzy, ani te same
argumenty nie utrzymują kwoty, bo CLI czyta plik `--concepts-file` od nowa przy starcie, a model bez flag cienki klient
bierze z Ustawień aplikacji w chwili startu (gdy Ustawienia nie podają modelu: domyślny model presetu albo katalogu;
dev CLI bierze domyślny model z katalogu). Rób dry-run tuż przed prośbą o zgodę i startuj zaraz po niej; po zmianie pliku
konceptów, Ustawień albo argumentów zrób nowy dry-run i poproś o zgodę od nowa.
Po dry-runie `generate` zawsze przypnij pokazany wynik twarzy: dodaj `--confirm-profile-face` z wartością z podpowiedzi dry-runu, czyli id twarzy przy stanie `dołączona`, `none` przy każdym z czterech stanów bez twarzy (`brak twarzy w profilu`, `wyłączona`, `jawne referencje`, `preset bez miejsca na twarz`) i listę po przecinku przy wielu konceptach.
Bez przypięcia `--confirm` wybiera twarz od nowa w chwili startu, więc twarz dodana do profilu
albo preset, który zaczął korzystać z twarzy, weszłyby do startu i kosztu bez zgody. Inny wynik
twarzy w chwili startu daje odmowę z nowym planem (twarz i kwota), nic nie wysłano: pokaż go
użytkownikowi i ponów dopiero po jego nowej zgodzie.
W MCP (`tf_generate`) przed pierwszym wywołaniem, które może otworzyć okno zgody, pokaż użytkownikowi
zdjęcia, które sam przekazujesz w `refs` i `setSlot`, oraz model i jakość: z oknem zgody wywołanie po „Tak” startuje od razu,
a okno i odmowa listy zdjęć nie pokazują. Każde wywołanie `tf_generate` (pierwsze i każde ponowienie) podaje jawnie `provider`,
`model` i `quality`, nigdy z Ustawień, a ponowienie dokładnie efektywne wartości z pierwszego planu (pytanie okna zgody i pierwsza odmowa z planem podają `model <dostawca>/<model> (<jakość>)`; wycofany model plan liczy jako następcę, np. `gemini-2.5-flash-image` `standard` jako Nano Banana 2.1 `medium`). W `refs` przekazuj id albo ścieżki zdjęć
sprawdzonych w bibliotece (`thumbforge list-refs`: id i nazwa), w `setSlot` wyłącznie ścieżki (plan rozpoznaje
przypisanie slotu po ścieżce), nigdy nazwy wyświetlane: nazwę można przenieść na inne
zdjęcie, a id się nie zmienia. `refs` z wejścia to zdjęcia przekazane, nie lista wysyłana: lokalna reguła
presetu (np. ikona w `screen-show` przy zerowej liczbie ikon) wycina zdjęcie (skutek zależy od presetu i przypięć
do slotów: odmowa slotu dla zdjęcia przypisanego w `setSlot`, odmowa, gdy bez `profileFace: false` z `refs` nie
zostaje żadne zdjęcie, albo plan bez tego zdjęcia), więc podawaj tylko zdjęcia, których preset użyje. Bez okna zgody pokaż przed zgodą efektywny model i jakość z pierwszej odmowy z planem, nie własne argumenty (odmowa z nową
kwotą ich nie podaje), zdjęcia, Twarz profilu albo jej brak i kwotę z odmowy, a ponów z tymi samymi argumentami (z `provider`,
`model` i `quality` równymi tym efektywnym wartościom), z `confirmCost`
i `confirmProfileFace` (id twarzy albo `"none"`).
Po odmowie z nowym planem pokaż użytkownikowi plan w całości (model i jakość, które przekazujesz, zdjęcia, które
sam wybrałeś w `refs` i `setSlot`, Twarz profilu albo jej brak i kwotę), także gdy kwota się nie zmieniła, i dopiero po ponownej zgodzie przekaż
`confirmCost` i `confirmProfileFace` z odmowy (id twarzy albo `"none"`); nie ponawiaj automatycznie, bo ponowienie uruchamia
płatną generację. Odmowa po „Nie” w oknie zgody to koniec, nie plan do ponowienia.

For optional GPT Image 2.5 or 2.6 Sunburst or Flare, use the registry id and one of
`low|medium|high|xhigh|max|auto` only when `inventory` lists that model. `auto`
is an orientational max-output estimate, not a guaranteed cost ceiling. Preserve
a model/quality already chosen by the user in the dry-run. Bez `--model` cienki klient
bierze model z Ustawień aplikacji (dry-run cienkiego klienta drukuje
`źródło: ustawienia aplikacji`); na prośbę usera podaj inne ID z katalogu, np.
`--model gemini-nano-banana-2.1` bez `--provider`, z jakością z tierów tego
modelu (`low`..`max`). Pozostałe modele Google: Nano Banana 3
(`gemini-nano-banana-3`, `low`..`xhigh`) i Nano Banana Pro (`gemini-3-pro-image`,
`1k-2k` albo `4k`). Regułę „Kiedy który” podaje `SKILL.md`, a kwotę do zgody plan
(dry-run); `cost-estimate` służy tylko do porównania modeli przed dry-runem. „Nano Banana 3 Pro” nie istnieje; najbliższy jest Nano Banana Pro.
Inventory shows the client model catalog; it does not
prove account access or edit support in an older app. For edit, use
`thumbforge edit --help` for the thin client's flags, then let the dry-run
perform the live capability
check before a positive plan or POST. Documentation recommendation: Sunburst for
precise edits, Flare for fast daily iterations.

The thin client requires an absolute `--out` export directory. In verified
repo/dev mode only, `--out` is optional because canonical files land in the dev
generations root.

`reverse` (one paid invocation, no `--out`):

```bash
thumbforge reverse --url "<yt>" --context "<the user's topic>"      # dry-run, no vision call
THUMBFORGE_ALLOW_PAID_CALLS=1 thumbforge reverse \
  --url "<yt>" --context "<the user's topic>" --apply --confirm
```

`analyze-transcript` (no `--out`, requires `--preset`):

```bash
thumbforge analyze-transcript --text "<scenario>" --preset hero-pointing    # dry-run
THUMBFORGE_ALLOW_PAID_CALLS=1 thumbforge analyze-transcript \
  --text "<scenario>" --preset hero-pointing --confirm
```

## If a paid command fails

Report the failure and the cost already incurred. Do **not** auto-retry the
`--confirm` command — a retry is another paid call and needs fresh consent.
