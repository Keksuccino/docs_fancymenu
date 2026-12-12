---
title: Skrypty akcji
description: >-
  Spraw, by przyciski i menu wykonywały różne czynności za pomocą skryptów
  akcji. Poznaj wszystkie akcje dostępne w FancyMenu.
sourceBlobSha: 24255726eadbcdd8e9426c58a78c97a6f94626ce
---

# Skrypty akcji

Skrypt akcji to lista czynności, które FancyMenu wykonuje po zajściu określonego zdarzenia, na przykład kliknięciu przycisku lub otwarciu menu. Każda pozycja to akcja: otwarcie menu, dołączenie do serwera, wyświetlenie wiadomości, odtworzenie dźwięku i wiele więcej. Instrukcje takie jak IF i WHILE określają, które akcje zostaną wykonane i jak często.

> [!CAUTION]
> Skrypty akcji mogą zmieniać pliki, łączyć się z serwerami, otwierać linki i wykonywać polecenia. Używaj tylko skryptów z układów, którym ufasz.

<img width="800" alt="Skrypt akcji przycisku tworzony w edytorze układu: Edytuj skrypt akcji, lista wyboru akcji z opcją Pokaż powiadomienie oraz pola tytułu i wiadomości powiadomienia" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_make.gif?raw=true">

# Tworzenie skryptu akcji

1. W edytorze układu kliknij przycisk prawym przyciskiem myszy i wybierz **Edytuj skrypt akcji**.
2. Naciśnij `A`, aby otworzyć listę wyboru akcji.
3. Wyszukaj akcję, kliknij ją, a następnie kliknij **Następny krok**.
4. Skonfiguruj akcję w jej oknie i kliknij **Gotowe**. W przypadku akcji bez ustawień wystarczy kliknąć **Gotowe** na liście wyboru.
5. Kliknij **Gotowe** w edytorze skryptów, a następnie zapisz układ.

Poza edytorem skrypt przycisku uruchamia się po jego kliknięciu:

<img width="800" alt="Kliknięcie przycisku Co nowego? na ekranie tytułowym wyświetla powiadomienie z tytułem i wiadomością o aktualizacji" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_use.gif?raw=true">

> [!TIP]
> Kliknij prawym przyciskiem myszy obszar skryptu i wybierz **Dodaj akcję**, aby wyświetlić listę wszystkich akcji. Kliknij prawym przyciskiem myszy akcję na tej liście, aby dodać ją do ulubionych i przenieść na jej początek.

# Gdzie można używać skryptów akcji

