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
info: Wie bauen wir Prototypen in Figma systematisch auf, und wie setzen wir das mit dem Design System im Projekt ein?
assignments: |
  - [Advanced Prototyping](/mi-bachelor-screendesign/assignments/training-002-advanced-prototyping/)
material: |
  - [Figma: SD 2026 - Podcast Player - Advanced Prototyping (Teil 1)](https://www.figma.com/design/BQoZkTtpaeKOkojVgqguit/)
  - [Figma: SD 2026 - Cranach Design System - Advanced Prototyping (Teil 2)](https://www.figma.com/design/h7nkBrBtVxkpn48BkNqjH8/)
  - [Projektaufgabe 2026](https://th-koeln.github.io/mi-bachelor-screendesign-projekte/sd-2026/)
  - [Anleitungen: Agenten in VS Code mit KI:connect.nrw und Figma (Teil 3)](https://github.com/vschaefer/kiconnect-vscode-guides)

---

## Worum geht es?

In diesem Training befassen wir uns damit, wie man Prototypen in Figma systematisch aufbaut. Je komplexer die Screens werden und je mehr Elemente darin vorkommen, desto leichter geht in einem Figma-Projekt die Übersicht verloren. Noch deutlicher wird das, wenn viele Screens dazukommen und zu jedem Screen noch Varianten oder Anpassungen für andere Endgeräte.

Wir schauen uns deshalb die Funktionen in Figma an, mit denen Prototypen gut strukturiert und konsistent bleiben: Variablen, Text Styles, Komponenten mit Varianten, Auto Layout und Constraints.

Das Training besteht aus drei Teilen:

1. **Grundlagen:** Am Beispiel eines Podcast Players üben Sie die Techniken.
2. **Anwenden im Projekt:** Mit dem Design System für das Projekt bauen Sie drei Tablet-Screens für die Cranach-Installation.
3. **Ausblick:** In einer Live-Demo schauen wir uns gemeinsam an, wie ein KI-Agent aus Visual Studio Code heraus über MCP mit Figma arbeitet.

## Ablauf

|11:00|Teil 1|Grundlagen: Variablen, Text Styles, Komponenten, Auto Layout und Constraints am Podcast Player|
|12:45| |Mittagspause|
|13:15|Teil 2|Anwenden im Projekt: drei Tablet-Screens mit dem Cranach Design System|
|15:00| |Pause|
|15:10|Teil 3|Live-Demo: Figma über MCP aus Visual Studio Code steuern|
|15:40| |Hilfe beim Einrichten|
|16:00| |Ende|

## Teil 1: Grundlagen

Duplizieren Sie die Datei [SD 2026 - Podcast Player - Advanced Prototyping](https://www.figma.com/design/BQoZkTtpaeKOkojVgqguit/) in Ihren Workspace und arbeiten Sie im Frame **overview**. Dort legen Sie Variablen und Text Styles an, bauen Komponenten mit Varianten, räumen die Ebenen auf und bereiten den Screen mit Auto Layout und Constraints auf das Querformat vor. Wer früher fertig ist, kann als Bonus die Playlist mit den eigenen Komponenten nachbauen. Die einzelnen Übungen finden Sie im [Assignment](/mi-bachelor-screendesign/assignments/training-002-advanced-prototyping/).

## Teil 2: Anwenden im Projekt

Ab heute arbeiten Sie im Projekt mit dem Design System des Cranach Digital Archive. Für die Installation haben wir es vereinfacht und alles herausgenommen, was nur für die Website gebraucht wird. Duplizieren Sie die Datei [SD 2026 - Cranach Design System - Advanced Prototyping](https://www.figma.com/design/h7nkBrBtVxkpn48BkNqjH8/) in Ihren Workspace. Sie ist die Grundlage für Ihr Projekt und Sie können sie erweitern.

Auf der Seite **Übung Teil 2** finden Sie drei Wireframes für das Tablet (11 Zoll, Querformat, 1194 × 834): Werkauswahl, Werkansicht und Info-Overlay. Diese bauen Sie mit den Komponenten, Variablen und Text Styles des Design Systems nach. Wer noch Zeit hat, verbindet die Screens zu einem klickbaren Prototyp.

Die drei Screens dienen nur der Übung und geben kein Konzept vor. An eigenen Ideen und Layouts arbeiten Sie ab dem 18.12.

## Teil 3: Figma über MCP aus Visual Studio Code

In einer Live-Demo zeigen wir, wie ein KI-Agent in Visual Studio Code über den Figma-MCP-Server Figma-Dateien liest und bearbeitet. Wir nutzen dafür GitHub Copilot Chat im Agent-Modus mit einem Sprachmodell von KI:connect.nrw. Als Beispiel dienen die Screens aus Teil 2. Der Agent

- prüft einen Screen auf Benennung, Variablen und Komponenten,
- füllt die Werkauswahl mit Werken aus dem Projektdatensatz,
- verbindet die Screens zu einem klickbaren Prototyp.

Im Anschluss beantworten wir Fragen und helfen beim Einrichten. Wie Sie alles einrichten, steht Schritt für Schritt in den [Anleitungen](https://github.com/vschaefer/kiconnect-vscode-guides). Den API-Schlüssel für KI:connect.nrw erzeugen Sie selbst.

## Was muss ich mitbringen?
- eigener Rechner mit Figma
- sicherer Umgang in Figma
- für Teil 3 (optional): Visual Studio Code und ein API-Schlüssel von KI:connect.nrw

## Figma-Fertigkeiten
{% comment %}Gepflegt mit dem Claude-Code-Skill /figma-fertigkeiten, siehe README.md{% endcomment %}

Hier stehen nur die Figma-Fertigkeiten, die neu dazukommen. Alles andere kennen Sie bereits aus den vorherigen Veranstaltungen.

- **Variables anlegen:** Farben, Zahlen und Schriftwerte legen Sie als Variablen in einer Collection an und verknüpfen sie mit Ebenen und Text Styles. Wenn Sie später einen Wert ändern, passt sich der Podcast Player überall an.
  [Figma-Hilfe](https://help.figma.com/hc/de/articles/15339657135383-Leitfaden-zu-Variablen-in-Figma) · [Video](https://www.youtube.com/watch?v=1ONxxlJnvdM)
- **Variants:** Mit Variants fassen Sie verschiedene Zustände einer Komponente in einem Component Set zusammen, zum Beispiel Play und Pause. In der Instanz wechseln Sie den Zustand rechts in der Seitenleiste.
  [Figma-Hilfe (englisch)](https://help.figma.com/hc/en-us/articles/360056440594-Create-and-use-variants) · [Video](https://www.youtube.com/watch?v=y29Xwt9dET0)
- **Component Properties:** Über Properties für Text, Sichtbarkeit und Instance Swap lassen sich Instanzen anpassen, ohne dass Sie für jede Abwandlung eine eigene Komponente brauchen. Titel oder Icon ändern Sie direkt in der Seitenleiste.
  [Figma-Hilfe](https://help.figma.com/hc/de/articles/5579474826519-Komponenteneigenschaften-untersuchen) · [Video](https://www.youtube.com/watch?v=iIq8FLt1hUY)
- **Constraints:** Constraints legen fest, wie sich eine Ebene verhält, wenn ihr Frame breiter oder schmaler wird, ob sie also am Rand bleibt oder mitwächst. Das brauchen Sie, wenn Sie aus dem Hochformat-Screen die Querformat-Version machen.
  [Figma-Hilfe (englisch)](https://help.figma.com/hc/en-us/articles/360039957734-Apply-constraints-to-define-how-layers-resize) · [Video](https://www.youtube.com/watch?v=JZyUE5dY1Wk)
- **Mit einer Bibliothek arbeiten:** In Teil 2 setzen Sie Screens aus den fertigen Komponenten und Variablen eines Design Systems zusammen, statt alles selbst zu zeichnen. Instanzen holen Sie aus dem Assets-Panel, Variablen und Text Styles wählen Sie in der Seitenleiste aus.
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

Im Video „Advanced Prototyping mit Figma“ geht es um die Grundlagen aus Teil 1: Variablen, Text Styles, Komponenten und Auto Layout. Damit können Sie die Themen vor oder nach dem Training in Ruhe nachvollziehen.
<br><br>

<iframe width="560" height="315" src="https://www.youtube.com/embed/A_bdqGcjuBo" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

Im zweiten Video wird Schritt für Schritt ein Stundenplan-Layout aufgebaut, mit einer Colorcode-Komponente samt Varianten, Textfeldern mit Auto Layout und einer Veranstaltungsliste. Zum Schluss werden die Elemente mit dem Plugin [Google Sheets Sync](https://www.figma.com/community/plugin/735770583268406934/google-sheets-sync) automatisch mit Inhalten aus einer Tabelle in Google Sheets befüllt.
<br><br>

<iframe width="560" height="315" src="https://www.youtube.com/embed/ljn_-YS4Zrw?si=iRfl_Wc7nZTUCi8M" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
