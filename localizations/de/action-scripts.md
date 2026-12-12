---
title: Aktionsskripte
description: >-
  Mit Aktionsskripten kannst du Buttons und Menüs Aktionen ausführen lassen und
  alle Aktionen von FancyMenu nutzen.
sourceBlobSha: 24255726eadbcdd8e9426c58a78c97a6f94626ce
---

# Aktionsskripte

Ein Aktionsskript ist eine Liste von Dingen, die FancyMenu ausführt, wenn etwas passiert – zum Beispiel, wenn ein Button angeklickt oder ein Menü geöffnet wird. Jedes Element ist eine Aktion: ein Menü öffnen, einem Server beitreten, eine Nachricht anzeigen, einen Sound abspielen und vieles mehr. Anweisungen wie IF und WHILE legen fest, welche Aktionen ausgeführt werden und wie oft.

> [!CAUTION]
> Aktionsskripte können Dateien ändern, Server kontaktieren, Links öffnen und Befehle ausführen. Verwende nur Skripte aus Layouts, denen du vertraust.

<img width="800" alt="Das Aktionsskript eines Buttons wird im Layout-Editor erstellt: Aktionsskript bearbeiten, die Aktionsauswahl mit Toast anzeigen sowie Titel und Nachricht des Toasts" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_make.gif?raw=true">

# Ein Aktionsskript erstellen

1. Klicke im Layout-Editor mit der rechten Maustaste auf einen Button und wähle **Aktionsskript bearbeiten**.
2. Drücke `A`, um die Aktionsauswahl zu öffnen.
3. Suche nach der Aktion, klicke sie an und wähle **Nächster Schritt**.
4. Richte die Aktion in ihrem Fenster ein und klicke auf **Fertig**. Bei Aktionen ohne Einstellungen genügt **Fertig** in der Aktionsauswahl.
5. Klicke im Skripteditor auf **Fertig** und speichere anschließend das Layout.

Außerhalb des Editors wird das Skript des Buttons ausgeführt, wenn du ihn anklickst:

<img width="800" alt="Ein Klick auf den Button Was gibt's Neues? im Titelbildschirm zeigt einen Toast mit dem Titel und der Nachricht zum Update" src="https://raw.githubusercontent.com/Keksuccino/docs_fancymenu/refs/heads/wiki-2026/assets/action_script_use.gif?raw=true">

> [!TIP]
> Klicke mit der rechten Maustaste auf den Skriptbereich und öffne **Aktion hinzufügen**, um eine Liste aller Aktionen anzuzeigen. Klicke in der Liste mit der rechten Maustaste auf eine Aktion, um sie zu favorisieren. Sie erscheint dann ganz oben.

# Wo du Aktionsskripte verwenden kannst

