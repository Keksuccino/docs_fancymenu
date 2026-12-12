---
title: Textformatierung
description: >-
  So formatierst du Text mit Markdown, Minecraft-Formatierungscodes und
  Textkomponenten.
sourceBlobSha: 8503c1b1c5e6c16cd0f79430cedd830ec339dd24
---
# Textformatierung

FancyMenu bietet dir drei Möglichkeiten, Text zu formatieren:

- **Markdown** für [Text- und Tooltip-Elemente](/text-in-menus): Überschriften, Listen, Farben, Bilder, Tabellen und mehr.
- **Minecraft-Formatierungscodes** wie `&c` für schnelle Farbänderungen. Sie funktionieren in fast allen Textfeldern, auch in Markdown-Text.
- **Minecraft-Textkomponenten** für Beschriftungen von Buttons und Schiebereglern.

> [!TIP]
> Auf dieser Seite geht es darum, *wie du* formatierten Text schreibst. Wie du Text zu deinen Menüs hinzufügst, sein Aussehen änderst oder ihn scrollen lässt, erfährst du unter [Text in Menüs](/text-in-menus).

<img width="800" alt="Markdown in einem Textelement" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_showcase.png?raw=true">

# Markdown

Markdown formatiert Text mithilfe einiger Sonderzeichen. Zum Beispiel wird `**fett**` zu **fett** gedrucktem Text.

