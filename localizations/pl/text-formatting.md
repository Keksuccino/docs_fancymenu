---
title: Formatowanie tekstu
description: >-
  Jak formatować tekst za pomocą Markdown, kodów formatowania Minecrafta i
  komponentów tekstowych.
sourceBlobSha: 8503c1b1c5e6c16cd0f79430cedd830ec339dd24
---
# Formatowanie tekstu

FancyMenu oferuje trzy sposoby formatowania tekstu:

- **Markdown** w elementach [Tekst i Etykieta](/text-in-menus): nagłówki, listy, kolory, obrazy, tabele i nie tylko.
- **Kody formatowania Minecrafta**, takie jak `&c`, do szybkiego nadawania kolorów. Działają w niemal każdym polu tekstowym, również w tekście Markdown.
- **Komponenty tekstowe Minecrafta** do etykiet przycisków i suwaków.

> [!TIP]
> Ta strona dotyczy tego, *jak zapisywać* sformatowany tekst. Aby dowiedzieć się, jak dodawać tekst do menu, zmieniać jego wygląd lub sprawić, by się przewijał, zobacz [Tekst w menu](/text-in-menus).

<img width="800" alt="Markdown w elemencie Tekst" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_showcase.png?raw=true">

# Markdown

Markdown formatuje tekst za pomocą kilku znaków specjalnych. Na przykład `**pogrubienie**` zmienia się w tekst **pogrubiony**.

