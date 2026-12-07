---
titel: Advanced Prototyping
kuerzel: t-ld
verantwortlich: vs
typ: training
pflicht: false
termine: 2026-12-11 11:00
empfohlene-voraussetzungen: 
check-in-frage: 
published: true
dauer: 300
raum: vor-ort-mutabor
info: Sie bauen Prototypen in Figma systematisch auf, wenden das am Tablet der Cranach-Installation mit dem Design System des Projekts an und sehen, wie ein KI-Agent über MCP mit Figma arbeitet.
assignments: |
  - [Advanced Prototyping](/mi-bachelor-screendesign/assignments/training-002-advanced-prototyping/)
material: |
  - [Figma: SD 2026 - Podcast Player - Advanced Prototyping (Teil 1)](https://www.figma.com/design/BQoZkTtpaeKOkojVgqguit/)
  - [Figma: SD 2026 - Cranach Design System - Advanced Prototyping (Teil 2)](https://www.figma.com/design/h7nkBrBtVxkpn48BkNqjH8/)
  - [Projektaufgabe 2026](https://th-koeln.github.io/mi-bachelor-screendesign-projekte/sd-2026/)
  - [Anleitungen: Agenten in VS Code mit KI:connect.nrw und Figma (Teil 3)](https://github.com/vschaefer/kiconnect-vscode-guides)

---

## Worum geht es?

Sobald die Zahl der Screens und Elemente wächst, verliert ein Figma-Projekt schnell an Struktur. Spätestens wenn zu jedem Screen noch Varianten und andere Formate dazukommen, braucht es ein System: Variablen, Text Styles, Komponenten mit Varianten und Layouts, die mitwachsen.

Das Training hat drei Teile, die aufeinander aufbauen:

1. **Grundlagen:** Sie räumen einen Podcast Player auf und bauen ihn systematisch neu auf.
2. **Anwenden im Projekt:** Sie bauen drei Tablet-Screens der Cranach-Installation mit dem Design System, das Sie für das Projekt bekommen.
3. **Ausblick:** Wir zeigen, wie ein KI-Agent in Visual Studio Code über MCP mit Figma arbeitet.

<iframe width="560" height="315" src="https://www.youtube.com/embed/A_bdqGcjuBo" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## Ablauf

|11:00|Teil 1|Grundlagen: Variablen, Text Styles, Komponenten, Auto Layout und Constraints am Podcast Player|
|12:45| |Mittagspause|
|13:15|Teil 2|Anwenden im Projekt: drei Tablet-Screens mit dem Cranach Design System|
|15:00| |Pause|
|15:10|Teil 3|Live-Demo: Figma über MCP aus Visual Studio Code steuern|
|15:40| |Hilfe beim Einrichten|
|16:00| |Ende|

## Teil 1: Grundlagen

Sie duplizieren die Datei [SD 2026 - Podcast Player - Advanced Prototyping](https://www.figma.com/design/BQoZkTtpaeKOkojVgqguit/) in Ihren Workspace und bearbeiten den Frame **overview**. Wer früher fertig ist, baut als Bonus die Playlist mit den eigenen Komponenten nach. Sie legen Variablen und Text Styles an, bauen Komponenten mit Varianten, benennen und sortieren die Ebenen und machen den Screen mit Auto Layout und Constraints fit für das Querformat. Die Übungen stehen im [Assignment](/mi-bachelor-screendesign/assignments/training-002-advanced-prototyping/).

## Teil 2: Anwenden im Projekt

Für das Projekt bekommen Sie heute das Design System des Cranach Digital Archive. Wir haben es für die Installation vereinfacht: Was nur für eine Website gebraucht wird, ist entfernt. Duplizieren Sie die Datei [SD 2026 - Cranach Design System - Advanced Prototyping](https://www.figma.com/design/h7nkBrBtVxkpn48BkNqjH8/) in Ihren Workspace. Sie ist die Grundlage für Ihr Projekt, und Sie dürfen sie erweitern.

Auf der Seite **Übung Teil 2** liegen drei Wireframes für das Tablet (11 Zoll, Querformat, 1194 × 834): Werkauswahl, Werkansicht und Info-Overlay. Sie bauen die Screens mit den Komponenten, Variablen und Text Styles des Design Systems nach und wenden damit an, was Sie in Teil 1 geübt haben. Wer Zeit hat, verbindet die Screens zu einem klickbaren Prototyp.

Die Screens sind eine Übung und keine Vorgabe für Ihr Konzept. Ideen und eigene Layouts entwickeln Sie ab dem 18.12.

## Teil 3: Figma über MCP aus Visual Studio Code

In einer Live-Demo zeigen wir, wie ein KI-Agent in Visual Studio Code (GitHub Copilot Chat im Modus Agent, mit einem Sprachmodell von KI:connect.nrw) über den Figma-MCP-Server Figma-Dateien liest und bearbeitet. Wir zeigen das an den Screens aus Teil 2:

- **Screens prüfen:** Der Agent liest einen Screen aus und prüft Benennung, Variablen und Komponenten.
- **Daten einfüllen:** Der Agent füllt Werke aus dem Projektdatensatz in die Werkauswahl.
- **Prototyp verbinden:** Der Agent verbindet die Screens zu einem klickbaren Prototyp.

Danach ist Zeit für Fragen und Hilfe beim Einrichten. Die Einrichtung ist Schritt für Schritt in den [Anleitungen](https://github.com/vschaefer/kiconnect-vscode-guides) beschrieben. Einen API-Schlüssel erzeugen Sie sich bei KI:connect.nrw selbst.

## Was muss ich mitbringen?
- eigener Rechner mit Figma
- sicherer Umgang in Figma
- für Teil 3, wenn Sie mitmachen wollen: Visual Studio Code und einen API-Schlüssel von KI:connect.nrw

## Figma-Fertigkeiten
{% comment %}Gepflegt mit dem Claude-Code-Skill /figma-fertigkeiten, siehe README.md{% endcomment %}

Hier stehen nur die Figma-Fertigkeiten, die neu dazukommen. Alles andere kennen Sie bereits aus den vorherigen Veranstaltungen.

- **Variables anlegen:** Jetzt bauen Sie die Vorgaben selbst: Farben, Zahlen und Schriftwerte sammeln Sie in einer Collection und verknüpfen sie mit Ihren Ebenen und Text Styles. Ändern Sie später einen Wert, ändert sich der ganze Podcast Player mit.
  [Figma-Hilfe](https://help.figma.com/hc/de/articles/15339657135383-Leitfaden-zu-Variablen-in-Figma) · [Video](https://www.youtube.com/watch?v=1ONxxlJnvdM)
- **Variants:** Mit Variants packen Sie verschiedene Zustände einer Komponente in ein Component Set, etwa Play und Pause. In der Instanz schalten Sie dann rechts in der Seitenleiste zwischen den Zuständen um.
  [Figma-Hilfe (englisch)](https://help.figma.com/hc/en-us/articles/360056440594-Create-and-use-variants) · [Video](https://www.youtube.com/watch?v=y29Xwt9dET0)
- **Component Properties:** Mit Properties für Text, Sichtbarkeit und Instance Swap passen Sie Instanzen an, ohne für jede Abwandlung eine neue Komponente zu bauen. Titel oder Icon ändern Sie dann direkt in der Seitenleiste.
  [Figma-Hilfe](https://help.figma.com/hc/de/articles/5579474826519-Komponenteneigenschaften-untersuchen) · [Video](https://www.youtube.com/watch?v=iIq8FLt1hUY)
- **Constraints:** Constraints bestimmen, was mit einer Ebene passiert, wenn ihr Frame breiter oder schmaler wird: ob sie am Rand bleibt oder mitwächst. Das brauchen Sie, um aus dem Hochformat-Screen die Querformat-Version zu machen.
  [Figma-Hilfe (englisch)](https://help.figma.com/hc/en-us/articles/360039957734-Apply-constraints-to-define-how-layers-resize) · [Video](https://www.youtube.com/watch?v=JZyUE5dY1Wk)
- **Mit einer Bibliothek arbeiten:** In Teil 2 bauen Sie Screens aus fertigen Komponenten und Variablen eines Design Systems, statt alles selbst zu zeichnen. Instanzen ziehen Sie aus dem Assets-Panel, Variablen und Text Styles wählen Sie in der Seitenleiste.
  [Figma-Hilfe (englisch)](https://help.figma.com/hc/en-us/articles/360041051154-Guide-to-libraries-in-Figma)

## Readings

- [How to construct a design system](https://www.freecodecamp.org/news/how-to-construct-a-design-system-864adbf2a117/)
- [Was ist ein Design Token](https://ux-ui-design.de/design-token/)
- [Naming Tokens in Design Systems](https://medium.com/eightshapes-llc/naming-tokens-in-design-systems-9e86c7444676)
- [Atomic Design](https://atomicdesign.bradfrost.com)
- [Extending Atomic Design](https://bradfrost.com/blog/post/extending-atomic-design/)

## Tools
- [Figma Plugin - Color Shades & Tints Generator](https://www.figma.com/community/plugin/1221190866182222979/color-shades-tints-generator)
- [Color Designer](https://colordesigner.io)
- [Visual Studio Code](https://code.visualstudio.com)

## Video Tutorial

In diesem Figma-Video wird Schritt für Schritt ein Veranstaltungs-/Stundenplan-Layout aufgebaut: eine Colorcode-Komponente mit Varianten, Textfelder mit Auto Layout, eine Veranstaltungsliste. Der letzte Abschnitt zum Befüllen aus Google Sheets ist für dieses Training nicht nötig.
<br><br>

<iframe width="560" height="315" src="https://www.youtube.com/embed/ljn_-YS4Zrw?si=iRfl_Wc7nZTUCi8M" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