| Wo | Wird ausgeführt, wenn | Hier kannst du es bearbeiten |
|---|---|---|
| [Button](/elements#button) | Der Button angeklickt wird. | Klicke mit der rechten Maustaste auf den Button -> **Aktionsskript bearbeiten** |
| [Schieberegler](/elements#slider) | Sich der Wert des Schiebereglers ändert. `$$value` ist der neue Wert. | Klicke mit der rechten Maustaste auf den Schieberegler -> **Aktionsskript bearbeiten** |
| [Kontrollkästchen](/elements#checkbox) | Das Kästchen aktiviert oder deaktiviert wird. `$$value` ist der neue Zustand: `true` oder `false`. | Klicke mit der rechten Maustaste auf das Kontrollkästchen -> **Aktionsskript bearbeiten** |
| [Ticker](/elements#ticker) | Wie im **Tick-Modus** festgelegt: wiederholt, einmal pro Spielsitzung oder einmal beim Laden des Menüs. | Klicke mit der rechten Maustaste auf den Ticker -> **Aktionsskript bearbeiten** |
| Menü öffnen | Das Menü des Layouts geöffnet wird. | Klicke im Editor mit der rechten Maustaste auf den Hintergrund -> **Aktionsskript „Bildschirm öffnen“ bearbeiten** |
| Menü schließen | Das Menü des Layouts geschlossen wird. | Klicke im Editor mit der rechten Maustaste auf den Hintergrund -> **Aktionsskript „Bildschirm schließen“ bearbeiten** |
| [Listener](/listeners) | Das zugehörige Ereignis eintritt, zum Beispiel ein Tastendruck oder eine Chatnachricht. | **Menüleiste -> Anpassung -> Listener verwalten** |
| [Zeitplaner](/schedulers) | Der Zeitplan abläuft, auch wenn kein Menü geöffnet ist. | **Menüleiste -> Anpassung -> Zeitplaner verwalten** |

Die Skripte zum Öffnen und Schließen findest du außerdem im Menü **Layout -> Layouteigenschaften** des Editors.

# Der Skripteditor

- Aktionen werden von oben nach unten ausgeführt. Einträge innerhalb einer Anweisung oder eines Ordners sind darunter eingerückt.
- Neue Einträge werden unter dem ausgewählten Eintrag eingefügt. Ist eine Anweisung oder ein Ordner ausgewählt, werden sie am Anfang eingefügt.
- Doppelklicke auf einen Wert, um ihn direkt in der Liste zu bearbeiten. Bei Werten mit einer kurzen Zusammenfassung öffnet sich stattdessen das zugehörige Fenster.
- Ziehe Einträge, um sie zu verschieben. IF-Ketten, Schleifen und Ordner lassen sich über den kleinen Schalter davor einklappen. Das ändert nur die Ansicht.
- Der Balken rechts zeigt eine Übersicht des gesamten Skripts. Klicke darauf, um zu einem Abschnitt zu springen.
- Klicke mit der rechten Maustaste auf den Skriptbereich, um weitere Optionen zu öffnen, etwa zum Hinzufügen von Anweisungen und **Aktionsskript für KI exportieren** (siehe [Für KI exportieren](/export-for-ai)).
- Mit **Abbrechen** oder durch Schließen des Fensters werden deine Änderungen verworfen. Falls Änderungen vorliegen, fragt der Editor vorher nach.

## Tastenkürzel

Unter macOS entspricht `Ctrl` der Taste `Cmd`.

| Tastenkürzel | Funktion |
|---|---|
| `A` | Öffnet die Aktionsauswahl. |
| `Enter` | Bearbeitet den ausgewählten Eintrag. |
| `Delete` | Löscht den ausgewählten Eintrag. |
| `Up` / `Down` | Wählt den Eintrag darüber oder darunter aus. |
| `Shift + Up` / `Shift + Down` | Verschiebt den ausgewählten Eintrag nach oben oder unten. |
| `Ctrl + C` / `Ctrl + V` | Kopiert und fügt eine Aktion ein. Anweisungen und Blöcke können nicht kopiert werden. |
| `Ctrl + Z` | Macht die letzte Aktion rückgängig. |
| `Ctrl + Y` oder `Ctrl + Shift + Z` | Stellt die letzte rückgängig gemachte Aktion wieder her. |
| `Ctrl + S` | Speichert das Skript und schließt den Editor, wie **Fertig**. |

# Anweisungen

Anweisungen legen fest, welche Aktionen ausgeführt werden und wie oft. Füge sie hinzu, indem du mit der rechten Maustaste auf den Skriptbereich klickst.

## If, Else-If und Else

Bei **IF-Anweisung hinzufügen** legst du [Bedingungen](/conditions) fest. Die darin enthaltenen Aktionen werden nur ausgeführt, wenn diese Bedingungen erfüllt sind.

Klicke mit der rechten Maustaste auf eine IF-Anweisung, um die Kette zu erweitern:

- **ELSE-IF-Anweisung anhängen**: Prüft die eigenen Bedingungen, wenn die darüberliegende IF-Anweisung nicht ausgeführt wurde.
- **ELSE-Anweisung anhängen**: Wird ausgeführt, wenn keine der vorherigen Anweisungen in der Kette ausgeführt wurde.

Eine IF-Anweisung mit **Layout ist aktiviert** kann beispielsweise nur dann einen Toast anzeigen, wenn das Winterlayout aktiviert ist. Eine ELSE-Anweisung kann andernfalls einen Sound abspielen.

## While-Schleife

**WHILE-Schleife hinzufügen** wiederholt ihre Aktionen, solange ihre [Bedingungen](/conditions) erfüllt sind.

Jede Ausführung wird nach 3 Sekunden beendet, damit eine Endlosschleife das Spiel nicht einfrieren kann. Die Schleife ist kein Timer. Für Aktionen, die später oder wiederholt ausgeführt werden sollen, verwende [Später ausführen](#execute-later), einen [Ticker](/elements#ticker) oder einen [Zeitplaner](/schedulers).

## For-Each-Schleife

**FOR-EACH-Schleife hinzufügen** führt ihre Aktionen für jeden Eintrag einer [Listenvariable](/variables#text-and-list-variables) einmal aus – vom ersten bis zum letzten Eintrag.

- `$$list_entry` ist der aktuelle Eintrag und `$$list_index` sein Index. Der erste Eintrag hat den Index 0.
- Beide Variablen können in Aktionswerten und Bedingungen innerhalb der Schleife verwendet werden.
- Gib den Namen der Liste ohne `$$` ein, zum Beispiel `quest_log`. Platzhalter im Namen funktionieren ebenfalls.
- Die Liste wird beim Start der Schleife einmal eingelesen. Aktionen innerhalb der Schleife können sie daher gefahrlos ändern.
- Wie WHILE-Schleifen wird jede Ausführung nach 3 Sekunden beendet.

Beispiele findest du unter [Eine Liste durchgehen](/variables#going-through-a-list).

# Blöcke

Blöcke ändern, wann Aktionen ausgeführt werden, oder sorgen für mehr Übersicht im Skript. Füge sie hinzu, indem du mit der rechten Maustaste auf den Skriptbereich klickst.

## Verzögerungsblock

**DELAY-GATE-Block hinzufügen** verzögert die darin enthaltenen Aktionen um eine Zeitspanne in Millisekunden (`1000` entspricht einer Sekunde).

- Wenn das Skript den Block zum ersten Mal erreicht, startet der Timer und die Aktionen werden übersprungen. Der Rest des Skripts läuft sofort weiter.
- Erreicht das Skript den Block erneut, bevor die Zeit abgelaufen ist, werden die Aktionen wieder übersprungen.
- Danach werden die Aktionen jedes Mal ausgeführt, wenn das Skript den Block erreicht.
- Bei Skripten von Elementen startet der Timer erneut, wenn das Menü wieder geöffnet oder in der Größe verändert wird.

Der Block eignet sich gut für [Ticker](/elements#ticker), etwa um etwas erst anzuzeigen, wenn ein Menü schon einige Sekunden geöffnet ist. Er führt selbst nichts aus. Verwende dafür „Später ausführen“.

## Später ausführen

**EXECUTE-LATER-Block hinzufügen** führt seine Aktionen nach einer Zeitspanne in Millisekunden einmal aus. Der Rest des Skripts läuft sofort weiter.

Jedes Mal, wenn das Skript den Block erreicht, startet ein neuer Countdown. Das eignet sich gut für Skripte, die nur einmal ausgeführt werden, etwa beim Anklicken eines Buttons oder beim Öffnen eines Menüs.

## Ordner

**Ordner hinzufügen** gruppiert Aktionen unter einem Namen. Alle darin enthaltenen Aktionen werden ausgeführt; der Ordner dient nur dazu, lange Skripte übersichtlicher zu gestalten. Doppelklicke auf den Namen, um ihn umzubenennen.

## Kommentar

**Kommentar hinzufügen** fügt eine Notiz für dich selbst hinzu. Sie bewirkt nichts. Doppelklicke darauf, um sie zu bearbeiten.

# So werden Skripte ausgeführt

- Aktionen werden von oben nach unten ausgeführt. Wenn eine Aktion fehlschlägt, wird ein Fehler im Spiellog protokolliert. Der Rest des Skripts wird trotzdem ausgeführt.
- Platzhalter in Werten werden direkt beim Ausführen der Aktion durch ihren aktuellen Wert ersetzt. Eine Aktion sieht daher, was vorherige Aktionen geändert haben.
- Downloads, das Entpacken von ZIP-Dateien und Webanfragen werden im Hintergrund abgeschlossen. Die nächste Aktion wartet nicht darauf. Um Aktionen nach ihrem Abschluss auszuführen, verwende die Listener [**Bei Datei-Download über Aktion**](/listeners#on-file-downloaded-via-action) und [**Bei ZIP-Entpacken über Aktion**](/listeners#on-zip-extracted-via-action) oder eine Antwortvariable von [**HTTP-Anfrage senden**](#send-http-request).

# Aktionswerte

Für die meisten Aktionen ist ein Wert erforderlich, zum Beispiel die Adresse eines Servers. Einfache Werte sind Text, den du eingibst. Aktionen mit weiteren Einstellungen haben ein eigenes Fenster.

## Platzhalter

Werte können [Platzhalter](/placeholders) enthalten, etwa den Namen des Spielers. Sie werden beim Ausführen der Aktion ersetzt:

```
/say Willkommen zurück, {"placeholder":"playername"}!
```

## $$-Variablen

Gib `$$` gefolgt vom Namen einer Variable ein, um ihren Wert in einer Aktion oder Bedingung zu verwenden. Bei Namen wird zwischen Groß- und Kleinschreibung unterschieden. Das funktioniert mit zwei Arten von Variablen:

### Eigene Variablen

Jede Variable, die du unter **Menüleiste -> Anpassung -> Variablen verwalten** erstellst, lässt sich mit `$$` und ihrem Namen verwenden. Eine Variable namens `coins` heißt in jedem Skript `$$coins`. Mit diesem Wert zeigt **Im Chat anzeigen [clientseitig]** zum Beispiel an, wie viele Münzen der Spieler hat:

```
&6Du hast $$coins Münzen!
```

Unter [Variablen](/variables) erfährst du, wie du sie erstellst und änderst.

### Skriptvariablen

Einige Funktionen stellen ihrem Skript eigene Variablen zur Verfügung:

- Ein [Schieberegler](/elements#slider) stellt `$$value` bereit, den neuen Wert.
- Ein [Kontrollkästchen](/elements#checkbox) stellt `$$value` bereit, den neuen Zustand: `true` oder `false`.
- Eine [For-Each-Schleife](#for-each-loop) stellt `$$list_entry` und `$$list_index` bereit.
- Bei jedem [Listener](/listeners#listener-variables) sind die bereitgestellten Variablen aufgeführt, etwa die gedrückte Taste.

Diese Variablen existieren nur während der Ausführung des Skripts. Hat eine davon denselben Namen wie eine deiner Variablen, steht `$$name` für die Skriptvariable.

# Alle Aktionen

Alle Aktionen von FancyMenu, sortiert nach ihrer Funktion.

## Bildschirme und Menüs

### Bildschirm oder benutzerdefinierte GUI öffnen

**Kennung:** `opengui`

Öffnet ein Menü des Spiels, eines Mods oder eine [benutzerdefinierte GUI](/custom-guis).

**Wert:** die [Bildschirmkennung](/screen-identifiers), zum Beispiel `options_screen`

Bei Kennungen wird zwischen Groß- und Kleinschreibung unterschieden. Einige Mod-Menüs lassen sich auf diese Weise nicht öffnen. Verwende dann [**Vanilla-/Mod-Button nachahmen**](#mimic-vanillamod-button) für einen Button, der das Menü öffnet.

### Bildschirm schließen

**Kennung:** `closegui`

Schließt das geöffnete Menü. Außerhalb von Welten wird der Titelbildschirm geöffnet.

**Wert:** keiner

### Bildschirm aktualisieren

**Kennung:** `update_screen`

Baut das geöffnete Menü neu auf, wie es auch beim Ändern der Fenstergröße geschieht. Nützlich nach einer Änderung der GUI-Skalierung oder anderer Optionen.

**Wert:** keiner

### Zum vorherigen Bildschirm zurückkehren

**Kennung:** `back_to_last_screen`

Kehrt zum zuvor geöffneten Menü zurück. Bei einer [benutzerdefinierten GUI](/custom-guis) ist das das Menü, von dem aus sie geöffnet wurde.

**Wert:** keiner

### Toast anzeigen

**Kennung:** `show_toast`

Zeigt oben rechts eine Toast-Benachrichtigung an. Richte sie im zugehörigen Fenster ein:

- **Toast-Breite**: zwischen 120 und 320 Pixeln.
- **Anzeigedauer (ms)**: wie lange sie angezeigt wird, von 1 Sekunde (`1000`) bis 10 Minuten.
- **Titel** und **Nachricht**: Text mit [Formatierungscodes](/text-formatting#minecraft-text-formatting) oder Minecraft-Textkomponenten im JSON-Format.
- **Quelle der Symboltextur** und **Quelle der Hintergrundtextur**: optionale [Bilder](/resources). Symbole sehen mit 20 × 20 Pixeln am besten aus. Hintergründe sollten 32 Pixel hoch und so breit wie der Toast sein.

### Vanilla-/Mod-Button nachahmen

**Kennung:** `mimicbutton`

Klickt auf einen Button des Spiels oder eines Mods, als hätte der Spieler ihn angeklickt.

**Wert:** der [Widget-Locator](/widget-locators) des Buttons, zum Beispiel `title_screen:mc_titlescreen_options_button`

Um ihn zu erhalten, klicke im Editor mit der rechten Maustaste auf den Button und wähle **Widget-Locator kopieren**.

## Layouts und Elemente

### Layout umschalten

**Kennung:** `toggle_layout`

Schaltet ein Layout aus, wenn es aktiviert ist, und ein, wenn es deaktiviert ist.

**Wert:** der Name des Layouts ohne `.txt`, zum Beispiel `winter_title_screen`

### Layout aktivieren

**Kennung:** `enable_layout`

Aktiviert ein Layout.

**Wert:** der Name des Layouts ohne `.txt`

### Layout deaktivieren

**Kennung:** `disable_layout`

Deaktiviert ein Layout.

**Wert:** der Name des Layouts ohne `.txt`

Alle drei Layoutaktionen speichern die Änderung und aktualisieren das geöffnete Menü sofort. Bei Namen wird zwischen Groß- und Kleinschreibung unterschieden.

### Element-Animator umschalten

**Kennung:** `toggle_element_animator`

Aktiviert einen [Element-Animator](/element-animator), wenn er deaktiviert ist, und deaktiviert ihn, wenn er aktiviert ist. Die Animation beginnt von vorn. Der Zustand bleibt gespeichert.

**Wert:** die Kennung des Element-Animators

### Element-Animator aktivieren

**Kennung:** `enable_element_animator`

Aktiviert einen [Element-Animator](/element-animator). War er deaktiviert, beginnt seine Animation von vorn.

**Wert:** die Kennung des Element-Animators

### Element-Animator deaktivieren

**Kennung:** `disable_element_animator`

Deaktiviert einen [Element-Animator](/element-animator) und setzt seine Animation zurück.

**Wert:** die Kennung des Element-Animators

### Element-Animator zurücksetzen

**Kennung:** `reset_element_animator`

Startet die Animation eines [Element-Animators](/element-animator) von vorn, ohne ihn zu aktivieren oder zu deaktivieren.

**Wert:** die Kennung des Element-Animators

### Wert eines Texteingabefelds festlegen

**Kennung:** `set_text_input_field_value`

Legt den Text eines [Texteingabefelds](/elements#text-input-field) fest – egal, ob es von FancyMenu oder vom Spiel stammt.

**Wert:** `element_identifier|||text|||force`

Ist `force` auf `true` gesetzt, ändert sich der Text auch dann, wenn das Feld deaktiviert (inaktiv) ist.

### Element scrollen

**Kennung:** `scroll_scroll_area`

Scrollt einen [scrollbaren Bereich](/scrollable-areas) oder ein [Textelement](/elements#text). Richte die Aktion im zugehörigen Fenster ein:

- **Kennung des zu scrollenden Elements**: der Bereich oder Text, der gescrollt werden soll.
- **Scrollen zu**:
  - **Anfang** oder **Ende**.
  - **Position**: die **horizontale Position** und **vertikale Position** in Pixeln. Lass eines der Felder leer, um es unverändert zu lassen.
  - **Element** (nur Bereiche): scrollt, bis das Element mit der **Kennung des Elements, zu dem gescrollt werden soll**, am Anfang steht.
  - **Zeilennummer** (nur Texte): Die erste Zeile ist `1`.
  - **Zeile mit Text** (nur Texte): die erste Zeile, die den **Text in der Zeile** enthält. Groß- und Kleinschreibung sind dabei unerheblich.
- **Sanft dorthin gleiten**: gleitet statt direkt dorthin zu springen. Für das Element muss sanftes Scrollen aktiviert sein.

Hat es kein passendes Element, passiert nichts.

## Audio und Video

### Nächster Titel

**Kennung:** `audio_next_track`

Springt zum nächsten Titel eines [Audioelements](/elements#audio).

**Wert:** die Kennung des Audioelements, zum Beispiel `menu_music`

### Vorheriger Titel

**Kennung:** `audio_previous_track`

Springt zum vorherigen Titel eines [Audioelements](/elements#audio).

**Wert:** die Kennung des Audioelements

### Lautstärke des Titels festlegen

**Kennung:** `set_audio_element_volume`

Legt die Lautstärke eines [Audioelements](/elements#audio) zwischen `0.0` (0 %) und `1.0` (100 %) fest.

**Wert:** `element_identifier:volume`, zum Beispiel `menu_music:0.5`

### Titel wiedergeben/anhalten

**Kennung:** `audio_toggle_play`

Hält ein laufendes [Audioelement](/elements#audio) an oder setzt ein angehaltenes fort.

**Wert:** die Kennung des Audioelements

### Audio abspielen

**Kennung:** `play_audio`

Spielt eine Audiodatei einmal ab. Richte im zugehörigen Fenster die **Audioquelle**, den **Soundkanal** und die **Grundlautstärke** (bis zu 100 %) ein.

- FancyMenu wartet bis zu zehn Sekunden, bis das Audio geladen ist.
- Funktioniert nicht in einem [Ticker](/elements#ticker), der im Hintergrund (asynchron) läuft. FancyMenu zeigt stattdessen einen Fehler an.

[**Alle Aktions-Audios stoppen**](#stop-all-action-audios) stoppt die von dieser Aktion gestarteten Audios.

### Alle Aktions-Audios stoppen

**Kennung:** `stop_all_action_audios`

Stoppt alle Audios, die mit [**Audio abspielen**](#play-audio) gestartet wurden. Audioelemente, Menü-Sounds und Button-Sounds laufen weiter.

**Wert:** keiner

### Lautstärke des Videoelements festlegen

**Kennung:** `set_video_element_volume`

Legt die Lautstärke eines [Videoelements](/video) zwischen `0.0` (0 %) und `1.0` (100 %) fest.

**Wert:** `video_element_identifier:volume`

### Wiedergabezeit des Videoelements festlegen

**Kennung:** `set_video_element_play_time`

Springt bei einem [Videoelement](/video) zu einem Zeitpunkt in Millisekunden.

**Wert:** `video_element_identifier:time_in_ms`, zum Beispiel `intro_video:30000`

### Wiedergabepause des Videoelements umschalten

**Kennung:** `toggle_video_element_pause_state`

Hält ein laufendes [Videoelement](/video) an oder setzt ein angehaltenes fort.

**Wert:** die Kennung des Videoelements

### Lautstärke des Videohintergrunds festlegen

**Kennung:** `set_video_menu_background_volume`

Legt die Lautstärke eines [Videomenühintergrunds](/video) zwischen `0.0` (0 %) und `1.0` (100 %) fest.

**Wert:** `background_identifier:volume`

> [!NOTE]
> Um die Kennung eines Menühintergrunds zu erhalten, klicke mit der rechten Maustaste auf den Editorhintergrund und wähle **Hintergrundkennung kopieren**.

### Wiedergabezeit des Videohintergrunds festlegen

**Kennung:** `set_video_menu_background_play_time`

Springt bei einem [Videomenühintergrund](/video) zu einem Zeitpunkt in Millisekunden.

**Wert:** `background_identifier:time_in_ms`

### Wiedergabepause des Videohintergrunds umschalten

**Kennung:** `toggle_video_menu_background_pause_state`

Hält einen laufenden [Videomenühintergrund](/video) an oder setzt einen angehaltenen fort.

**Wert:** die Kennung des Menühintergrunds

## Welten und Server

### Server beitreten

**Kennung:** `joinserver`

Verbindet sich mit einem Minecraft-Server.

**Wert:** `Adresse` oder `Adresse:Port`, zum Beispiel `play.example.net`

Ohne Port wird `25565` verwendet. Wenn gerade eine Welt oder ein Server geladen ist, wird stattdessen ein Fehler angezeigt. Server, die noch nicht in der Serverliste stehen, werden hinzugefügt.

### Welt betreten

**Kennung:** `loadworld`

Lädt eine Einzelspielerwelt.

**Wert:** der Ordnername der Welt im Ordner `saves`, zum Beispiel `Survival Island`

Gibt es keine solche Welt, passiert nichts. Wenn gerade eine Welt oder ein Server geladen ist, wird stattdessen ein Fehler angezeigt.

### Letzte Welt betreten/letztem Server beitreten

**Kennung:** `join_last_world`

Lädt die Welt oder verbindet sich mit dem Server, auf dem der Spieler zuletzt gespielt hat.

**Wert:** keiner

Wenn gerade eine Welt oder ein Server geladen ist, wird ein Fehler angezeigt. Server, die noch nicht in der Serverliste stehen, werden hinzugefügt.

### Welt oder Server verlassen

**Kennung:** `disconnect_server_or_world`

Verlässt die Welt oder den Server und öffnet ein Menü.

**Wert:** die [Bildschirmkennung](/screen-identifiers) des zu öffnenden Menüs, zum Beispiel `title_screen`

Funktioniert nur, wenn eine Welt geladen ist. Auch [benutzerdefinierte GUIs](/custom-guis) funktionieren. Kann das Menü nicht geöffnet werden, erscheint der Titelbildschirm.

## Chat und Befehle

### Chatnachricht/Befehl senden

**Kennung:** `sendmessage`

Sendet eine Chatnachricht oder führt einen Befehl aus, als hätte der Spieler ihn eingegeben.

**Wert:** die Nachricht oder ein Befehl mit `/`, zum Beispiel `/spawn`

### Befehl als integrierter Server ausführen

**Kennung:** `execute_command_as_integrated_server`

Führt im Einzelspielermodus einen Befehl als Server aus – unabhängig von den Berechtigungen des Spielers oder davon, ob Cheats aktiviert sind.

**Wert:** der Befehl, zum Beispiel `/give @p minecraft:diamond 1`

> [!WARNING]
> Funktioniert nur im Einzelspielermodus, wenn die Welt nicht für LAN geöffnet ist. Andernfalls passiert nichts.

### In den Chat einfügen

**Kennung:** `paste_to_chat`

Fügt Text in das Chat-Eingabefeld ein, wenn eine Welt geladen ist. Ist der Chat nicht geöffnet, wird er mit dem Text geöffnet.

**Wert:** `true:text` fügt den Text zum bereits eingegebenen hinzu; `false:text` ersetzt ihn

### Im Chat anzeigen [clientseitig]

**Kennung:** `display_in_chat_client_side`

Zeigt eine Chatnachricht an, die nur dieser Spieler sieht. Es wird nichts an den Server gesendet.

**Wert:** der Text mit [Formatierungscodes](/text-formatting#minecraft-text-formatting) oder als Minecraft-Textkomponenten im JSON-Format, zum Beispiel `&aWillkommen zurück!`

Wenn keine Welt geladen ist, passiert nichts.

## Variablen und Listen

### Variablenwert festlegen (FM-Variable)

**Kennung:** `set_variable`

Legt eine [Variable](/variables) fest.

**Wert:** `variable_name:value`, zum Beispiel `coins:100`

- Nur der erste Doppelpunkt `:` trennt den Namen vom Wert.
- [Listenvariablen](/variables#text-and-list-variables) bleiben Listen: Ein JSON-Array wie `["a","b"]` wird zu ihren Einträgen, anderer Text wird zu ihrem einzigen Eintrag und ein leerer Wert leert sie.

### Variable löschen (FM-Variable)

**Kennung:** `delete_variable`

Löscht eine [Variable](/variables) vollständig. Alle anderen Variablen bleiben erhalten. Um sie nur zu leeren, verwende [**Variablenwert festlegen (FM-Variable)**](#set-variable-value-fm-variable).

**Wert:** der Name der Variable

### Alle Variablen löschen (FM-Variable)

**Kennung:** `clear_variables`

Löscht alle [Variablen](/variables), sowohl Text- als auch Listenvariablen.

**Wert:** keiner

### Zur Liste hinzufügen (FM-Variable)

**Kennung:** `add_to_list`

Fügt einer [Listenvariable](/variables#list-actions) einen Eintrag hinzu.

- **Listenvariable**: der Name der Liste. Gibt es noch keine Variable mit diesem Namen, erstellt die Aktion die Liste.
- **Neuer Eintrag**: der Text des Eintrags.
- **Index (optional)**: die Position des Eintrags. Ist das Feld leer, wird er am Ende hinzugefügt. Die folgenden Einträge rücken um eine Position nach hinten.
- **Überspringen, wenn bereits in der Liste**: Fügt nichts hinzu, wenn die Liste bereits einen Eintrag mit demselben Text enthält. Mit **Groß-/Kleinschreibung ignorieren** stimmen `Apple` und `apple` überein.

### Listeneintrag festlegen (FM-Variable)

**Kennung:** `set_list_entry`

Ersetzt den Eintrag am angegebenen **Index** einer [Listenvariable](/variables#list-actions) durch einen **Neuen Wert**. Gibt es dort keinen Eintrag, passiert nichts.

### Aus Liste entfernen (FM-Variable)

**Kennung:** `remove_from_list`

Entfernt Einträge aus einer [Listenvariable](/variables#list-actions). Unter **Entfernen** legst du fest, welche Einträge gelöscht werden:

- **Eintrag am Index**: der Eintrag an einem bestimmten Index.
- **Erster Treffer**: der erste Eintrag, der genau dem **Zu entfernenden Wert** entspricht.
- **Alle Treffer**: alle Einträge, die diesem Wert entsprechen.

Mit **Groß-/Kleinschreibung ignorieren** stimmen `Apple` und `apple` überein.

### Liste leeren (FM-Variable)

**Kennung:** `clear_list`

Entfernt alle Einträge einer [Listenvariable](/variables#list-actions). Die leere Liste bleibt bestehen.

### Liste festlegen (FM-Variable)

**Kennung:** `set_list`

Ersetzt alle Einträge einer [Listenvariable](/variables#list-actions). Unter **Einträge aus** legst du fest, woher sie stammen:

- **Text aufteilen**: Teilt den **Aufzuteilenden Text** am **Trennzeichen**, zum Beispiel `,`. Ein leeres Trennzeichen teilt an Zeilenumbrüchen. Mit **Einträge kürzen** werden Leerzeichen am Anfang und Ende entfernt; **Leere Einträge überspringen** lässt leere Einträge aus.
- **JSON-Array**: Verwendet die Einträge eines Arrays wie `["Diamonds","Emeralds"]` oder `$$other_list`, um eine andere Liste zu kopieren. Anderer Text wird zum einzigen Eintrag; leerer Text leert die Liste.

Das Fenster zeigt eine Vorschau der Einträge.

### Liste sortieren (FM-Variable)

**Kennung:** `arrange_list`

Ändert die Reihenfolge einer [Listenvariable](/variables#list-actions). Unter **Sortierung** stehen folgende Optionen zur Verfügung:

- **A–Z sortieren** und **Z–A sortieren**: Sortiert alphabetisch.
- **Zahlen, kleinste zuerst** und **Zahlen, größte zuerst**: Sortiert nach Zahlen. Einträge, die keine Zahlen sind, werden ans Ende verschoben.
- **Reihenfolge umkehren**: Der letzte Eintrag wird zum ersten.
- **Mischen**: Ordnet die Einträge zufällig an.
- **Duplikate entfernen**: Behält nur den ersten Eintrag jedes Werts.

Bei allen Listenaktionen hat der erste Eintrag den Index `0`; `-1` steht für den letzten Eintrag. Der Listenname kann Platzhalter enthalten. Steht `$$` davor, verwendet die Aktion den Wert dieser Variable als Listennamen. Textvariablen, die einen Wert enthalten, bleiben unverändert; die Aktion schreibt eine Warnung ins Spiellog.

## Web und Netzwerk

### URL im Browser öffnen

**Kennung:** `openlink`

Öffnet ohne vorherige Nachfrage eine Website im Standardbrowser oder eine neue E-Mail in der Standard-E-Mail-App.

**Wert:** der Link, zum Beispiel `https://discord.gg/example`

- Website-Links beginnen mit `https://` oder `http://`.
- E-Mail-Links beginnen mit `mailto:` und können die Felder `to`, `cc`, `bcc`, `subject` und `body` vorausfüllen, zum Beispiel `mailto:feedback@example.com?subject=Modpack%20Feedback`. `%20` steht für ein Leerzeichen.

Verwende nur Links, denen du vertraust.

### HTTP-Anfrage senden

**Kennung:** `send_http_request`

Sendet im Hintergrund eine Webanfrage. Die Antwort kann ins Spiellog geschrieben oder in einer Variable gespeichert werden.

| Einstellung | Funktion |
|---|---|
| URL | Die HTTP- oder HTTPS-Adresse. |
| Methode | `GET`, `POST`, `PUT`, `DELETE`, `PATCH`, `HEAD` oder `OPTIONS`. |
| Inhalt | Die zu sendenden Daten. Wird nicht mit `GET` und `HEAD` gesendet. |
| Inhaltstyp | Der `Content-Type` des Inhalts, zum Beispiel `application/json`. |
| Zeitlimit | Anzahl der Sekunden, die auf die Verbindung und die Antwort gewartet wird. |
| Antwort protokollieren | Schreibt die Antwort ins Spiellog. |
| Antwortvariable | Speichert die Antwort nach ihrem Eingang in dieser Variable. |
| Einzeilige Antwort | Entfernt Zeilenumbrüche aus der Antwort, bevor sie gespeichert wird. |
| Authentifizierung | Keine, Basic, Bearer oder API-Schlüssel. |
| Header | Zusätzliche Anfrage-Header. |

Die nächste Aktion wartet nicht auf die Antwort. Auch Fehlerantworten werden protokolliert und gespeichert. Füge keine Passwörter oder Zugriffstoken in die Aktion ein: Jeder, der Zugriff auf das Layout hat, kann sie lesen.

### FM-Daten an Server senden

**Kennung:** `send_fm_data_to_server`

Sendet [FM-Daten](/fm-data) an den Server, auf dem ebenfalls FancyMenu installiert sein muss.

**Wert:** `data_identifier||data`

### Verbindung zu Remote-Server herstellen

**Kennung:** `connect_to_remote_server`

Verbindet sich mit einem Remote-Server oder verwendet eine bereits geöffnete Verbindung.

**Wert:** die Adresse des Servers, zum Beispiel `wss://example.com/ws`

Unter [Kommunikation mit Remote-Servern](/remote-server-communication#url-modes) findest du die unterstützten Adressen.

### Daten an Remote-Server senden

**Kennung:** `send_data_to_remote_server`

Sendet Text an einen Remote-Server und stellt bei Bedarf zuerst eine Verbindung her.

**Wert:** `server_address||data`

### Verbindung zu Remote-Server schließen

**Kennung:** `close_remote_server_connection`

Schließt eine Verbindung zu einem Remote-Server.

**Wert:** die Anfrage-ID, in der Regel `$$request_id` aus [**Bei Verbindung zu Remote-Server**](/listeners#on-remote-server-connected)

### Alle Verbindungen zu Remote-Servern schließen

**Kennung:** `close_all_remote_server_connections`

Schließt alle Verbindungen zu Remote-Servern, die FancyMenu geöffnet hat.

**Wert:** keiner

## Dateien

Dateiaktionen funktionieren nur innerhalb des Spielordners (Instanzordners). Pfade, die mit `.minecraft/` beginnen, verwenden stattdessen den standardmäßigen `.minecraft`-Ordner, der sich an einem anderen Speicherort befinden kann.

Zum Schutz der Computer von Spielern gilt Folgendes:

- Dateiaktionen können nur Datendateien erstellen, etwa Konfigurations-, Bild-, Audio- und Textdateien.
- Im Ordner `mods` können Dateiaktionen Dateien nur umbenennen.
- Dateien des Launchers und der Minecraft-Installation können gelesen, aber nicht geändert werden.
- Einige Ordner des Launchers und des Modloaders sind gesperrt.

Wenn FancyMenu etwas blockiert, zeigt es dem Spieler eine Warnung dazu an, was blockiert wurde und warum.

### Datei im Spielverzeichnis erstellen

**Kennung:** `create_file_in_game_dir`

Erstellt eine leere Datei. Fehlende Ordner werden ebenfalls erstellt. Eine bereits vorhandene Datei bleibt unverändert.

**Wert:** der Dateipfad, zum Beispiel `config/mymodpack/first_start.txt`

### Datei/Ordner im Spielverzeichnis löschen

**Kennung:** `delete_file_in_game_dir`

Löscht eine Datei oder einen Ordner samt Inhalt.

**Wert:** der Pfad, zum Beispiel `config/mymodpack/cache.txt`

Steht am Ende ein `*`, wie bei `config/downloads/*`, werden alle Dateien direkt in diesem Ordner gelöscht. Der Ordner und seine Unterordner bleiben erhalten.

### Datei/Ordner im Spielverzeichnis kopieren

**Kennung:** `copy_file_in_game_dir`

Kopiert eine Datei oder einen Ordner samt Inhalt.

**Wert:** `source||destination`, zum Beispiel `config/presets/default.json||config/mymod/settings.json`

- Mit einem `*` am Ende der Quelle, zum Beispiel `config/presets/*||config/mymod/`, werden alle Dateien direkt in diesem Ordner kopiert, aber keine Unterordner. Das Ziel muss dann ein Ordner sein und wird bei Bedarf erstellt.
- Vorhandene Dateien werden nicht überschrieben: Gibt es das Ziel bereits, schlägt die Aktion fehl.

### Datei/Ordner im Spielverzeichnis verschieben

**Kennung:** `move_file_in_game_dir`

Verschiebt eine Datei oder einen Ordner samt Inhalt.

**Wert:** `source||destination`

Ein `*` am Ende der Quelle funktioniert wie bei [**Datei/Ordner im Spielverzeichnis kopieren**](#copy-filefolder-in-game-directory). Vorhandene Dateien werden nicht überschrieben.

### Datei/Ordner im Spielverzeichnis umbenennen

**Kennung:** `rename_file_in_game_dir`

Benennt eine Datei oder einen Ordner um. Gibt es den neuen Namen bereits, schlägt die Aktion fehl.

**Wert:** `path||new_name`, zum Beispiel `config/mymod/old_name.txt||new_name.txt`

Um einen Mod zu deaktivieren, füge `.disabled` an das Ende des Dateinamens an:

```
mods/examplemod-1.0.jar||examplemod-1.0.jar.disabled
```

### Datei ins Spielverzeichnis herunterladen

**Kennung:** `download_file_to_game_dir`

Lädt eine Datei im Hintergrund in einen Ordner herunter.

**Wert:** `url||target_folder`, zum Beispiel `https://example.com/pack.zip||downloads`

- Der zweite Teil ist ein Ordner, kein Dateiname. FancyMenu übernimmt den Namen aus dem Download oder dem Link.
- Eine Datei mit demselben Namen wird überschrieben.
- [**Bei Datei-Download über Aktion**](/listeners#on-file-downloaded-via-action) wird ausgeführt, sobald der Download abgeschlossen ist oder fehlschlägt. Bei Erfolg enthält `$$target_file_path` den Speicherpfad der Datei.

### ZIP-Datei im Spielverzeichnis entpacken

**Kennung:** `extract_zip_file_in_game_dir`

Entpackt eine ZIP-Datei im Hintergrund in einen Ordner.

**Wert:** `zip_path||target_folder`, zum Beispiel `downloads/pack.zip||resourcepacks/MyPack`

Dateien mit denselben Namen werden ersetzt. Es wird kein zusätzlicher Ordner mit dem Namen der ZIP-Datei erstellt. [**Bei ZIP-Entpacken über Aktion**](/listeners#on-zip-extracted-via-action) wird ausgeführt, sobald der Vorgang abgeschlossen ist. Entpacke nur ZIP-Dateien, denen du vertraust.

### Datei/Ordner im Spielverzeichnis öffnen

**Kennung:** `open_file_folder_in_game_dir`

Öffnet einen Ordner im Dateimanager oder eine Datei mit dem dafür vorgesehenen Systemprogramm.

**Wert:** der Pfad, zum Beispiel `screenshots`

Es können Ordner und folgende Dateitypen geöffnet werden:

| Typ | Dateiendungen |
|---|---|
| Bilder | `png`, `apng`, `jpg`, `jpeg`, `jpe`, `jfif`, `gif`, `bmp`, `webp`, `tif`, `tiff`, `ico`, `avif`, `heic`, `heif`, `tga` |
| Audio | `mp3`, `ogg`, `oga`, `opus`, `wav`, `flac`, `m4a`, `aac`, `aif`, `aiff`, `mid`, `midi` |
| Video | `mp4`, `m4v`, `webm`, `mkv`, `mov`, `avi`, `ogv`, `mpg`, `mpeg` |
| Text und Konfigurationen | `txt`, `log`, `json`, `json5`, `jsonc`, `md`, `toml`, `yml`, `yaml`, `properties`, `cfg`, `conf`, `ini`, `mcmeta`, `lang`, `snbt`, `mcfunction`, `fsh`, `vsh`, `glsl` |

In den 10 Sekunden nach dem Öffnen können Dateiaktionen die geöffnete Datei oder den geöffneten Ordner sowie den übergeordneten Ordner weder ändern noch verschieben oder löschen.

### Datei im Spielverzeichnis beschreiben

**Kennung:** `write_file_in_game_dir`

Schreibt Text in eine Datei. Die Datei und ihre Ordner werden bei Bedarf erstellt.

**Wert:** `path|||text|||append`, zum Beispiel `config/mymodpack/log.txt|||Server beigetreten\n|||true`

`\n` beginnt eine neue Zeile. Ist `append` auf `true` gesetzt, wird der Text am Ende der Datei angefügt. Bei `false` wird der vorhandene Inhalt ersetzt.

### Datei auf dem System auswählen

**Kennung:** `select_file_to_game_dir`

Öffnet die Dateiauswahl des Systems und kopiert die ausgewählte Datei in den Spielordner.

**Wert:** `target_path|||filter_name|||extensions|||overwrite`, zum Beispiel `config/fancymenu/assets/background.png|||Images|||png;jpg|||true`

- `target_path` ist der vollständige Pfad der Kopie einschließlich Dateiname.
- Trenne Dateiendungen mit `;` oder `,`. Ohne angegebene Endungen können alle Dateien ausgewählt werden.
- Ist `overwrite` auf `false` gesetzt, schlägt die Aktion fehl, wenn die Datei bereits vorhanden ist.

[**Bei Dateiauswahl**](/listeners#on-file-selected) wird ausgeführt, wenn die Datei kopiert wurde, die Dateiauswahl abgebrochen wurde oder ein Fehler aufgetreten ist.

## Spiel und FancyMenu

### Minecraft beenden

**Kennung:** `quitgame`

Schließt das Spiel.

**Wert:** keiner

### Minecraft-Option festlegen

**Kennung:** `edit_minecraft_option`

Ändert eine Minecraft-Option, zum Beispiel die Renderdistanz oder die GUI-Skalierung.

**Wert:** `option_name:value`, zum Beispiel `renderDistance:12`

Die Namen der Optionen findest du unter [Minecraft-Optionen](/minecraft-options).

### Tastenbelegung nachahmen

**Kennung:** `mimic_keybind`

Drückt eine Minecraft-Tastenbelegung, etwa Springen oder Schleichen, und kann die Taste gedrückt halten.

**Wert:** `keybind|||hold|||duration_ms`, zum Beispiel `key.jump|||false|||1000`

| Teil | Bedeutung |
|---|---|
| `keybind` | Die ID der Tastenbelegung, zum Beispiel `key.jump` oder `key.sneak`. |
| `hold` | Bei `true` wird die Taste gehalten, bei `false` einmal gedrückt. |
| `duration_ms` | Wie lange die Taste in Millisekunden gehalten wird. Ohne Angabe gilt `1000`. |

### Ressourcenpaket verwalten

**Kennung:** `manage_resource_pack`

Aktiviert oder deaktiviert ein Ressourcenpaket. Richte die Aktion im zugehörigen Fenster ein:

- **Ziel-Ressourcenpaket**: der Name des Pakets, wie er im Bildschirm „Ressourcenpakete“ angezeigt wird. Groß- und Kleinschreibung sind unerheblich.
- **Aktionsmodus**: **Aktivieren**, **Deaktivieren** oder **Umschalten**.
- **Ressourcen neu laden**: Lädt die Ressourcenpakete direkt nach der Änderung neu. Deaktiviere diese Option, um sie später neu zu laden, etwa mit [**Ressourcenpakete neu laden**](#reload-resource-packs).

Ressourcenpakete, die das Spiel benötigt, können nicht deaktiviert werden.

### Ressourcenpakete neu laden

**Kennung:** `reload_resource_packs`

Lädt die Ressourcenpakete neu, wie mit `F3 + T`. Fünf Sekunden nach einem Neuladen bewirkt die Aktion nichts, damit nicht ständig neu geladen wird.

**Wert:** keiner

### FancyMenu neu laden

**Kennung:** `reloadmenu`

Lädt Layouts, [benutzerdefinierte GUIs](/custom-guis), [Panoramen](/panoramas), [Diashows](/slideshows), Einstellungen und Dateien von FancyMenu neu. Ressourcenpakete werden nicht neu geladen.

**Wert:** keiner

> [!WARNING]
> Das Neuladen dauert einen Moment. Verwende die Aktion für einen Button, niemals in einem [Ticker](/elements#ticker) oder einem [Listener](/listeners), der häufig ausgeführt wird.

### Zeitplaner starten

**Kennung:** `start_scheduler`

Startet einen [Zeitplaner](/schedulers).

**Wert:** die Kennung des Zeitplaners

### Zeitplaner stoppen

**Kennung:** `stop_scheduler`

Stoppt einen [Zeitplaner](/schedulers).

**Wert:** die Kennung des Zeitplaners

### Text in Zwischenablage kopieren

**Kennung:** `copytoclipboard`

Kopiert Text in die Zwischenablage.

**Wert:** der Text, zum Beispiel `play.example.net`

### Im Spiellog ausgeben

**Kennung:** `print_to_log`

Schreibt eine Zeile ins Spiellog. Nützlich, um herauszufinden, was ein Skript macht.

**Wert:** der Text