Markdown działa w elementach [Tekst](/elements#text) i [Etykieta](/elements#tooltip). Wpisane znaki określają, *czym* jest dany fragment (nagłówkiem, listą, cytatem). [Wygląd](/text-in-menus#looks-and-styles) elementu określa natomiast, jak ten fragment się prezentuje, na przykład jego kolory i rozmiary.

## Szybki przegląd

| Wpisujesz | Otrzymujesz |
|---|---|
| `**pogrubienie**` lub `__pogrubienie__` | Tekst pogrubiony |
| `*kursywa*` lub `_kursywa_` | Tekst kursywą |
| `++podkreślenie++` | Tekst podkreślony |
| `~~przekreślenie~~` | Tekst przekreślony |
| `` `kod` `` | Kod w tekście |
| `[Otwórz stronę](https://example.com)` | Klikalny link |
| `%#ff5555%czerwony tekst%#%` | Kolorowy tekst |
| `# Nagłówek` | Nagłówek |
| `- Element` | Lista punktowana |
| `1. Element` | Lista numerowana |
| `> Tekst` | Cytat |
| `> [!TIP]` | Pole z wyróżnioną informacją |
| `---` | Linia oddzielająca |

## Style tekstu

| Styl | Zapis |
|---|---|
| **Pogrubienie** | `**tekst**` lub `__tekst__` |
| **Kursywa** | `*tekst*` lub `_tekst_` |
| **Podkreślenie** | `++tekst++` |
| **Przekreślenie** | `~~tekst~~` (pojedyncze `~` po obu stronach również działa) |

Style można łączyć, na przykład `***pogrubienie i kursywa***`.

Pojedyncze podkreślenia wewnątrz wyrazów pozostają zwykłymi podkreśleniami, więc `moj_fajny_uklad` nie zmieni się w kursywę. Nazwy takie jak `C++` również pozostaną bez zmian.

> [!TIP]
> W edytorze tekstu zaznacz fragment i naciśnij `Ctrl + B`, `Ctrl + I` lub `Ctrl + U` (`Cmd` w systemie macOS), aby zastosować pogrubienie, kursywę lub podkreślenie. Zobacz [Skróty formatowania](/text-in-menus#formatting-shortcuts).

## Kolor tekstu (HEX)

Wstaw `%<kolor HEX>%` przed tekstem, a `%#%` za nim:

```
%#77fc03%Ten tekst jest zielony!%#%
```

Kolor HEX musi zaczynać się od `#`. Możesz też użyć nazw kolorów:

```
%#red%Ten tekst jest czerwony!%#%
```

Obsługiwane nazwy: `black`, `silver`, `gray`, `grey`, `white`, `maroon`, `red`, `purple`, `fuchsia`, `magenta`, `green`, `lime`, `olive`, `yellow`, `navy`, `blue`, `teal`, `aqua`, `cyan` i `transparent`.

## Czcionki

Aby wyświetlić tekst inną czcionką, wstaw `%!!<nazwa czcionki>%` przed nim, a `%!!%` za nim. Czcionka może pochodzić z Minecrafta lub paczki zasobów.

```
%!!uniform%Ten tekst używa czcionki uniform%!!%
```

## Wyrównanie tekstu

Domyślnie tekst jest wyrównany do lewej. Aby wyśrodkować wiersze lub wyrównać je do prawej, wstaw kod wyrównania w osobnym wierszu przed nimi i po nich:

- `^^^` wyśrodkowuje wiersze.
- `|||` wyrównuje je do prawej.

```
Ten wiersz jest wyrównany do lewej.

^^^
Ten wiersz jest wyśrodkowany.
Ten również.
^^^

|||
Ten wiersz jest wyrównany do prawej.
|||
```

> [!TIP]
> W edytorze tekstu skróty `Ctrl + L`, `Ctrl + E` i `Ctrl + R` (`Cmd` w systemie macOS) wyrównują zaznaczone wiersze odpowiednio do lewej, do środka lub do prawej.

## Nagłówki

Rozpocznij wiersz od `# ` (największy), `## ` (duży) lub `### ` (mały):

```
# Witaj!
## Aktualności
### Mały nagłówek
```

## Listy

<img width="460" alt="Listy Markdown" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_lists.png?raw=true">

### Listy punktowane

Rozpocznij wiersz od `- `. Każdy poziom zagnieżdżenia dodawaj, wstawiając przed nim dwie spacje:

```
- Pierwszy element
- Drugi element
  - Zagnieżdżony element
    - Jeszcze głębiej
```

### Listy numerowane

Rozpocznij wiersz od liczby i kropki lub nawiasu:

```
1. Otwórz pasek menu
2. Kliknij Dostosowywanie
3) Ten zapis też działa
```

### Oznaczenia informacji o aktualizacji

Wiersze mogą też zaczynać się od `+`, `-`, `~` lub `*`. Każdy z tych znaków ma własne oznaczenie, co sprawdza się doskonale w informacjach o aktualizacjach i dziennikach zmian:

```
+ Dodano nowe menu główne
- Usunięto stare logo
~ Zmieniono kolory przycisków
* Naprawiono awarię przy uruchamianiu
```

| Oznaczenie | Znaczenie |
|---|---|
| `+` | Coś dodano |
| `-` | Coś usunięto |
| `~` | Coś zmieniono |
| `*` | Coś wartego wyróżnienia |

Element `-` otrzymuje oznaczenie „usunięto” tylko wtedy, gdy na tej samej liście znajduje się też element `+`. W przeciwnym razie jest to zwykły element listy punktowanej. Możesz to zmienić w **Markdown -> Lists -> Extra Markers (+ - ~ \*) -> - Marker Used**.

> [!NOTE]
> W nowych elementach Tekst i Etykieta listy numerowane, oznaczenia informacji o aktualizacji i [wyróżnione pola](#callouts) są włączone. W elementach ze starszych układów są wyłączone, aby ich tekst nie zmienił się niespodziewanie. Możesz je włączyć w menu elementu **Markdown**: **Lists -> Numbered Lists**, **Lists -> Extra Markers (+ - ~ \*)** oraz **Callouts**.

## Cytaty

Rozpocznij wiersz od `> `, aby utworzyć cytat. Cytat trwa do następnego pustego wiersza:

```
> To jest cytat.
Ten wiersz również należy do cytatu.

Ten wiersz to znowu zwykły tekst.
```

Wiersze w cytacie również mogą zaczynać się od `>`, a wiersz zawierający wyłącznie `>` dodaje do cytatu pusty wiersz:

```
> Pierwszy akapit cytatu.
>
> Drugi akapit cytatu.
```

## Wyróżnione pola

Wyróżnione pola to kolorowe ramki z ikoną i etykietą, które świetnie nadają się do prezentowania wskazówek i ostrzeżeń. Zapisz cytat, którego pierwszy wiersz określa typ pola:

```
> [!WARNING]
> Nie zapomnij zapisać układu!
```

<img width="640" alt="Wyróżnione pola Markdown" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_callouts.png?raw=true">

Dostępnych jest pięć typów: `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` i `[!CAUTION]`.

## Hiperłącza

Umieść tekst w nawiasach `[ ]`, a za nim wstaw link w nawiasach `( )`:

```
[Odwiedź naszą stronę](https://example.com)
```

Linki otwierają strony internetowe (`https://` lub `http://`) i tworzą nowe wiadomości e-mail (`mailto:`), podobnie jak akcja [**Open URL in Browser**](/action-scripts#open-url-in-browser).

Linki mogą zawierać nawiasy okrągłe, na przykład `https://en.wikipedia.org/wiki/Minecraft_(video_game)`. Aby wyświetlić nawiasy kwadratowe w tekście linku, wstaw przed nimi `\`: `[Kliknij \[tutaj\]](https://example.com)`.

## Zdarzenia kliknięcia i najechania kursorem

Tekst może też wywoływać [nasłuchiwacze](/listeners), zamiast otwierać stronę internetową. Użyj przedrostka `click:` lub `hover:` oraz wybranego identyfikatora:

```
[tekst, który można kliknąć](click:unique_text_click_event_id)
[tekst, na który można najechać kursorem](hover:unique_text_hover_event_id)
```

Reaguj na te zdarzenia za pomocą nasłuchiwaczy [**On Markdown Text Clicked**](/listeners#on-markdown-text-clicked) i [**On Markdown Text Hovered**](/listeners#on-markdown-text-hovered). Oba przekazują identyfikator jako `$$text_event_id`.

## Obrazy

Umieść obraz w osobnym wierszu, zapisując `![](` + źródło obrazu + `)`:

```
![](https://example.com/image.png)
```

Źródłem może być adres internetowy, plik lokalny, taki jak `/config/fancymenu/assets/image.png`, lub obraz z paczki zasobów. Wszystkie obsługiwane typy źródeł opisano w sekcji [Zasoby](/resources).

Tekst między nawiasami kwadratowymi staje się podpisem obrazu:

```
![Mój zrzut ekranu](/config/fancymenu/assets/screenshot.png)
```

Podpisy są wyświetlane pod obrazem, jeśli włączono opcję **Markdown -> Images -> Caption**.

Aby obraz można było kliknąć, umieść go w linku:

```
[![](https://example.com/image.png)](https://example.com)
```

## Tabele

Oddziel komórki znakiem `|`. Pierwszy wiersz to nagłówek, a w drugim wierszu umieść `---` dla każdej kolumny:

```
| Element | Cena |
|:---|---:|
| Diamentowy miecz | 10 |
| Złote jabłko | 5 |
```

Dwukropki w drugim wierszu określają wyrównanie kolumny: `:---` do lewej, `:---:` do środka, a `---:` do prawej. Aby wyświetlić znak `|` w komórce, wpisz `\|`.

<img width="640" alt="Tabela i kod Markdown" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_table_code.png?raw=true">

## Linie oddzielające

Wiersz zawierający wyłącznie `---` rysuje linię oddzielającą w tekście.

## Kod

Kod wyświetla tekst bez zmian, nie stosując formatowania.

- **Kod w tekście:** umieść fragment wiersza między znakami `` ` ``, na przykład `` `/spawn` ``.
- **Bloki kodu:** przed wierszami i po nich umieść wiersz zawierający `` ``` ``. Wiersze w blokach kodu nie są zawijane.

````
```
/give @p minecraft:diamond 64
```
````

Po pierwszych `` ``` `` możesz podać nazwę języka, na przykład `` ```json ``. FancyMenu ją akceptuje, ale nie zmienia ona wyglądu kodu.

[Symbole zastępcze](/placeholders) nadal są zastępowane w kodzie.

## Zwykły tekst

Zwykły tekst wyświetla znaki formatowania w niezmienionej postaci, ale nie stosuje wyglądu kodu. Umieść fragment wiersza między znakami `;;`:

```
Ten zapis wyświetla ;;**gwiazdki**;; zamiast pogrubionego tekstu.
```

Aby zastosować to do całych wierszy, umieść `;;;` w osobnym wierszu przed nimi i po nich:

```
;;;
**Bez pogrubienia**, _bez kursywy_.
;;;
```

## Znakowanie znaków specjalnych

Aby wyświetlić znak formatowania jako zwykły tekst, wstaw przed nim `\`. Na przykład `\*bez kursywy\*` wyświetla `*bez kursywy*`.

Działa to dla znaków `\` `` ` `` `*` `_` `{` `}` `[` `]` `(` `)` `#` `+` `-` `.` `!` `|` `>` `~` i `^`.

# Formatowanie tekstu w Minecraft

Kody formatowania Minecrafta działają w większości pól tekstowych FancyMenu. Zamiast znaku `§` użyj `&`. Na przykład `&cOstrzeżenie` wyświetla czerwony tekst, a `&l` pogrubia tekst. `&r` resetuje formatowanie.

Wszystkie kody znajdziesz na [Minecraft Wiki](https://minecraft.wiki/w/Formatting_codes).

Kody formatowania działają również w tekście Markdown, z wyjątkiem kodu i zwykłego tekstu. W przypadku stylów takich jak pogrubienie i kursywa Markdown jest zazwyczaj czytelniejszy, ale kody przydają się do szybkiego nadawania kolorów.

# Komponenty tekstowe Minecrafta (system surowych komponentów)

Komponenty tekstowe Minecrafta to sformatowany tekst zapisany w formacie JSON. Działają w przypadku tekstu **jednowierszowego**, na przykład **etykiet przycisków i suwaków**, ale nie w elementach Tekst.

Aby użyć komponentu, ustaw go jako jedyną zawartość etykiety:

```
{"text":"Tekst etykiety przycisku","font":"uniform"}
```

Spowoduje to wyświetlenie tekstu `Tekst etykiety przycisku` czcionką `uniform`. Wartość `text` może zawierać [symbole zastępcze](/placeholders).

Więcej informacji znajdziesz na stronach Minecraft Wiki poświęconych [formatowi komponentów tekstowych](https://minecraft.wiki/w/Raw_JSON_text_format) i [czcionkom](https://minecraft.wiki/w/Resource_pack#Fonts).
