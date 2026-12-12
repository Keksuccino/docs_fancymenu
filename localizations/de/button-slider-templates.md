---
title: Vorlagen für Schaltflächen und Schieberegler
description: >-
  Übernimm Texturen, Sounds und Beschriftungsstil einer Vorlagen-Schaltfläche
  für alle Schaltflächen oder Schieberegler eines Bildschirms.
sourceBlobSha: dcecf1f4b8ed8fd276d04cbd060f308c22ea655e
---

# Vorlagen für Schaltflächen und Schieberegler

Eine Vorlage ist ein [Schaltflächenelement](/elements#button), dessen Aussehen auf alle anderen Schaltflächen oder Schieberegler des Bildschirms übertragen wird – sowohl auf die Standard- als auch auf deine eigenen. Änderst du die Vorlage, ändern sich alle anderen ebenfalls.

> [!TIP]
> Soll in jedem Menü des Spiels dasselbe Aussehen gelten, verwende stattdessen [Globale Anpassungen](/global-customizations). Vorlagen gelten für einen Bildschirm oder für alle Bildschirme, die ein [universelles Layout](/universal-layouts) lädt.

# Eine Vorlage erstellen

1. Füge dem Layout ein Schaltflächenelement hinzu.
2. Klicke mit der rechten Maustaste darauf, öffne **Vorlageneinstellungen** und aktiviere den **Vorlagenmodus**.
3. Setze **Einstellungen teilen mit** auf **Schaltflächen** oder **Schieberegler**.
4. Weise der Vorlage wie jeder anderen Schaltfläche die gewünschten Texturen, Sounds und Beschriftungseinstellungen zu. Ist **Schieberegler** ausgewählt, gelten die Textureinstellungen für Schieberegler.

Außerhalb des Editors wird die Vorlage nicht angezeigt. Platziere sie also an einer Stelle, an der sie nicht stört. Im Editor sieht eine Vorlage für Schieberegler wie ein Schieberegler aus.

# Was Vorlagen teilen

## Immer

- Die Schaltflächen- (oder Schieberegler-)Texturen sowie deren Einstellungen für [Nine-Slicing](/nine-slicing-and-tiling).
- Die Sounds für Darüberfahren, Verlassen und Klicken.

Solange eine Vorlage aktiv ist, verwenden die Schaltflächen ihre Texturen und Sounds anstelle der eigenen. Hat die Vorlage keine Texturen, verwenden die Schaltflächen ebenfalls keine eigenen Texturen.

## Bei Aktivierung

Aktiviere diese Optionen in den **Vorlageneinstellungen** der Vorlage:

| Einstellung | Was die Schaltflächen von der Vorlage übernehmen |
|---|---|
| **Beschriftung im Vorlagenmodus teilen** | **Beschriftung** und **Beschriftung bei Darüberfahren** sowie den gesamten Beschriftungsstil: **Beschriftungsausrichtung**, **Beschriftungsskalierung**, **Grundfarbe der Beschriftung**, **Farbe der Beschriftung bei Darüberfahren**, **Beschriftungsschatten** und **Beschriftung beim Darüberfahren unterstreichen**. |
| **X-Position im Vorlagenmodus teilen** und **Y-Position im Vorlagenmodus teilen** | Die Position. Standard-Schaltflächen werden erst verschoben, wenn ihr **Ankerpunkt** nicht mehr auf **Standard (Original)** steht. |
| **Deckkraft im Vorlagenmodus teilen** | Die Deckkraft. |
| **Sichtbarkeit im Vorlagenmodus teilen** | Die Sichtbarkeit. Die Schaltflächen werden zusammen mit der Vorlage ein- und ausgeblendet; ihre eigenen Sichtbarkeitseinstellungen, etwa **Ladeanforderungen**, werden ignoriert. Der Copyright-Text auf dem Titelbildschirm bleibt immer sichtbar. |

## Beschriftungsausrichtung für alle Schaltflächen

Mit **Beschriftung im Vorlagenmodus teilen** übernehmen alle Schaltflächen auch den Text der Vorlage. Diese Option ist daher für Bildschirme gedacht, auf denen alle Schaltflächen denselben Text haben sollen.

So kannst du nur die Beschriftungen ausrichten und ihre Texte beibehalten:

- Für einen Bildschirm: Wähle die Schaltflächen mit `Strg` + Klick aus (siehe [Auswählen](/layout-editor#selecting)), klicke mit der rechten Maustaste auf eine davon und lege einmalig für alle die **Beschriftungsausrichtung** fest.
- Für alle Menüs: Verwende **Beschriftungsausrichtung** unter [Globale Anpassungen](/global-customizations#labels).

# Wissenswertes

- Nur Schaltflächenelemente können als Vorlagen dienen. Sie funktionieren jedoch mit Standard- und benutzerdefinierten Schaltflächen sowie Schiebereglern.
- Ein Bildschirm kann gleichzeitig eine Vorlage für Schaltflächen und eine für Schieberegler haben. Gibt es mehrere Vorlagen desselben Typs, funktioniert nur eine davon.
- Eine Vorlage funktioniert nur, solange sie sichtbar ist. Mit [Bedingungen](/element-visibility) für die Vorlage kannst du sie ein- und ausschalten.
- Eine Vorlage mit **Sichtbarkeit im Vorlagenmodus teilen** funktioniert auch dann weiter, wenn sie ausgeblendet ist; die Schaltflächen werden dann ebenfalls ausgeblendet. Mit Bedingungen für eine solche Vorlage kannst du alle Schaltflächen des Bildschirms auf einmal ausblenden.
