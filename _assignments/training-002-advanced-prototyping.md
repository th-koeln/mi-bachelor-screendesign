---
titel: Advanced Prototyping
tags: 
  - Prototyping
  - Figma
  - WS2627
published: true

---

Heute beschäftigen wir uns mit dem Thema „Advanced Prototyping”. Hilfestellungen bekommen Sie in dem [dazu vorgesehenen Training](/mi-bachelor-screendesign/lehrveranstaltungen/045-training-advanced-prototyping/). Das Training hat drei Teile. Zu Teil 1 und Teil 2 gibt es hier Übungen, Teil 3 ist eine Live-Demo.

---

## Teil 1: Grundlagen am Podcast Player

Duplizieren Sie die Figma-Datei [SD 2026 - Podcast Player - Advanced Prototyping](https://www.figma.com/design/BQoZkTtpaeKOkojVgqguit/) in Ihren eigenen Workspace. Sie ist die Ausgangsbasis für die folgenden Übungen. Auf der Seite **Übung Teil 1** stehen die Aufgabe und das Ziel, Marker am Screen zeigen, welche Komponenten entstehen sollen. Bearbeiten Sie zuerst nur den Frame **overview**. Die Playlist ist eine Bonusübung.

### Übung 1 - Variablen und Text Styles

* Erzeugen Sie Variablen für alle verwendeten Farben und weisen Sie diese den vorhandenen Elementen zu.
* Erzeugen Sie Variablen für alle verwendeten Schriftgrößen und -schnitte und die eingesetzte Schriftfamilie.
* Leiten Sie aus den zuvor definierten Variablen Text Styles ab und weisen Sie diese den vorhandenen Textelementen zu.

### Übung 2 - Komponenten

* Erzeugen Sie Komponenten und Varianten von Komponenten für Elemente, bei denen es sinnvoll ist, zum Beispiel für den Play- und Pause-Button.
* Sortieren Sie die Elemente in der Ebenenleiste nach einem System, das Sie sich vorher überlegt haben. Eine Möglichkeit: in der Reihenfolge, in der sie auf der Zeichenfläche vorkommen, von oben nach unten.
* Geben Sie den Elementen sprechende Namen. Überlegen Sie sich ein Schema, das Sie für die Benennung verwenden.

### Übung 3 - Auto Layout und Constraints

* Konfigurieren Sie die Elemente der Overview so, dass sie flexibel auf Größenänderungen des Frames oder der Elemente selbst reagieren.
* Duplizieren Sie den Frame, stellen Sie ihn auf das Querformat um und justieren Sie die Elemente für die neue Ausrichtung.

### Bonus - Playlist

* Bauen Sie den Frame **playlist** mit Ihren Variablen, Text Styles und Komponenten aus der Overview nach.
* Verwenden Sie Statusleiste und Player-Leiste als Instanzen wieder. Ergänzen Sie nur, was fehlt, etwa eine Komponente für die Episoden, die Sie mit Auto Layout zur Liste stapeln.

---

## Teil 2: Tablet-Screens mit dem Cranach Design System

Jetzt wenden Sie das Gelernte im Projekt an. Grundlage ist das Design System des Cranach Digital Archive, vereinfacht für die Installation.

* Duplizieren Sie die Figma-Datei [SD 2026 - Cranach Design System - Advanced Prototyping](https://www.figma.com/design/h7nkBrBtVxkpn48BkNqjH8/) in Ihren Workspace. Sie ist auch die Grundlage für Ihr Projekt.
* Schauen Sie sich auf der Seite **Übersicht** an, welche Variablen, Text Styles und Komponenten es gibt.
* Öffnen Sie die Seite **Übung Teil 2**. Dort liegen drei Wireframes für das Tablet (11 Zoll, Querformat, 1194 × 834). Über jedem Screen steht in einer gelben Leiste das Ziel. Nummerierte Marker im Screen zeigen, welche Komponente an welche Stelle gehört, die Legende daneben nennt sie.

### Übung 4 - Drei Tablet-Screens

Bauen Sie die drei Screens nach:

1. **Werkauswahl:** Ein Werk aus einem Raster von Werk-Karten auswählen, gefiltert nach Aufnahmeart.
2. **Werkansicht:** Ein Werk in verschiedenen Aufnahmearten vergleichen. Aufnahmen, die es zu einem Werk nicht gibt, sind nicht wählbar.
3. **Info-Overlay:** Erklären, was die gewählte Aufnahmeart zeigt.

Dabei gilt:

* Legen Sie für jeden Screen einen eigenen Frame im Format 1194 × 834 an.
* Verwenden Sie die Komponenten, Variablen und Text Styles des Design Systems. Tragen Sie keine festen Farbwerte oder Schriftgrößen ein.
* Ersetzen Sie die grauen Platzhalter durch die Komponenten aus der Legende. Für die Bilder nutzen Sie Gemälde aus dem Datensatz.
* Zeigen Sie bei jedem Werk die ID aus dem Datensatz an, zum Beispiel `AT_KHM_GG6905`.
* Setzen Sie Auto Layout so ein, dass Titel unterschiedlicher Länge das Layout nicht zerstören.

### Bonus - Klickbarer Prototyp

Verbinden Sie die Screens zu einem klickbaren Prototyp:

* Werk antippen → Werkansicht
* Info antippen → Info-Overlay (als Overlay, nicht als eigener Screen)
* Schließen antippen → zurück zur Werkansicht

---

## Video Tutorial

In diesem Figma-Video wird Schritt für Schritt ein Veranstaltungs-/Stundenplan-Layout aufgebaut: eine Colorcode-Komponente mit Varianten, Textfelder mit Auto Layout, eine Veranstaltungsliste. Der letzte Abschnitt zum Befüllen aus Google Sheets ist für diese Übungen nicht nötig.
<br><br>

<iframe width="560" height="315" src="https://www.youtube.com/embed/ljn_-YS4Zrw?si=iRfl_Wc7nZTUCi8M" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