Markdown funktioniert in [Textelementen](/elements#text) und [Tooltip-Elementen](/elements#tooltip). Die Zeichen, die du schreibst, bestimmen, *was* etwas ist (eine Überschrift, eine Liste, ein Zitat). Das [Aussehen](/text-in-menus#looks-and-styles) des Elements bestimmt, wie es aussieht, zum Beispiel seine Farben und Größen.

## Schnellübersicht

| Deine Eingabe | Ergebnis |
|---|---|
| `**fett**` oder `__fett__` | Fetter Text |
| `*kursiv*` oder `_kursiv_` | Kursiver Text |
| `++unterstrichen++` | Unterstrichener Text |
| `~~durchgestrichen~~` | Durchgestrichener Text |
| `` `Code` `` | Inline-Code |
| `[Website öffnen](https://example.com)` | Ein anklickbarer Link |
| `%#ff5555%roter Text%#%` | Farbiger Text |
| `# Überschrift` | Eine Überschrift |
| `- Eintrag` | Eine Aufzählungsliste |
| `1. Eintrag` | Eine nummerierte Liste |
| `> Text` | Ein Zitat |
| `> [!TIP]` | Ein Hinweisfeld |
| `---` | Eine Trennlinie |

## Textstile

| Stil | Schreibweise |
|---|---|
| **Fett** | `**Text**` oder `__Text__` |
| **Kursiv** | `*Text*` oder `_Text_` |
| **Unterstrichen** | `++Text++` |
| **Durchgestrichen** | `~~Text~~` (ein einzelnes `~` auf beiden Seiten funktioniert ebenfalls) |

Stile lassen sich kombinieren, zum Beispiel mit `***fett und kursiv***`.

Einzelne Unterstriche innerhalb von Wörtern bleiben normale Unterstriche. `mein_cooles_layout` wird also nicht kursiv dargestellt. Namen wie `C++` bleiben ebenfalls unverändert.

> [!TIP]
> Markiere im Texteditor einen Textabschnitt und drücke `Ctrl + B`, `Ctrl + I` oder `Ctrl + U` (`Cmd` unter macOS), um ihn fett, kursiv oder unterstrichen zu formatieren. Weitere Informationen findest du unter [Formatierungs-Tastenkürzel](/text-in-menus#formatting-shortcuts).

## Textfarbe (HEX)

Setze `%<HEX-Farbe>%` vor den Text und `%#%` dahinter:

```
%#77fc03%Dieser Text ist grün!%#%
```

Die HEX-Farbe muss mit `#` beginnen. Du kannst auch Farbnamen verwenden:

```
%#red%Dieser Text ist rot!%#%
```

Unterstützte Namen: `black`, `silver`, `gray`, `grey`, `white`, `maroon`, `red`, `purple`, `fuchsia`, `magenta`, `green`, `lime`, `olive`, `yellow`, `navy`, `blue`, `teal`, `aqua`, `cyan` und `transparent`.

## Schriftarten

Um Text in einer anderen Schriftart anzuzeigen, setze `%!!<Schriftartenname>%` davor und `%!!%` dahinter. Die Schriftart kann aus Minecraft oder einem Ressourcenpaket stammen.

```
%!!uniform%Dieser Text verwendet die Schriftart „uniform“%!!%
```

## Textausrichtung

Text wird standardmäßig linksbündig ausgerichtet. Um Zeilen zu zentrieren oder rechtsbündig auszurichten, setze den Ausrichtungscode jeweils in eine eigene Zeile davor und dahinter:

- `^^^` zentriert die Zeilen.
- `|||` richtet sie rechtsbündig aus.

```
Diese Zeile ist linksbündig.

^^^
Diese Zeile ist zentriert.
Diese ebenfalls.
^^^

|||
Diese Zeile ist rechtsbündig.
|||
```

> [!TIP]
> Im Texteditor richten `Ctrl + L`, `Ctrl + E` und `Ctrl + R` (`Cmd` unter macOS) die ausgewählten Zeilen für dich linksbündig, zentriert oder rechtsbündig aus.

## Überschriften

Beginne eine Zeile mit `# ` (am größten), `## ` (groß) oder `### ` (klein):

```
# Willkommen!
## Neuigkeiten
### Kleine Überschrift
```

## Listen

<img width="460" alt="Markdown-Listen" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_lists.png?raw=true">

### Aufzählungslisten

Beginne eine Zeile mit `- `. Für jede Verschachtelungsebene fügst du zwei Leerzeichen davor ein:

```
- Erster Eintrag
- Zweiter Eintrag
  - Verschachtelter Eintrag
    - Noch eine Ebene tiefer
```

### Nummerierte Listen

Beginne eine Zeile mit einer Zahl und einem Punkt oder einer Klammer:

```
1. Menüleiste öffnen
2. Auf „Anpassung“ klicken
3) Das funktioniert ebenfalls
```

### Markierungen für Patchnotes

Zeilen können auch mit `+`, `-`, `~` oder `*` beginnen. Jede davon erhält eine eigene Markierung – ideal für Patchnotes und Änderungsprotokolle:

```
+ Neues Hauptmenü hinzugefügt
- Altes Logo entfernt
~ Buttonfarben geändert
* Absturz beim Start behoben
```

| Markierung | Bedeutung |
|---|---|
| `+` | Etwas wurde hinzugefügt |
| `-` | Etwas wurde entfernt |
| `~` | Etwas wurde geändert |
| `*` | Etwas, das besonders hervorgehoben werden sollte |

Ein `-`-Eintrag erhält die Markierung „entfernt“ nur dann, wenn die Liste auch einen `+`-Eintrag enthält. Andernfalls ist er ein normaler Aufzählungspunkt. Das kannst du unter **Markdown -> Listen -> Zusätzliche Markierungen (+ - ~ \*) -> Verwendete Markierung für -** ändern.

> [!NOTE]
> Bei neuen Text- und Tooltip-Elementen sind nummerierte Listen, Patchnote-Markierungen und [Hinweisfelder](#callouts) aktiviert. Bei Elementen aus älteren Layouts sind sie deaktiviert, damit sich der Text nicht plötzlich ändert. Aktiviere sie im Menü **Markdown** des Elements: **Listen -> Nummerierte Listen**, **Listen -> Zusätzliche Markierungen (+ - ~ \*)** und **Hinweisfelder**.

## Zitate

Beginne eine Zeile mit `> `, um ein Zitat zu erstellen. Das Zitat reicht bis zur nächsten Leerzeile:

```
> Das ist ein Zitat.
Und diese Zeile gehört ebenfalls dazu.

Diese Zeile ist wieder normaler Text.
```

Zeilen innerhalb eines Zitats können ebenfalls mit `>` beginnen. Eine Zeile, die nur aus `>` besteht, fügt dem Zitat eine Leerzeile hinzu:

```
> Erster Absatz des Zitats.
>
> Zweiter Absatz des Zitats.
```

## Hinweisfelder

Hinweisfelder sind farbige Kästen mit einem Symbol und einer Beschriftung – ideal für Tipps und Warnungen. Schreibe ein Zitat, dessen erste Zeile den Typ des Hinweisfelds angibt:

```
> [!WARNING]
> Vergiss nicht, dein Layout zu speichern!
```

<img width="640" alt="Markdown-Hinweisfelder" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_callouts.png?raw=true">

Es gibt fünf Typen: `[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]` und `[!CAUTION]`.

## Hyperlinks

Setze den Text in `[ ]` und dahinter den Link in `( )`:

```
[Unsere Website besuchen](https://example.com)
```

Links öffnen Websites (`https://` oder `http://`) und neue E-Mails (`mailto:`), ähnlich wie die Aktion [**URL im Browser öffnen**](/action-scripts#open-url-in-browser).

Links können runde Klammern enthalten, zum Beispiel `https://en.wikipedia.org/wiki/Minecraft_(video_game)`. Um eckige Klammern im Linktext anzuzeigen, setze ein `\` davor: `[Klicke \[hier\]](https://example.com)`.

## Klick- und Hover-Ereignisse

Text kann statt einer Website zu öffnen auch [Listener](/listeners) auslösen. Verwende den Präfix `click:` oder `hover:` mit einer ID deiner Wahl:

```
[anklickbarer Text](click:unique_text_click_event_id)
[Text mit Hover-Effekt](hover:unique_text_hover_event_id)
```

Reagiere darauf mit den Listenern [**Bei Klick auf Markdown-Text**](/listeners#on-markdown-text-clicked) und [**Bei Hover über Markdown-Text**](/listeners#on-markdown-text-hovered). Beide stellen dir die ID als `$$text_event_id` bereit.

## Bilder

Füge ein Bild in einer eigenen Zeile mit `![](` + Bildquelle + `)` ein:

```
![](https://example.com/image.png)
```

Als Quelle kann eine Web-URL, eine lokale Datei wie `/config/fancymenu/assets/image.png` oder ein Bild aus einem Ressourcenpaket dienen. Alle Quelltypen findest du unter [Ressourcen](/resources).

Der Text zwischen den eckigen Klammern wird zur Bildunterschrift:

```
![Mein cooler Screenshot](/config/fancymenu/assets/screenshot.png)
```

Bildunterschriften werden unter dem Bild angezeigt, wenn die Option **Markdown -> Bilder -> Bildunterschrift** des Elements aktiviert ist.

Um ein Bild anklickbar zu machen, umschließe es mit einem Link:

```
[![](https://example.com/image.png)](https://example.com)
```

## Tabellen

Trenne Zellen mit `|`. Die erste Zeile ist die Kopfzeile. In der zweiten Zeile muss für jede Spalte `---` stehen:

```
| Gegenstand | Preis |
|:---|---:|
| Diamantschwert | 10 |
| Goldener Apfel | 5 |
```

Doppelpunkte in der zweiten Zeile richten die Spalte aus: `:---` links, `:---:` zentriert und `---:` rechts. Um ein `|` innerhalb einer Zelle anzuzeigen, schreibe `\|`.

<img width="640" alt="Markdown-Tabelle und Code" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/markdown_table_code.png?raw=true">

## Trennlinien

Eine Zeile, die nur aus `---` besteht, zeichnet eine Trennlinie über den Text.

## Code

Code zeigt Text unverändert und ohne Formatierung an.

- **Inline-Code:** Umschließe einen Teil einer Zeile mit `` ` ``, zum Beispiel `` `/spawn` ``.
- **Codeblöcke:** Setze vor und hinter die Zeilen eine Zeile mit `` ``` ``. Zeilen in Codeblöcken werden nicht umgebrochen.

````
```
/give @p minecraft:diamond 64
```
````

Du kannst hinter das erste `` ``` `` einen Sprachnamen schreiben, zum Beispiel `` ```json ``. FancyMenu akzeptiert ihn, aber er ändert nicht das Aussehen des Codes.

[Platzhalter](/placeholders) werden auch innerhalb von Code ersetzt.

## Klartext

Klartext zeigt Formatierungszeichen unverändert an, jedoch ohne die Darstellung von Code. Umschließe einen Teil einer Zeile mit `;;`:

```
Hier werden ;;**Sternchen**;; statt fett gedrucktem Text angezeigt.
```

Für ganze Zeilen setzt du jeweils `;;;` in eine eigene Zeile davor und dahinter:

```
;;;
**Nicht fett**, _nicht kursiv_.
;;;
```

## Zeichen maskieren

Um ein Formatierungszeichen als normalen Text anzuzeigen, setze ein `\` davor. Zum Beispiel zeigt `\*nicht kursiv\*` den Text `*nicht kursiv*` an.

Das funktioniert für `\` `` ` `` `*` `_` `{` `}` `[` `]` `(` `)` `#` `+` `-` `.` `!` `|` `>` `~` und `^`.

# Minecraft-Textformatierung

Minecraft-Formatierungscodes funktionieren in den meisten Textfeldern von FancyMenu. Verwende `&` statt Minecrafts `§`. Zum Beispiel zeigt `&cWarnung` roten Text an und `&l` macht Text fett. `&r` setzt die Formatierung zurück.

Alle Codes findest du im [Minecraft-Wiki](https://minecraft.wiki/w/Formatting_codes).

Formatierungscodes funktionieren auch in Markdown-Text, außer in Code und Klartext. Für Stile wie Fett- und Kursivschrift ist Markdown meist leichter lesbar, für schnelle Farbänderungen sind Codes jedoch praktisch.

# Minecraft-Textkomponenten (Raw Component System)

Minecraft-Textkomponenten sind formatierter Text im JSON-Format. Sie eignen sich für **einzeiligen** Text wie **Button- und Schiebereglerbeschriftungen**, jedoch nicht für Textelemente.

Um eine Textkomponente zu verwenden, gib als Beschriftung ausschließlich die Komponente ein:

```
{"text":"Button-Beschriftung","font":"uniform"}
```

Damit wird `Button-Beschriftung` in der Schriftart `uniform` angezeigt. Im Wert von `text` kannst du [Platzhalter](/placeholders) verwenden.

Weitere Informationen findest du im Minecraft-Wiki zu [Textkomponenten](https://minecraft.wiki/w/Raw_JSON_text_format) und [Schriftarten](https://minecraft.wiki/w/Resource_pack#Fonts).
