# Połączenie MCP: lokalne i zdalne

Ta instrukcja obejmuje lokalne i zdalne połączenie Grok Bota i innych klientów MCP. Wybierz położenie klienta agenta: na tym samym Macu użyj lokalnego MCP i kreatora
łączenia w Ustawieniach Thumbforge. Wybierz aplikację i poziom dostępu, a następnie
wykonaj instrukcję kreatora dla tej aplikacji. Inne urządzenie wymaga dostępu zdalnego
przez Tailscale i poniższych kroków. Uruchom Thumbforge z paska menu na Macu.

## Dostęp zdalny

1. Zainstaluj i uruchom Tailscale na Macu, urządzeniu klienta i urządzeniu z przeglądarką, jeśli jest inne. W panelu tailnetu włącz MagicDNS i certyfikaty HTTPS. Klient i przeglądarka muszą być zalogowane na to samo konto użytkownika Tailscale. Klienci zalogowani wyłącznie jako urządzenia z tagiem nie przekazują loginu i nie uzyskają dostępu.
2. W Ustawieniach > Dostęp zdalny włącz „Zezwalaj na połączenia zdalne”. Wstaw wykryty adres albo wpisz `https://twoj-mac.example.ts.net:8445/mcp` i wybierz „Zapisz adres”. Zmiana adresu odwołuje dostęp po potwierdzeniu.
3. Ogranicz grant ACL do IP klienta jako źródła i Maca jako celu, wyłącznie `tcp:8445`. Jeśli stronę parowania otwierasz na innym urządzeniu, ono również musi mieć dostęp do Maca na tym porcie. Kreator „Połącz nowe urządzenie” w kroku „Dostęp” może przygotować fragment do skopiowania. Sprawdź selektory i istniejącą politykę; Thumbforge nie zapisuje ACL. Nie dodawaj dostępu na 443.
4. W Ustawieniach użyj „Włącz mapowanie”, gdy jest dostępne, albo rozwiń „Wolisz Terminal? Komendy i co robią” i wybierz „Kopiuj komendy”. Przy nieznanym stanie sprawdź Serve przed ich wykonaniem. Możesz też sprawdzić plan cienkiego klienta:

   ```bash
   thumbforge mcp remote --print
   ```

   Plan odczytuje stan i drukuje komendy. Port aplikacji pochodzi z lokalnego handshake; dla innej znanej instancji użyj `--port <port-instancji>` z portem różnym od 8445. Brak handshake wymaga jego naprawy. Sprawdź `tailscale serve status`, zajętość 8445 i zachowaj inne mapowania; przy konflikcie przerwij. Każda komenda zachowuje pełną ścieżkę w celu, ponieważ Serve usuwa prefiks mountu. Nie mapuj `/` ani całego `/api` i nie używaj `tailscale serve reset`. Osiem ścieżek to `/mcp`, `/.well-known/oauth-protected-resource/mcp`, `/.well-known/oauth-authorization-server`, `/oauth/mcp/register`, `/oauth/mcp/authorize`, `/oauth/mcp/cancel`, `/oauth/mcp/token` i `/oauth/mcp/revoke`.
5. Wybierz „Sprawdź adres”, a w kreatorze „Sprawdź ponownie”, lub ponów wydruk. Napraw zgłoszone problemy. W kreatorze przejdź przez „Adres”, „Dostęp” i „Połącz”, skopiuj wiadomość przyciskiem „Kopiuj wiadomość” i otwórz link otrzymany od klienta.
6. Porównaj kod na stronie w przeglądarce z kodem w Thumbforge. Przy różnicy wybierz „Odrzuć”. Jeśli pasuje, wybierz „Tylko podgląd” albo „Generowanie za zgodą” i „Zatwierdź”. Pierwsza lokalnie zatwierdzona prośba wiąże konto Tailscale z instalacją i odwołuje stare granty: ich klientów trzeba sparować ponownie. Domyślne ustawienia generowania to 8 obrazów i 30 dni. Dostęp nie jest zgodą na koszt: płatne wywołania nadal wymagają zgody kosztowej, budżetu i Uprawnienia w aplikacji. Po zatwierdzeniu poczekaj na wymianę tokenu i komunikat „Urządzenie połączone”. Jeśli prośba wygasła, rozpocznij ponownie. Przed zatwierdzeniem możesz wybrać „Odrzuć” w aplikacji lub „Anuluj prośbę” na stronie.

## Odwołanie

