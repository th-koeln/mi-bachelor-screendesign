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
info: Wie bauen wir Prototypen in Figma systematisch auf, und wie setzen wir das im Projekt ein?
assignments: |
  - [Advanced Prototyping](/mi-bachelor-screendesign/assignments/training-002-advanced-prototyping/)
material: |
  - [Figma: SD 2026 - Podcast Player - Advanced Prototyping (Teil 1)](https://www.figma.com/design/BQoZkTtpaeKOkojVgqguit/)
  - [Figma: SD 2026 - Cranach Design System - Advanced Prototyping (Teil 2)](https://www.figma.com/design/h7nkBrBtVxkpn48BkNqjH8/)
  - [Projektaufgabe 2026](https://th-koeln.github.io/mi-bachelor-screendesign-projekte/sd-2026/)
  - [Anleitungen: Agenten in VS Code mit KI:connect.nrw und Figma (Teil 3)](https://github.com/vschaefer/kiconnect-vscode-guides)

---

## Worum geht es?

In diesem Training befassen wir uns mit dem systematischen Aufbau von Prototypen in Figma. Je mehr Screens und Elemente ein Projekt hat, desto leichter geht die Übersicht verloren. Das gilt erst recht, wenn zu jedem Screen noch Varianten oder Versionen für andere Formate dazukommen. Wir schauen uns deshalb Variablen, Text Styles, Komponenten und Auto Layout an und setzen sie direkt ein.

Das Training besteht aus drei Teilen. Im ersten Teil bauen Sie einen Podcast Player sauber neu auf. Im zweiten Teil gestalten Sie mit dem Design System für das Projekt drei Tablet-Screens der Cranach-Installation. Zum Abschluss zeigen wir in einer Live-Demo, wie ein KI-Agent in Visual Studio Code über MCP mit Figma arbeitet.

<iframe width="560" height="315" src="https://www.youtube.com/embed/A_bdqGcjuBo" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## Ablauf

|11:00|Teil 1|Podcast Player: Variablen, Text Styles, Komponenten, Auto Layout und Constraints|
|12:45| |Mittagspause|
|13:15|Teil 2|Drei Tablet-Screens mit dem Cranach Design System|
|15:00| |Pause|
|15:10|Teil 3|Live-Demo: Figma über MCP aus Visual Studio Code|
|15:40| |Fragen und Unterstützung beim Einrichten|
|16:00| |Ende|

## Teil 1: Podcast Player

Duplizieren Sie die Datei [SD 2026 - Podcast Player - Advanced Prototyping](https://www.figma.com/design/BQoZkTtpaeKOkojVgqguit/) in Ihren Workspace. Sie bearbeiten den Frame **overview**: Sie legen Variablen und Text Styles an, bauen Komponenten mit Varianten, benennen und sortieren die Ebenen und bringen den Screen mit Auto Layout und Constraints ins Querformat. Wenn Sie früher fertig sind, können Sie als Bonus die Playlist mit Ihren Komponenten nachbauen. Die einzelnen Übungen finden Sie im [Assignment](/mi-bachelor-screendesign/assignments/training-002-advanced-prototyping/).

## Teil 2: Tablet-Screens mit dem Cranach Design System

Heute bekommen Sie das Design System für das Projekt. Es basiert auf dem Design System des Cranach Digital Archive. Wir haben es für die Installation vereinfacht und Elemente, die nur für eine Website gebraucht werden, herausgenommen. Duplizieren Sie die Datei [SD 2026 - Cranach Design System - Advanced Prototyping](https://www.figma.com/design/h7nkBrBtVxkpn48BkNqjH8/) in Ihren Workspace. Mit dieser Datei arbeiten Sie im Projekt weiter und können sie dort auch erweitern.

Auf der Seite **Übung Teil 2** finden Sie drei Wireframes für das Tablet (11 Zoll, Querformat, 1194 × 834): Werkauswahl, Werkansicht und Info-Overlay. Bauen Sie diese Screens mit den Komponenten, Variablen und Text Styles aus dem Design System nach. Wenn noch Zeit bleibt, verbinden Sie die Screens zu einem klickbaren Prototyp.

Die Wireframes sind nur für diese Übung gedacht und kein Vorschlag für Ihr Konzept. Mit eigenen Ideen und Layouts beginnen wir am 18.12.

## Teil 3: Figma über MCP aus Visual Studio Code

Zum Abschluss zeigen wir live, wie ein KI-Agent in Visual Studio Code Figma-Dateien liest und bearbeitet. Wir nutzen dafür GitHub Copilot Chat im Agent-Modus mit einem Sprachmodell von KI:connect.nrw und den Figma-MCP-Server. Als Beispiel dienen die Screens aus Teil 2. Der Agent prüft einen Screen auf Benennung, Variablen und Komponenten, füllt die Werkauswahl mit Werken aus dem Projektdatensatz und verbindet die Screens zu einem klickbaren Prototyp.

Im Anschluss beantworten wir Fragen und helfen beim Einrichten. Wie die Einrichtung funktioniert, steht in den [Anleitungen](https://github.com/vschaefer/kiconnect-vscode-guides). Den API-Schlüssel erzeugen Sie selbst bei KI:connect.nrw.

## Was muss ich mitbringen?
- eigener Rechner mit Figma
- sicherer Umgang in Figma
- für Teil 3, wenn Sie mitmachen wollen: Visual Studio Code und einen API-Schlüssel von KI:connect.nrw

## Figma-Fertigkeiten
{% comment %}Gepflegt mit dem Claude-Code-Skill /figma-fertigkeiten, siehe README.md{% endcomment %}

Hier stehen nur die Figma-Fertigkeiten, die neu dazukommen. Alles andere kennen Sie bereits aus den vorherigen Veranstaltungen.

- **Variables anlegen:** Farben, Zahlen und Schriftwerte legen Sie als Variablen in einer Collection an und verknüpfen sie mit Ihren Ebenen und Text Styles. Ändern Sie später einen Wert, ändert sich der ganze Podcast Player mit.
  [Figma-Hilfe](https://help.figma.com/hc/de/articles/15339657135383-Leitfaden-zu-Variablen-in-Figma) · [Video](https://www.youtube.com/watch?v=1ONxxlJnvdM)
- **Variants:** Mit Variants packen Sie verschiedene Zustände einer Komponente in ein Component Set, etwa Play und Pause. In der Instanz schalten Sie dann rechts in der Seitenleiste zwischen den Zuständen um.
  [Figma-Hilfe (englisch)](https://help.figma.com/hc/en-us/articles/360056440594-Create-and-use-variants) · [Video](https://www.youtube.com/watch?v=y29Xwt9dET0)
- **Component Properties:** Mit Properties für Text, Sichtbarkeit und Instance Swap passen Sie Instanzen an, ohne für jede Abwandlung eine neue Komponente zu bauen. Titel oder Icon ändern Sie dann direkt in der Seitenleiste.
  [Figma-Hilfe](https://help.figma.com/hc/de/articles/5579474826519-Komponenteneigenschaften-untersuchen) · [Video](https://www.youtube.com/watch?v=iIq8FLt1hUY)
- **Constraints:** Constraints bestimmen, was mit einer Ebene passiert, wenn ihr Frame breiter oder schmaler wird: ob sie am Rand bleibt oder mitwächst. Das brauchen Sie, um aus dem Hochformat-Screen die Querformat-Version zu machen.
  [Figma-Hilfe (englisch)](https://help.figma.com/hc/en-us/articles/360039957734-Apply-constraints-to-define-how-layers-resize) · [Video](https://www.youtube.com/watch?v=JZyUE5dY1Wk)
- **Mit einer Bibliothek arbeiten:** In Teil 2 setzen Sie Ihre Screens aus den Komponenten und Variablen eines vorhandenen Design Systems zusammen. Instanzen ziehen Sie aus dem Assets-Panel, Variablen und Text Styles wählen Sie in der Seitenleiste aus.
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

In diesem Video wird Schritt für Schritt ein Stundenplan-Layout in Figma aufgebaut, mit einer Colorcode-Komponente mit Varianten, Textfeldern mit Auto Layout und einer Veranstaltungsliste. Den letzten Abschnitt zu Google Sheets brauchen Sie für dieses Training nicht.
<br><br>

<iframe width="560" height="315" src="https://www.youtube.com/embed/ljn_-YS4Zrw?si=iRfl_Wc7nZTUCi8M" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