| Miejsce | Kiedy skrypt się uruchamia | Gdzie go edytować |
|---|---|---|
| [Przycisk](/elements#button) | Po kliknięciu przycisku. | Kliknij przycisk prawym przyciskiem myszy -> **Edytuj skrypt akcji** |
| [Suwak](/elements#slider) | Po zmianie wartości suwaka. `$$value` oznacza nową wartość. | Kliknij suwak prawym przyciskiem myszy -> **Edytuj skrypt akcji** |
| [Pole wyboru](/elements#checkbox) | Po zaznaczeniu lub odznaczeniu pola. `$$value` oznacza nowy stan: `true` lub `false`. | Kliknij pole prawym przyciskiem myszy -> **Edytuj skrypt akcji** |
| [Tykać](/elements#ticker) | Zgodnie z ustawieniem **Tryb tykania**: wielokrotnie, raz na sesję gry albo raz po załadowaniu menu. | Kliknij tykać prawym przyciskiem myszy -> **Edytuj skrypt akcji** |
| Otwieranie menu | Po otwarciu menu układu. | Kliknij tło edytora prawym przyciskiem myszy -> **Edytuj skrypt akcji „Otwórz ekran”** |
| Zamykanie menu | Po zamknięciu menu układu. | Kliknij tło edytora prawym przyciskiem myszy -> **Edytuj skrypt akcji „Zamknij ekran”** |
| [Nasłuchiwacze](/listeners) | Po wystąpieniu zdarzenia, na przykład naciśnięciu klawisza lub otrzymaniu wiadomości na czacie. | **Pasek menu -> Dostosowywanie -> Zarządzaj nasłuchiwaczami** |
| [Harmonogramy](/schedulers) | Po upływie określonego czasu, nawet gdy żadne menu nie jest otwarte. | **Pasek menu -> Dostosowywanie -> Zarządzaj harmonogramami** |

Skrypty otwierania i zamykania są również dostępne w menu edytora **Układ -> Właściwości układu**.

# Edytor skryptów

- Akcje są wykonywane od góry do dołu. Pozycje wewnątrz instrukcji lub folderu są wcięte.
- Nowe pozycje dodawane są poniżej zaznaczonej pozycji. Jeśli zaznaczona jest instrukcja lub folder, nowe pozycje trafiają na jego początek.
- Kliknij dwukrotnie wartość, aby edytować ją bezpośrednio na liście. Wartości z krótkim podsumowaniem otwierają osobne okno.
- Przeciągaj pozycje, aby je przenosić. Łańcuchy IF, pętle i foldery można zwinąć małym przełącznikiem przed nimi. Zmienia to tylko widok.
- Pasek po prawej stronie to mapa całego skryptu. Kliknij go, aby przejść do wybranej części.
- Kliknij prawym przyciskiem myszy obszar skryptu, aby wyświetlić pozostałe opcje, takie jak dodawanie instrukcji i **Eksportuj skrypt akcji dla AI** (zobacz [Eksport dla AI](/export-for-ai)).
- Wybranie opcji **Anuluj** lub zamknięcie okna odrzuca zmiany. Jeśli wprowadzono jakieś zmiany, edytor najpierw poprosi o potwierdzenie.

## Skróty klawiszowe

Na macOS użyj `Cmd` zamiast `Ctrl`.

| Skrót | Działanie |
|---|---|
| `A` | Otwiera listę wyboru akcji. |
| `Enter` | Edytuje zaznaczoną pozycję. |
| `Delete` | Usuwa zaznaczoną pozycję. |
| `Up` / `Down` | Zaznacza pozycję powyżej lub poniżej. |
| `Shift + Up` / `Shift + Down` | Przenosi zaznaczoną pozycję w górę lub w dół. |
| `Ctrl + C` / `Ctrl + V` | Kopiuje i wkleja akcję. Nie można kopiować instrukcji ani bloków. |
| `Ctrl + Z` | Cofa ostatnią czynność. |
| `Ctrl + Y` lub `Ctrl + Shift + Z` | Ponawia cofniętą czynność. |
| `Ctrl + S` | Zapisuje skrypt i zamyka edytor, tak jak przycisk **Gotowe**. |

# Instrukcje

Instrukcje określają, które akcje zostaną wykonane i jak często. Dodaj je, klikając prawym przyciskiem myszy obszar skryptu.

## If, Else-If i Else

Opcja **Dodaj instrukcję IF** prosi o podanie [warunków](/conditions). Akcje wewnątrz IF są wykonywane tylko wtedy, gdy warunki są spełnione.

Kliknij IF prawym przyciskiem myszy, aby dodać kolejne elementy do łańcucha:

- **Dodaj instrukcję ELSE-IF**: sprawdza własne warunki, jeśli poprzedzająca je instrukcja IF nie została wykonana.
- **Dodaj instrukcję ELSE**: uruchamia się, jeśli nie uruchomił się żaden wcześniejszy element łańcucha.

Na przykład instrukcja IF z warunkiem **Układ jest włączony** może wyświetlać powiadomienie tylko wtedy, gdy włączony jest zimowy układ, a instrukcja ELSE może w przeciwnym razie odtworzyć dźwięk.

## Pętla While

Opcja **Dodaj pętlę WHILE** powtarza znajdujące się w niej akcje tak długo, jak spełnione są jej [warunki](/conditions).

Każde uruchomienie pętli kończy się po 3 sekundach, dzięki czemu nieskończona pętla nie może zawiesić gry. Nie jest to zegar: jeśli coś ma się wydarzyć później lub powtarzać, użyj bloku [Wykonaj później](#execute-later), elementu [Tykać](/elements#ticker) albo [harmonogramu](/schedulers).

## Pętla For Each

Opcja **Dodaj pętlę FOR EACH** wykonuje znajdujące się w niej akcje raz dla każdego elementu [zmiennej listowej](/variables#text-and-list-variables), od pierwszego do ostatniego.

- `$$list_entry` oznacza bieżący element, a `$$list_index` — jego indeks. Indeks pierwszego elementu to 0.
- Obie zmienne działają w wartościach akcji i warunkach wewnątrz pętli.
- Wpisz nazwę listy bez `$$`, na przykład `quest_log`. W nazwie można używać symboli zastępczych.
- Pętla odczytuje listę tylko raz, przy uruchomieniu, więc akcje znajdujące się w niej mogą bezpiecznie modyfikować listę.
- Podobnie jak w przypadku pętli WHILE, każde uruchomienie kończy się po 3 sekundach.

Przykłady znajdziesz w sekcji [Przechodzenie przez listę](/variables#going-through-a-list).

# Bloki

Bloki zmieniają moment uruchamiania akcji lub pomagają uporządkować skrypt. Dodaj je, klikając prawym przyciskiem myszy obszar skryptu.

## Blok opóźniający

Opcja **Dodaj blok DELAY GATE** wstrzymuje jego akcje na określony czas w milisekundach (`1000` to jedna sekunda).

- Przy pierwszym dotarciu skryptu do bloku uruchamia się odliczanie, a jego akcje są pomijane. Pozostała część skryptu jest od razu wykonywana dalej.
- Jeśli skrypt ponownie dotrze do bloku przed upływem czasu, akcje znów zostaną pominięte.
- Od tej chwili akcje są wykonywane za każdym razem, gdy skrypt dotrze do bloku.
- W skryptach elementów odliczanie rozpoczyna się od nowa po ponownym otwarciu lub zmianie rozmiaru menu.

Blok ten sprawdza się w przypadku [elementów Tykać](/elements#ticker), na przykład gdy coś ma się wyświetlić dopiero po kilku sekundach od otwarcia menu. Sam z siebie niczego nie uruchamia — do tego służy opcja Wykonaj później.

## Wykonaj później

Opcja **Dodaj blok EXECUTE LATER** uruchamia znajdujące się w nim akcje jeden raz po określonym czasie w milisekundach. Pozostała część skryptu jest od razu wykonywana dalej.

Za każdym razem, gdy skrypt dotrze do bloku, rozpoczyna się nowe odliczanie. Sprawdza się to w skryptach uruchamianych tylko raz, na przykład po kliknięciu przycisku lub otwarciu menu.

## Folder

Opcja **Dodaj folder** grupuje akcje pod wybraną nazwą. Wykonuje wszystkie zawarte w nim akcje i służy tylko do porządkowania długich skryptów. Kliknij dwukrotnie nazwę folderu, aby ją zmienić.

## Komentarz

Opcja **Dodaj komentarz** dodaje notatkę dla siebie. Nie wykonuje żadnej czynności. Kliknij komentarz dwukrotnie, aby go edytować.

# Jak działają skrypty

- Akcje są wykonywane od góry do dołu. Jeśli akcja się nie powiedzie, w dzienniku gry zostanie zapisany błąd, ale reszta skryptu będzie nadal wykonywana.
- Symbole zastępcze w wartościach są zastępowane bieżącymi wartościami w chwili uruchomienia akcji. Dzięki temu akcja widzi zmiany wprowadzone przez wcześniejsze akcje.
- Pobieranie plików, rozpakowywanie archiwów ZIP i żądania internetowe są wykonywane w tle. Kolejna akcja na nie nie czeka. Aby uruchomić akcje po ich zakończeniu, użyj nasłuchiwaczy [**Po pobraniu pliku przez akcję**](/listeners#on-file-downloaded-via-action) i [**Po rozpakowaniu ZIP przez akcję**](/listeners#on-zip-extracted-via-action) albo zmiennej odpowiedzi akcji [**Wyślij żądanie HTTP**](#send-http-request).

# Wartości akcji

Większość akcji wymaga wartości, na przykład adresu serwera. Proste wartości to wpisywany tekst. Akcje z większą liczbą ustawień mają własne okno.

## Symbole zastępcze

Wartości mogą zawierać [symbole zastępcze](/placeholders), na przykład nazwę gracza. Są one zastępowane, gdy uruchamia się akcja:

```
/say Witaj ponownie, {"placeholder":"playername"}!
```

## Zmienne $$

Wpisz `$$` i nazwę zmiennej, aby użyć jej wartości w akcji lub warunku. Wielkość liter w nazwach ma znaczenie. Działa to z dwoma rodzajami zmiennych:

### Własne zmienne

Każda zmienna utworzona w **pasek menu -> Dostosowywanie -> Zarządzaj zmiennymi** działa z `$$` i swoją nazwą. Zmienna o nazwie `coins` to `$$coins` w każdym skrypcie. Na przykład akcja **Wyświetl na czacie [po stronie klienta]** z poniższą wartością poinformuje gracza, ile ma monet:

```
&6Masz $$coins monet!
```

Zobacz [Zmienne](/variables), aby dowiedzieć się, jak je tworzyć i zmieniać.

### Zmienne skryptu

Niektóre funkcje udostępniają skryptowi własne zmienne:

- [Suwak](/elements#slider) udostępnia `$$value`, czyli nową wartość.
- [Pole wyboru](/elements#checkbox) udostępnia `$$value`, czyli nowy stan: `true` lub `false`.
- [Pętla For Each](#for-each-loop) udostępnia `$$list_entry` i `$$list_index`.
- Każdy [nasłuchiwacz](/listeners#listener-variables) wymienia udostępniane przez siebie zmienne, na przykład klawisz, który został naciśnięty.

Zmienne te istnieją tylko podczas działania skryptu. Jeśli jedna z nich ma taką samą nazwę jak Twoja zmienna, `$$name` oznacza zmienną skryptu.

# Wszystkie akcje

Wszystkie akcje dostępne w FancyMenu, pogrupowane według ich działania.

## Ekrany i menu

### Otwórz ekran lub niestandardowe GUI

**Identyfikator:** `opengui`

Otwiera menu gry, moda lub [niestandardowe GUI](/custom-guis).

**Wartość:** [identyfikator ekranu](/screen-identifiers), na przykład `options_screen`

Wielkość liter ma znaczenie. Niektórych menu modów nie można otworzyć w ten sposób. W takim przypadku użyj opcji [**Naśladuj przycisk gry/moda**](#mimic-vanillamod-button) na przycisku, który otwiera dane menu.

### Zamknij ekran

**Identyfikator:** `closegui`

Zamyka otwarte menu. Jeśli gracz nie znajduje się w świecie, otwiera się ekran tytułowy.

**Wartość:** brak

### Odśwież ekran

**Identyfikator:** `update_screen`

Odbudowuje otwarte menu, tak jak dzieje się to po zmianie rozmiaru okna. Przydatne po zmianie skali GUI lub innych opcji.

**Wartość:** brak

### Wróć do poprzedniego ekranu

**Identyfikator:** `back_to_last_screen`

Wraca do wcześniej otwartego menu. W przypadku [niestandardowego GUI](/custom-guis) jest to menu, z którego je otwarto.

**Wartość:** brak

### Pokaż powiadomienie

**Identyfikator:** `show_toast`

Wyświetla powiadomienie w prawym górnym rogu. Skonfiguruj je w osobnym oknie:

- **Szerokość powiadomienia**: od 120 do 320 pikseli.
- **Czas wyświetlania (ms)**: jak długo ma być widoczne — od 1 sekundy (`1000`) do 10 minut.
- **Tytuł** i **Wiadomość**: tekst z [kodami formatowania](/text-formatting#minecraft-text-formatting) albo w formacie JSON komponentu tekstowego Minecrafta.
- **Źródło tekstury ikony** i **Źródło tekstury tła**: opcjonalne [obrazy](/resources). Ikony najlepiej wyglądają w rozmiarze 20x20 pikseli, a tła powinny mieć 32 piksele wysokości i szerokość dopasowaną do powiadomienia.

### Naśladuj przycisk gry/moda

**Identyfikator:** `mimicbutton`

Klika przycisk gry lub moda tak, jakby zrobił to gracz.

**Wartość:** [lokator widżetu](/widget-locators) przycisku, na przykład `title_screen:mc_titlescreen_options_button`

Aby go uzyskać, kliknij przycisk w edytorze prawym przyciskiem myszy i wybierz **Kopiuj lokator widżetu**.

## Układy i elementy

### Przełącz układ

**Identyfikator:** `toggle_layout`

Wyłącza włączony układ lub włącza wyłączony.

**Wartość:** nazwa układu bez `.txt`, na przykład `winter_title_screen`

### Włącz układ

**Identyfikator:** `enable_layout`

Włącza układ.

**Wartość:** nazwa układu bez `.txt`

### Wyłącz układ

**Identyfikator:** `disable_layout`

Wyłącza układ.

**Wartość:** nazwa układu bez `.txt`

Wszystkie trzy akcje układu zapisują zmianę i natychmiast odświeżają otwarte menu. Wielkość liter w nazwie ma znaczenie.

### Przełącz animator elementu

**Identyfikator:** `toggle_element_animator`

Włącza wyłączony [animator elementu](/element-animator) lub wyłącza włączony. Animacja rozpoczyna się od początku. Stan zostaje zapisany.

**Wartość:** identyfikator animatora elementu

### Włącz animator elementu

**Identyfikator:** `enable_element_animator`

Włącza [animator elementu](/element-animator). Jeśli był wyłączony, animacja rozpoczyna się od początku.

**Wartość:** identyfikator animatora elementu

### Wyłącz animator elementu

**Identyfikator:** `disable_element_animator`

Wyłącza [animator elementu](/element-animator) i resetuje jego animację.

**Wartość:** identyfikator animatora elementu

### Resetuj animator elementu

**Identyfikator:** `reset_element_animator`

Rozpoczyna animację [animatora elementu](/element-animator) od początku, nie włączając ani nie wyłączając go.

**Wartość:** identyfikator animatora elementu

### Ustaw wartość pola tekstowego

**Identyfikator:** `set_text_input_field_value`

Ustawia tekst w [polu tekstowym](/elements#text-input-field) FancyMenu lub gry.

**Wartość:** `element_identifier|||text|||force`

Jeśli `force` ma wartość `true`, tekst zmieni się również wtedy, gdy pole jest wyłączone (nieaktywne).

### Przewiń element

**Identyfikator:** `scroll_scroll_area`

Przewija [obszar przewijania](/scrollable-areas) lub element [Tekst](/elements#text). Ustawienia znajdują się w osobnym oknie:

- **Identyfikator przewijanego elementu**: obszar lub tekst do przewinięcia.
- **Przewiń do**:
  - **Początek** lub **Koniec**.
  - **Pozycja**: **Pozycja pozioma** i **Pozycja pionowa** w pikselach. Jedną wartość można pozostawić pustą, aby jej nie zmieniać.
  - **Element** (tylko obszary): przewija do momentu, gdy element o **Identyfikatorze elementu, do którego przewinąć**, znajdzie się na początku.
  - **Numer wiersza** (tylko tekst): pierwszy wiersz ma numer `1`.
  - **Wiersz z tekstem** (tylko tekst): pierwszy wiersz zawierający **Tekst w wierszu**. Wielkość liter nie ma znaczenia.
- **Płynne przewijanie**: przewija płynnie zamiast przeskakiwać. Wymaga włączenia płynnego przewijania dla elementu.

Nie robi nic, jeśli taki element nie istnieje.

## Dźwięk i wideo

### Następny utwór

**Identyfikator:** `audio_next_track`

Przechodzi do następnego utworu w [elemencie Audio](/elements#audio).

**Wartość:** identyfikator elementu Audio, na przykład `menu_music`

### Poprzedni utwór

**Identyfikator:** `audio_previous_track`

Wraca do poprzedniego utworu w [elemencie Audio](/elements#audio).

**Wartość:** identyfikator elementu Audio

### Ustaw głośność utworu

**Identyfikator:** `set_audio_element_volume`

Ustawia głośność [elementu Audio](/elements#audio) od `0.0` (0%) do `1.0` (100%).

**Wartość:** `element_identifier:volume`, na przykład `menu_music:0.5`

### Przełącz odtwarzanie/wstrzymanie utworu

**Identyfikator:** `audio_toggle_play`

Wstrzymuje odtwarzany [element Audio](/elements#audio) lub odtwarza wstrzymany.

**Wartość:** identyfikator elementu Audio

### Odtwórz dźwięk

**Identyfikator:** `play_audio`

Odtwarza plik dźwiękowy jeden raz. Ustawienia znajdują się w osobnym oknie: **Źródło dźwięku**, **Kanał dźwięku** i **Głośność podstawowa** (do 100%).

- FancyMenu czeka do dziesięciu sekund na załadowanie dźwięku.
- Nie działa w elemencie [Tykać](/elements#ticker) uruchamianym w tle (asynchronicznie). Zamiast tego FancyMenu wyświetli błąd.

Akcja [**Zatrzymaj wszystkie dźwięki akcji**](#stop-all-action-audios) zatrzymuje dźwięki uruchomione tą akcją.

### Zatrzymaj wszystkie dźwięki akcji

**Identyfikator:** `stop_all_action_audios`

Zatrzymuje wszystkie dźwięki uruchomione akcją [**Odtwórz dźwięk**](#play-audio). Elementy Audio, dźwięki menu i dźwięki przycisków są odtwarzane dalej.

**Wartość:** brak

### Ustaw głośność elementu wideo

**Identyfikator:** `set_video_element_volume`

Ustawia głośność [elementu wideo](/video) od `0.0` (0%) do `1.0` (100%).

**Wartość:** `video_element_identifier:volume`

### Ustaw czas odtwarzania elementu wideo

**Identyfikator:** `set_video_element_play_time`

Przechodzi do wybranego miejsca w [elemencie wideo](/video), podanego w milisekundach.

**Wartość:** `video_element_identifier:time_in_ms`, na przykład `intro_video:30000`

### Przełącz wstrzymanie elementu wideo

**Identyfikator:** `toggle_video_element_pause_state`

Wstrzymuje odtwarzany [element wideo](/video) lub odtwarza wstrzymany.

**Wartość:** identyfikator elementu wideo

### Ustaw głośność tła wideo

**Identyfikator:** `set_video_menu_background_volume`

Ustawia głośność [tła menu wideo](/video) od `0.0` (0%) do `1.0` (100%).

**Wartość:** `background_identifier:volume`

> [!NOTE]
> Aby uzyskać identyfikator tła menu, kliknij tło edytora prawym przyciskiem myszy i wybierz **Kopiuj identyfikator tła**.

### Ustaw czas odtwarzania tła wideo

**Identyfikator:** `set_video_menu_background_play_time`

Przechodzi do wybranego miejsca w [tle menu wideo](/video), podanego w milisekundach.

**Wartość:** `background_identifier:time_in_ms`

### Przełącz wstrzymanie tła wideo

**Identyfikator:** `toggle_video_menu_background_pause_state`

Wstrzymuje odtwarzane [tło menu wideo](/video) lub odtwarza wstrzymane.

**Wartość:** identyfikator tła menu

## Światy i serwery

### Dołącz do serwera

**Identyfikator:** `joinserver`

Łączy z serwerem Minecrafta.

**Wartość:** `adres` lub `adres:port`, na przykład `play.example.net`

Jeśli nie podano portu, używany jest `25565`. Gdy świat lub serwer jest już załadowany, zamiast tego wyświetla się błąd. Serwery spoza listy serwerów zostają do niej dodane.

### Wejdź do świata

**Identyfikator:** `loadworld`

Wczytuje świat dla jednego gracza.

**Wartość:** nazwa folderu świata w `saves`, na przykład `Survival Island`

Nie robi nic, jeśli taki świat nie istnieje. Gdy świat lub serwer jest już załadowany, zamiast tego wyświetla się błąd.

### Wejdź do ostatniego świata / dołącz do ostatniego serwera

**Identyfikator:** `join_last_world`

Wczytuje świat lub łączy z serwerem, na którym gracz grał ostatnio.

**Wartość:** brak

Gdy świat lub serwer jest już załadowany, zamiast tego wyświetla się błąd. Serwer spoza listy serwerów zostaje do niej dodany.

### Opuść świat lub serwer

**Identyfikator:** `disconnect_server_or_world`

Opuszcza świat lub serwer i otwiera menu.

**Wartość:** [identyfikator ekranu](/screen-identifiers) menu do otwarcia, na przykład `title_screen`

Działa tylko wtedy, gdy świat jest załadowany. Obsługiwane są również [niestandardowe GUI](/custom-guis). Jeśli menu nie można otworzyć, otworzy się ekran tytułowy.

## Czat i polecenia

### Wyślij wiadomość na czacie / polecenie

**Identyfikator:** `sendmessage`

Wysyła wiadomość na czacie lub wykonuje polecenie, tak jakby wpisał je gracz.

**Wartość:** wiadomość albo polecenie poprzedzone ukośnikiem `/`, na przykład `/spawn`

### Wykonaj polecenie jako serwer zintegrowany

**Identyfikator:** `execute_command_as_integrated_server`

Wykonuje polecenie w trybie dla jednego gracza jako serwer, niezależnie od uprawnień gracza i ustawienia oszustw.

**Wartość:** polecenie, na przykład `/give @p minecraft:diamond 1`

> [!WARNING]
> Działa tylko w trybie dla jednego gracza, gdy świat nie jest otwarty dla sieci LAN. W pozostałych przypadkach nic nie robi.

### Wklej do czatu

**Identyfikator:** `paste_to_chat`

Wstawia tekst do pola wpisywania na czacie, gdy świat jest załadowany. Jeśli czat nie jest otwarty, otworzy się z wstawionym tekstem.

**Wartość:** `true:text` dodaje tekst do już wpisanego, a `false:text` zastępuje go

### Wyświetl na czacie [po stronie klienta]

**Identyfikator:** `display_in_chat_client_side`

Wyświetla wiadomość na czacie, którą widzi tylko dany gracz. Nic nie jest wysyłane na serwer.

**Wartość:** tekst z [kodami formatowania](/text-formatting#minecraft-text-formatting) albo w formacie JSON komponentu tekstowego Minecrafta, na przykład `&aWitaj ponownie!`

Nie robi nic, jeśli żaden świat nie jest załadowany.

## Zmienne i listy

### Ustaw wartość zmiennej (zmienna FM)

**Identyfikator:** `set_variable`

Ustawia [zmienną](/variables).

**Wartość:** `variable_name:value`, na przykład `coins:100`

- Tylko pierwszy znak `:` oddziela nazwę od wartości.
- [Zmienne listowe](/variables#text-and-list-variables) pozostają listami: tablica JSON, na przykład `["a","b"]`, staje się ich elementami; inny tekst staje się jedynym elementem, a pusty tekst czyści listę.

### Usuń zmienną (zmienna FM)

**Identyfikator:** `delete_variable`

Całkowicie usuwa [zmienną](/variables). Pozostałe zmienne pozostają bez zmian. Aby tylko ją wyczyścić, użyj akcji [**Ustaw wartość zmiennej (zmienna FM)**](#set-variable-value-fm-variable).

**Wartość:** nazwa zmiennej

### Wyczyść wszystkie zmienne (zmienna FM)

**Identyfikator:** `clear_variables`

Usuwa wszystkie [zmienne](/variables), zarówno tekstowe, jak i listowe.

**Wartość:** brak

### Dodaj element do listy (zmienna FM)

**Identyfikator:** `add_to_list`

Dodaje element do [zmiennej listowej](/variables#list-actions).

- **Zmienna listowa**: nazwa listy. Jeśli zmienna o tej nazwie jeszcze nie istnieje, akcja utworzy listę.
- **Nowy element**: tekst elementu.
- **Indeks (opcjonalnie)**: miejsce, w którym ma się znaleźć element. Pozostaw to pole puste, aby dodać go na końcu. Kolejne elementy zostaną przesunięte o jedno miejsce.
- **Pomiń, jeśli element już znajduje się na liście**: nie dodaje elementu, jeśli lista zawiera już tekst o tej samej wartości. Opcja **Ignoruj wielkość liter** sprawia, że `Apple` i `apple` są traktowane jako takie same.

### Ustaw element listy (zmienna FM)

**Identyfikator:** `set_list_entry`

Zastępuje element pod **Indeksem** w [zmiennej listowej](/variables#list-actions) nową **Wartością**. Nie robi nic, jeśli lista nie zawiera elementu pod tym indeksem.

### Usuń element z listy (zmienna FM)

**Identyfikator:** `remove_from_list`

Usuwa elementy ze [zmiennej listowej](/variables#list-actions). Opcja **Usuń** określa, które elementy zostaną usunięte:

- **Element pod indeksem**: element o podanym indeksie.
- **Pierwsze dopasowanie**: pierwszy element, którego tekst dokładnie odpowiada **Wartości do usunięcia**.
- **Wszystkie dopasowania**: wszystkie elementy o tej wartości.

Opcja **Ignoruj wielkość liter** sprawia, że `Apple` i `apple` są traktowane jako takie same.

### Wyczyść listę (zmienna FM)

**Identyfikator:** `clear_list`

Usuwa wszystkie elementy [zmiennej listowej](/variables#list-actions). Pusta lista pozostaje.

### Ustaw listę (zmienna FM)

**Identyfikator:** `set_list`

Zastępuje wszystkie elementy [zmiennej listowej](/variables#list-actions). Opcja **Pobierz elementy z** określa ich źródło:

- **Podziel tekst**: dzieli **Tekst do podzielenia** według **Separatora**, na przykład `,`. Pusty separator dzieli tekst przy znakach nowej linii. Opcja **Usuń spacje z elementów** usuwa spacje z początku i końca, a **Pomiń puste elementy** nie dodaje pustych elementów.
- **Tablica JSON**: używa elementów tablicy, takiej jak `["Diamonds","Emeralds"]`, albo `$$other_list`, aby skopiować inną listę. Inny tekst staje się jedynym elementem, a pusty tekst czyści listę.

W oknie wyświetlany jest podgląd elementów.

### Uporządkuj listę (zmienna FM)

**Identyfikator:** `arrange_list`

Zmienia kolejność elementów [zmiennej listowej](/variables#list-actions). Dostępne opcje **Kolejności**:

- **Sortuj A–Z** i **Sortuj Z–A**: sortowanie alfabetyczne.
- **Liczby, od najmniejszej** i **Liczby, od największej**: sortowanie według wartości liczbowej. Elementy, które nie są liczbami, trafiają na koniec.
- **Odwróć kolejność**: ostatni element staje się pierwszym.
- **Pomieszaj**: losowa kolejność.
- **Usuń duplikaty**: pozostawia tylko pierwsze wystąpienie każdej wartości.

We wszystkich akcjach dotyczących list pierwszy element ma indeks `0`, a `-1` oznacza ostatni element. Nazwa listy może zawierać symbole zastępcze, a jeśli poprzedzisz ją przez `$$`, akcja użyje wartości tej zmiennej jako nazwy listy. Zmienne tekstowe, które mają już wartość, pozostają bez zmian, a akcja zapisuje ostrzeżenie w dzienniku gry.

## Sieć i internet

### Otwórz adres URL w przeglądarce

**Identyfikator:** `openlink`

Otwiera stronę w domyślnej przeglądarce lub nową wiadomość w domyślnej aplikacji pocztowej, bez wcześniejszego pytania.

**Wartość:** link, na przykład `https://discord.gg/example`

- Linki do stron zaczynają się od `https://` lub `http://`.
- Linki do poczty zaczynają się od `mailto:` i mogą zawierać pola `to`, `cc`, `bcc`, `subject` i `body`, na przykład `mailto:feedback@example.com?subject=Modpack%20Feedback`. `%20` oznacza spację.

Używaj tylko linków, którym ufasz.

### Wyślij żądanie HTTP

**Identyfikator:** `send_http_request`

Wysyła żądanie internetowe w tle. Odpowiedź można zapisać w dzienniku gry lub w zmiennej.

| Ustawienie | Działanie |
|---|---|
| URL | Adres HTTP lub HTTPS. |
| Metoda | `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD` lub `OPTIONS`. |
| Treść | Wysyłane dane. Nie są wysyłane przy użyciu metod `GET` i `HEAD`. |
| Typ zawartości | Wartość nagłówka `Content-Type` treści, na przykład `application/json`. |
| Limit czasu | Liczba sekund oczekiwania na połączenie i odpowiedź. |
| Zapisz odpowiedź w dzienniku | Zapisuje odpowiedź w dzienniku gry. |
| Zmienna odpowiedzi | Zapisuje odpowiedź w tej zmiennej po jej otrzymaniu. |
| Odpowiedź w jednym wierszu | Usuwa znaki nowej linii z odpowiedzi przed jej zapisaniem. |
| Uwierzytelnianie | Brak, Basic, Bearer lub klucz API. |
| Nagłówki | Dodatkowe nagłówki żądania. |

Kolejna akcja nie czeka na odpowiedź. Odpowiedzi zawierające błędy również są zapisywane w dzienniku i zmiennej. Nie umieszczaj w akcji haseł ani tokenów dostępu — każda osoba mająca dostęp do układu może je odczytać.

### Wyślij dane FM na serwer

**Identyfikator:** `send_fm_data_to_server`

Wysyła [dane FM](/fm-data) na serwer, na którym również musi być zainstalowane FancyMenu.

**Wartość:** `data_identifier||data`

### Połącz z serwerem zdalnym

**Identyfikator:** `connect_to_remote_server`

Łączy się ze zdalnym serwerem lub używa już otwartego połączenia.

**Wartość:** adres serwera, na przykład `wss://example.com/ws`

Informacje o obsługiwanych adresach znajdziesz w sekcji [Komunikacja ze zdalnym serwerem](/remote-server-communication#url-modes).

### Wyślij dane do serwera zdalnego

**Identyfikator:** `send_data_to_remote_server`

Wysyła tekst do serwera zdalnego i w razie potrzeby najpierw nawiązuje połączenie.

**Wartość:** `server_address||data`

### Zamknij połączenie z serwerem zdalnym

**Identyfikator:** `close_remote_server_connection`

Zamyka jedno połączenie z serwerem zdalnym.

**Wartość:** jego identyfikator żądania, zwykle `$$request_id` z nasłuchiwacza [**Po połączeniu z serwerem zdalnym**](/listeners#on-remote-server-connected)

### Zamknij wszystkie połączenia z serwerami zdalnymi

**Identyfikator:** `close_all_remote_server_connections`

Zamyka wszystkie połączenia z serwerami zdalnymi otwarte przez FancyMenu.

**Wartość:** brak

## Pliki

Akcje plików działają tylko wewnątrz folderu gry (folderu instancji). Ścieżki zaczynające się od `.minecraft/` używają domyślnego folderu `.minecraft`, który może być innym folderem.

Aby chronić komputery graczy:

- Akcje plików mogą tworzyć tylko pliki z danymi, takie jak pliki konfiguracyjne, obrazy, pliki dźwiękowe i tekstowe.
- W folderze `mods` akcje plików mogą tylko zmieniać nazwy plików.
- Pliki programu uruchamiającego i samej instalacji Minecrafta można odczytywać, ale nie zmieniać.
- Dostęp do niektórych folderów programu uruchamiającego i mod loadera jest zablokowany.

Gdy FancyMenu coś zablokuje, wyświetli graczowi ostrzeżenie z informacją o zablokowanej czynności i jej przyczynie.

### Utwórz plik w folderze gry

**Identyfikator:** `create_file_in_game_dir`

Tworzy pusty plik. W razie potrzeby tworzone są również brakujące foldery. Istniejący plik pozostaje bez zmian.

**Wartość:** ścieżka do pliku, na przykład `config/mymodpack/first_start.txt`

### Usuń plik/folder z folderu gry

**Identyfikator:** `delete_file_in_game_dir`

Usuwa plik lub folder wraz z całą jego zawartością.

**Wartość:** ścieżka, na przykład `config/mymodpack/cache.txt`

Jeśli na końcu ścieżki znajduje się `*`, na przykład `config/downloads/*`, usunięte zostaną wszystkie pliki znajdujące się bezpośrednio w tym folderze, ale sam folder i zawarte w nim foldery pozostaną.

### Kopiuj plik/folder w folderze gry

**Identyfikator:** `copy_file_in_game_dir`

Kopiuje plik lub folder wraz z całą jego zawartością.

**Wartość:** `źródło||miejsce_docelowe`, na przykład `config/presets/default.json||config/mymod/settings.json`

- Jeśli na końcu ścieżki źródłowej znajduje się `*`, na przykład `config/presets/*||config/mymod/`, kopiowane są wszystkie pliki znajdujące się bezpośrednio w tym folderze, ale nie foldery. Miejsce docelowe jest wtedy folderem i zostanie utworzone w razie potrzeby.
- Istniejące pliki nie są nadpisywane: jeśli miejsce docelowe już istnieje, akcja kończy się niepowodzeniem.

### Przenieś plik/folder w folderze gry

**Identyfikator:** `move_file_in_game_dir`

Przenosi plik lub folder wraz z całą jego zawartością.

**Wartość:** `źródło||miejsce_docelowe`

Znak `*` na końcu ścieżki źródłowej działa tak samo jak w przypadku akcji [**Kopiuj plik/folder w folderze gry**](#copy-filefolder-in-game-directory). Istniejące pliki nie są nadpisywane.

### Zmień nazwę pliku/folderu w folderze gry

**Identyfikator:** `rename_file_in_game_dir`

Zmienia nazwę pliku lub folderu. Akcja kończy się niepowodzeniem, jeśli nowa nazwa jest już zajęta.

**Wartość:** `ścieżka||nowa_nazwa`, na przykład `config/mymod/old_name.txt||new_name.txt`

Aby wyłączyć moda, dodaj `.disabled` na końcu nazwy jego pliku:

```
mods/examplemod-1.0.jar||examplemod-1.0.jar.disabled
```

### Pobierz plik do folderu gry

**Identyfikator:** `download_file_to_game_dir`

Pobiera plik do folderu w tle.

**Wartość:** `url||folder_docelowy`, na przykład `https://example.com/pack.zip||downloads`

- Druga część to folder, a nie nazwa pliku. FancyMenu pobiera nazwę z pliku lub linku.
- Plik o tej samej nazwie zostanie nadpisany.
- Nasłuchiwacz [**Po pobraniu pliku przez akcję**](/listeners#on-file-downloaded-via-action) uruchamia się po zakończeniu pobierania lub wystąpieniu błędu. W przypadku powodzenia jego zmienna `$$target_file_path` zawiera ścieżkę zapisanego pliku.

### Rozpakuj plik ZIP w folderze gry

**Identyfikator:** `extract_zip_file_in_game_dir`

Rozpakowuje plik ZIP do folderu w tle.

**Wartość:** `ścieżka_do_zip||folder_docelowy`, na przykład `downloads/pack.zip||resourcepacks/MyPack`

Pliki o tych samych nazwach zostaną zastąpione. Nie jest tworzony dodatkowy folder o nazwie takiej jak plik ZIP. Po zakończeniu uruchamia się nasłuchiwacz [**Po rozpakowaniu ZIP przez akcję**](/listeners#on-zip-extracted-via-action). Rozpakowuj tylko pliki ZIP, którym ufasz.

### Otwórz plik/folder w folderze gry

**Identyfikator:** `open_file_folder_in_game_dir`

Otwiera folder w menedżerze plików lub plik za pomocą programu, z którego system domyślnie korzysta dla danego typu pliku.

**Wartość:** ścieżka, na przykład `screenshots`

Otwierane są foldery i pliki następujących typów:

| Typ | Rozszerzenia plików |
|---|---|
| Obrazy | `png`, `apng`, `jpg`, `jpeg`, `jpe`, `jfif`, `gif`, `bmp`, `webp`, `tif`, `tiff`, `ico`, `avif`, `heic`, `heif`, `tga` |
| Dźwięk | `mp3`, `ogg`, `oga`, `opus`, `wav`, `flac`, `m4a`, `aac`, `aif`, `aiff`, `mid`, `midi` |
| Wideo | `mp4`, `m4v`, `webm`, `mkv`, `mov`, `avi`, `ogv`, `mpg`, `mpeg` |
| Tekst i konfiguracja | `txt`, `log`, `json`, `json5`, `jsonc`, `md`, `toml`, `yml`, `yaml`, `properties`, `cfg`, `conf`, `ini`, `mcmeta`, `lang`, `snbt`, `mcfunction`, `fsh`, `vsh`, `glsl` |

Przez 10 sekund po otwarciu pliku akcje plików nie mogą zmieniać, przenosić ani usuwać otwartego pliku ani folderów, w których się znajduje.

### Zapisz tekst w pliku w folderze gry

**Identyfikator:** `write_file_in_game_dir`

Zapisuje tekst w pliku. W razie potrzeby plik i jego foldery zostaną utworzone.

**Wartość:** `ścieżka|||tekst|||append`, na przykład `config/mymodpack/log.txt|||Dołączono do serwera\n|||true`

`\n` rozpoczyna nowy wiersz. Jeśli `append` ma wartość `true`, tekst zostaje dodany na końcu pliku; jeśli `false`, zastępuje jego zawartość.

### Wybierz plik z systemu

**Identyfikator:** `select_file_to_game_dir`

Otwiera systemowe okno wyboru pliku i kopiuje wybrany plik do folderu gry.

**Wartość:** `ścieżka_docelowa|||nazwa_filtra|||rozszerzenia|||nadpisz`, na przykład `config/fancymenu/assets/background.png|||Images|||png;jpg|||true`

- `target_path` to pełna ścieżka kopii wraz z nazwą pliku.
- Rozszerzenia oddziel średnikiem `;` lub przecinkiem `,`. Jeśli ich nie podasz, można wybrać dowolny plik.
- Jeśli `overwrite` ma wartość `false`, akcja kończy się niepowodzeniem, gdy plik już istnieje.

Nasłuchiwacz [**Po wybraniu pliku**](/listeners#on-file-selected) uruchamia się po skopiowaniu pliku, anulowaniu wyboru lub wystąpieniu błędu.

## Gra i FancyMenu

### Zamknij Minecrafta

**Identyfikator:** `quitgame`

Zamyka grę.

**Wartość:** brak

### Ustaw opcję Minecrafta

**Identyfikator:** `edit_minecraft_option`

Zmienia opcję Minecrafta, na przykład zasięg renderowania lub skalę GUI.

**Wartość:** `option_name:value`, na przykład `renderDistance:12`

Nazwy opcji znajdziesz w sekcji [Opcje Minecrafta](/minecraft-options).

### Naśladuj przypisanie klawisza

**Identyfikator:** `mimic_keybind`

Naciska przypisany klawisz Minecrafta, na przykład skoku lub skradania, i może go przytrzymać.

**Wartość:** `keybind|||hold|||duration_ms`, na przykład `key.jump|||false|||1000`

| Część | Znaczenie |
|---|---|
| `keybind` | Identyfikator przypisanego klawisza, na przykład `key.jump` lub `key.sneak`. |
| `hold` | `true` przytrzymuje klawisz, `false` naciska go raz. |
| `duration_ms` | Czas przytrzymania klawisza w milisekundach. Domyślnie `1000`. |

### Zarządzaj paczką zasobów

**Identyfikator:** `manage_resource_pack`

Włącza lub wyłącza paczkę zasobów. Skonfiguruj akcję w osobnym oknie:

- **Docelowa paczka zasobów**: nazwa paczki widoczna na ekranie Paczek zasobów. Wielkość liter nie ma znaczenia.
- **Tryb działania**: **Włącz**, **Wyłącz** lub **Przełącz**.
- **Przeładuj zasoby**: ponownie wczytuje paczki zasobów zaraz po zmianie. Wyłącz tę opcję, aby zrobić to później, na przykład za pomocą akcji [**Przeładuj paczki zasobów**](#reload-resource-packs).

Nie można wyłączać paczek wymaganych przez grę.

### Przeładuj paczki zasobów

**Identyfikator:** `reload_resource_packs`

Ponownie wczytuje paczki zasobów, tak jak skrót `F3 + T`. Przez pięć sekund po przeładowaniu akcja nic nie robi, aby nie można było uruchamiać jej wielokrotnie.

**Wartość:** brak

### Przeładuj FancyMenu

**Identyfikator:** `reloadmenu`

Ponownie wczytuje układy, [niestandardowe GUI](/custom-guis), [panoramy](/panoramas), [pokazy slajdów](/slideshows), ustawienia i pliki FancyMenu. Paczki zasobów nie są przeładowywane.

**Wartość:** brak

> [!WARNING]
> Ponowne wczytywanie zajmuje chwilę. Używaj tej akcji na przycisku, nigdy w elemencie [Tykać](/elements#ticker) ani [nasłuchiwaczu](/listeners), który często się uruchamia.

### Uruchom harmonogram

**Identyfikator:** `start_scheduler`

Uruchamia [harmonogram](/schedulers).

**Wartość:** identyfikator harmonogramu

### Zatrzymaj harmonogram

**Identyfikator:** `stop_scheduler`

Zatrzymuje [harmonogram](/schedulers).

**Wartość:** identyfikator harmonogramu

### Skopiuj tekst do schowka

**Identyfikator:** `copytoclipboard`

Kopiuje tekst do schowka.

**Wartość:** tekst, na przykład `play.example.net`

### Wypisz w dzienniku gry

**Identyfikator:** `print_to_log`

Zapisuje wiersz w dzienniku gry. Przydatne do sprawdzania, co robi skrypt.

**Wartość:** tekst
