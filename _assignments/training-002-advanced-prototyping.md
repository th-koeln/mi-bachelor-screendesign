---
titel: Advanced Prototyping
tags: 
  - Prototyping
  - Figma
  - WS2627
published: true

---

Heute beschäftigen wir uns mit dem Thema „Advanced Prototyping“. Hilfestellungen bekommen Sie im [dazu vorgesehenen Training](/mi-bachelor-screendesign/lehrveranstaltungen/045-training-advanced-prototyping/). Das Training besteht aus drei Teilen. Für Teil 1 und Teil 2 finden Sie hier die Übungen, Teil 3 ist eine Live-Demo.

---

## Teil 1: Grundlagen am Podcast Player

Duplizieren Sie die Figma-Datei [SD 2026 - Podcast Player - Advanced Prototyping](https://www.figma.com/design/BQoZkTtpaeKOkojVgqguit/) in Ihren eigenen Workspace. Sie ist die Ausgangsbasis für die folgenden Übungen. Auf der Seite **Übung Teil 1** finden Sie Aufgabe und Ziel. Die Marker am Screen zeigen, welche Komponenten entstehen sollen. Neben jedem Screen liegt ein leerer Frame „… – Ihre Lösung“. Darin bauen Sie den Screen neu auf, das Original dient als Vorlage. Bearbeiten Sie zunächst nur die Overview, die Playlist ist eine Bonusübung.

### Übung 1 - Variablen und Text Styles

* Erzeugen Sie Variablen für alle verwendeten Farben und weisen Sie diese den vorhandenen Elementen zu.
* Erzeugen Sie Variablen für alle verwendeten Schriftgrößen und -schnitte und die eingesetzte Schriftfamilie.
* Leiten Sie aus den zuvor definierten Variablen Text Styles ab und weisen Sie diese den vorhandenen Textelementen zu.

### Übung 2 - Komponenten

* Erzeugen Sie Komponenten und Varianten von Komponenten für Elemente, bei denen es sinnvoll ist, zum Beispiel für den Play- und Pause-Button. Diese helfen dabei, ein konsistentes Layout auch über mehrere Views hinweg zu ermöglichen.
* Sortieren Sie die Elemente in der Ebenenleiste nach einem System, das Sie sich vorher überlegt haben. Eine Möglichkeit ist, die Elemente in der Reihenfolge zu sortieren, in der sie auf der Zeichenfläche vorkommen, und zwar von oben nach unten.
* Geben Sie den Elementen sprechende Namen. Überlegen Sie sich ein Schema, das Sie für die Benennung verwenden.

### Übung 3 - Auto Layout und Constraints

Für den bestehenden Screen soll ein Layout für das Querformat entstehen.

* Konfigurieren Sie die Elemente der Overview so, dass sie flexibel auf Größenänderungen des Frames oder der Elemente selbst reagieren.
* Übertragen Sie Ihren Screen in den vorbereiteten Frame **01 overview – Querformat (Übung 3)** (640 × 360) und passen Sie die Elemente an die neue Ausrichtung an.

### Bonus - Playlist

* Bauen Sie die Playlist im Frame **02 playlist – Ihre Lösung** mit den Variablen, Text Styles und Komponenten nach, die Sie für die Overview angelegt haben.
* Statusleiste und Player-Leiste verwenden Sie als Instanzen wieder. Neu anlegen müssen Sie nur, was noch fehlt, zum Beispiel eine Komponente für die Episoden, die Sie mit Auto Layout zu einer Liste stapeln.

---

## Teil 2: Tablet-Screens mit dem Cranach Design System

In Teil 2 lernen Sie das Design System kennen, mit dem Sie später im Projekt arbeiten, und bauen damit drei Tablet-Screens nach.

* Duplizieren Sie die Figma-Datei [SD 2026 - Cranach Design System - Advanced Prototyping](https://www.figma.com/design/h7nkBrBtVxkpn48BkNqjH8/) in Ihren Workspace.
* Sehen Sie sich auf der Seite **Übersicht** an, welche Variablen, Text Styles und Komponenten es gibt.
* Öffnen Sie die Seite **Übung Teil 2**. Dort finden Sie drei Wireframes für das Tablet (11 Zoll, Querformat, 1194 × 834). In der orangefarbenen Fläche über jedem Screen steht das Ziel. Die nummerierten Marker zeigen, welche Komponente wohin gehört, die Legende daneben nennt die Namen.

### Übung 4 - Drei Tablet-Screens

Bauen Sie die drei Screens nach:

1. **Werkauswahl:** Aus einem Raster von Werk-Karten wird ein Werk ausgewählt. Die Karten lassen sich nach Aufnahmeart filtern.
2. **Werkansicht:** Ein Werk lässt sich in verschiedenen Aufnahmearten vergleichen. Aufnahmearten, die es zu einem Werk nicht gibt, sind nicht wählbar.
3. **Info-Overlay:** Das Overlay erklärt, was die gewählte Aufnahmeart zeigt.

Dabei gilt:

* Bauen Sie jeden Screen im leeren Frame rechts neben der Legende („01 Werkauswahl – Ihre Lösung“ usw., 1194 × 834).
* Arbeiten Sie nur mit den Komponenten, Variablen und Text Styles des Design Systems, also ohne feste Farbwerte oder Schriftgrößen.
* Ersetzen Sie die grauen Platzhalter durch die Komponenten aus der Legende und verwenden Sie für die Bilder Gemälde aus dem [Datensatz der Cranach-Meisterwerke](https://th-koeln.sciebo.de/s/9sZ4JBcTmQNRfqe).
* Setzen Sie Auto Layout so ein, dass auch lange Titel das Layout nicht sprengen.

### Bonus - Klickbarer Prototyp

Verbinden Sie Ihre eigenen Screens (nicht die Wireframes) zu einem klickbaren Prototyp. Die einzelnen Schritte stehen in den Legenden unter „Prototyp (Bonus)“.

* Werk antippen → Werkansicht
* Info antippen → Info-Overlay (als Overlay, nicht als eigener Screen)
* Schließen antippen → zurück zur Werkansicht
