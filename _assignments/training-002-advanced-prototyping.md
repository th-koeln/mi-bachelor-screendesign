---
titel: Advanced Prototyping
tags: 
  - Prototyping
  - Figma
  - WS2627
published: true

---

Heute beschäftigen wir uns mit dem Thema „Advanced Prototyping”. Hilfestellungen bekommen Sie in dem [dazu vorgesehenen Training](/mi-bachelor-screendesign/lehrveranstaltungen/045-training-advanced-prototyping/). Die Übungen gehören zu Teil 1 und Teil 2 des Trainings. Teil 3 ist eine Live-Demo ohne eigene Übung.

---

## Teil 1: Podcast Player

Duplizieren Sie die Figma-Datei [SD 2026 - Podcast Player - Advanced Prototyping](https://www.figma.com/design/BQoZkTtpaeKOkojVgqguit/) in Ihren Workspace. Sie ist die Ausgangsbasis für die folgenden Übungen. Auf der Seite **Übung Teil 1** sind die Aufgabe und das Ziel beschrieben. Nummerierte Marker am Screen zeigen, welche Komponenten Sie bauen sollen. Bearbeiten Sie zuerst nur den Frame **overview**. Die Playlist ist eine Bonusübung.

### Übung 1 - Variablen und Text Styles

* Legen Sie Variablen für alle verwendeten Farben an und weisen Sie sie den vorhandenen Elementen zu.
* Legen Sie Variablen für die Schriftgrößen, die Schriftschnitte und die Schriftfamilie an.
* Leiten Sie aus diesen Variablen Text Styles ab und weisen Sie sie den Textelementen zu.

### Übung 2 - Komponenten

* Machen Sie aus Elementen, bei denen es sinnvoll ist, Komponenten, bei Bedarf mit Varianten. Ein Beispiel ist der Play- und Pause-Button.
* Sortieren Sie die Elemente in der Ebenenleiste nach einem System, das Sie sich vorher überlegt haben. Sie können sie zum Beispiel von oben nach unten in der Reihenfolge sortieren, in der sie auf der Zeichenfläche vorkommen.
* Geben Sie den Elementen sprechende Namen und halten Sie sich dabei an ein einheitliches Schema.

### Übung 3 - Auto Layout und Constraints

* Richten Sie die Elemente der Overview so ein, dass sie sich anpassen, wenn sich die Größe des Frames oder der Elemente ändert.
* Duplizieren Sie den Frame, stellen Sie ihn auf Querformat um und passen Sie die Elemente an.

### Bonus - Playlist

* Bauen Sie den Frame **playlist** mit den Variablen, Text Styles und Komponenten aus der Overview nach.
* Statusleiste und Player-Leiste können Sie als Instanzen übernehmen. Neu brauchen Sie vor allem eine Komponente für eine Episode, die Sie mit Auto Layout zu einer Liste stapeln.

---

## Teil 2: Tablet-Screens mit dem Cranach Design System

In diesem Teil arbeiten Sie mit dem Design System für das Projekt. Es basiert auf dem Design System des Cranach Digital Archive und ist für die Installation vereinfacht.

* Duplizieren Sie die Figma-Datei [SD 2026 - Cranach Design System - Advanced Prototyping](https://www.figma.com/design/h7nkBrBtVxkpn48BkNqjH8/) in Ihren Workspace. Mit dieser Datei arbeiten Sie auch im Projekt weiter.
* Verschaffen Sie sich auf der Seite **Übersicht** einen Überblick über die Variablen, Text Styles und Komponenten.
* Auf der Seite **Übung Teil 2** liegen drei Wireframes für das Tablet (11 Zoll, Querformat, 1194 × 834). Die gelbe Leiste über jedem Screen beschreibt sein Ziel. Die nummerierten Marker zeigen, wo welche Komponente hingehört, und die Legende rechts daneben nennt die Komponenten.

### Übung 4 - Drei Tablet-Screens

Bauen Sie die drei Screens nach:

1. **Werkauswahl:** Aus einem Raster von Werk-Karten wird ein Werk ausgewählt. Die Werke lassen sich nach Aufnahmeart filtern.
2. **Werkansicht:** Ein Werk wird in verschiedenen Aufnahmearten verglichen. Aufnahmearten, die es für ein Werk nicht gibt, sind nicht auswählbar.
3. **Info-Overlay:** Ein Dialog erklärt, was die gewählte Aufnahmeart zeigt.

Achten Sie dabei auf Folgendes:

* Legen Sie für jeden Screen einen eigenen Frame im Format 1194 × 834 an.
* Verwenden Sie die Komponenten, Variablen und Text Styles aus dem Design System und keine fest eingetragenen Farben oder Schriftgrößen.
* Ersetzen Sie die grauen Platzhalter durch die Komponenten aus der Legende. Für die Bilder nehmen Sie Gemälde aus dem Datensatz.
* Zu jedem Werk muss die ID aus dem Datensatz sichtbar sein, zum Beispiel `AT_KHM_GG6905`.
* Nutzen Sie Auto Layout so, dass auch lange Titel das Layout nicht sprengen.

### Bonus - Klickbarer Prototyp

Verbinden Sie die Screens zu einem klickbaren Prototyp:

* Tippen auf ein Werk öffnet die Werkansicht.
* Tippen auf die Info öffnet das Info-Overlay. Legen Sie es als Overlay an, nicht als eigenen Screen.
* Tippen auf Schließen führt zurück zur Werkansicht.

---

## Video Tutorial

In diesem Video wird Schritt für Schritt ein Stundenplan-Layout in Figma aufgebaut, mit einer Colorcode-Komponente mit Varianten, Textfeldern mit Auto Layout und einer Veranstaltungsliste. Den letzten Abschnitt zu Google Sheets brauchen Sie für diese Übungen nicht.
<br><br>

<iframe width="560" height="315" src="https://www.youtube.com/embed/ljn_-YS4Zrw?si=iRfl_Wc7nZTUCi8M" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