W Ustawieniach > Dostęp zdalny wybierz „Odwołaj” przy agencie albo „Odwołaj wszystkie”
i potwierdź (przycisk „Odwołaj wszystkie” pojawia się przy więcej niż jednym agencie). Odwołanie nie resetuje powiązanego konta Tailscale. Wyłączenie dostępu zdalnego blokuje aktywne sesje; ponowne włączenie
przywraca niewygasłe zgody. Po wygaśnięciu połącz klienta ponownie i zatwierdź nową
prośbę; nie ma refresh tokenów. Aby zamknąć także wejście sieciowe, po zgodzie usuń
wyłącznie odpowiednie ścieżki poleceniami `off` z planu, sprawdź stan Serve i usuń
niepotrzebny grant ACL. Pozostałe mapowania i reguły zostaw bez zmian.

## Oczekiwanie i wygasłe okno zgody MCP

`tf_status.waitSeconds` przyjmuje liczby całkowite 0-50 (domyślnie 0). Po `pending`
odpytaj ten sam `jobId` ponownie; nie powtarzaj generowania.

Przed pierwszym wywołaniem `tf_generate`, które może otworzyć okno zgody, pokaż użytkownikowi zdjęcia, które sam przekazujesz (`refs`, `setSlot`), oraz model i jakość: po „Tak” w oknie generacja startuje od razu, a okno pokazuje liczbę obrazów, model z jakością, preset, kwotę i Twarz profilu, bez listy zdjęć.
Każde wywołanie `tf_generate` (pierwsze i każde ponowienie) podaje jawnie `provider`, `model` i `quality`, nigdy z Ustawień, a ponowienie dokładnie efektywne wartości z pierwszego planu (pytanie okna zgody i pierwsza odmowa z planem podają `model <dostawca>/<model> (<jakość>)`; wycofany model plan liczy jako następcę, np. `gemini-2.5-flash-image` `standard` jako Nano Banana 2.1 `medium`): bez nich MCP bierze model i jakość z Ustawień w chwili wywołania (gdy Ustawienia ich nie podają: model domyślny presetu albo katalogu, jakość domyślna).
W `refs` przekazuj id albo ścieżki zdjęć `/references/<kategoria>/<id>.png` (sprawdzone w bibliotece albo podane przez użytkownika), w `setSlot` wyłącznie ścieżki (plan rozpoznaje przypisanie slotu po ścieżce), nigdy nazwy wyświetlane: nazwę można przenieść na inne zdjęcie, a id się nie zmienia.
`refs` z wejścia to zdjęcia przekazane, nie lista wysyłana: lokalna reguła presetu (np. ikona w `screen-show` przy zerowej liczbie ikon) wycina zdjęcie (skutek zależy od presetu i przypięć do slotów: odmowa slotu dla zdjęcia przypisanego w `setSlot`, odmowa, gdy bez `profileFace: false` z `refs` nie zostaje żadne zdjęcie, albo plan bez tego zdjęcia), a okno i odmowa nie pokazują listy wynikowej, więc podawaj tylko zdjęcia, których preset użyje.

Okno zgody kosztowej może wygasnąć po 60 s. Gdy narzędzie zwróci odmowę z nowym planem i kwotą (wartości do ponowienia `confirmCost`, a przy `tf_generate` także `confirmProfileFace` i pole `profileFace`), zamknij nieaktualne okno w kliencie.
Pokaż użytkownikowi ten plan w całości: kwotę, a przy `tf_generate` także efektywny model i jakość z pierwszego planu, które przekazujesz jawnie (odmowa z nową kwotą ich nie podaje), Twarz profilu albo jej brak i zdjęcia, które sam wybrałeś (`refs`, `setSlot`), także gdy kwota się nie zmieniła; okno zgody i odmowa tej listy zdjęć nie pokazują. Dopiero po nowej zgodzie ponów z `confirmCost` oraz tym samym
`clientRequestId`; przy `tf_generate` przekaż też `confirmProfileFace` z odmowy (id twarzy albo `"none"`) oraz te same jawne `provider`, `model` i `quality`.
Nie ponawiaj automatycznie: ponowienie uruchamia płatną generację.
Odmowa po kliknięciu „Nie” w oknie zgody („Brak zgody użytkownika: nic nie wygenerowano.”) nie podaje kwoty ani wartości do ponowienia: to koniec wywołania, nie plan do ponowienia.
Tak samo kończą wywołanie odmowa z powodu wyczerpanego budżetu (sesji MCP albo klienta MCP) i błąd planu.
Przy niepewnym wyniku najpierw sprawdź `tf_sessions_list` i `tf_status`.
