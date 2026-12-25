# made4edu – Entwicklungsdokumentation

Die Website ist eine Single Page Application (SPA), die vollständig in einer HTML-Datei liegt. HTML, CSS, JavaScript, Inhalte und das Logo sind eingebettet. Es werden keine externen Bibliotheken benötigt.

## 1. Aufbau der Datei

| Bereich | Aufgabe |
|---|---|
| `<style>` | Layout, Farben, Light/Dark Mode, responsive Darstellung |
| `<header>`, `<nav>`, `<footer>` | Navigation und gemeinsame Seitenelemente |
| `#view` | Container, in den der Router die aktuelle Unterseite rendert |
| `#logo-template` | Eingebettetes Original-Logo |
| `SITE` | Zentrale Website-Einstellungen |
| `PROJECTS` | Projekte und Projekt-Unterseiten |
| `ARTICLES` | Wissensartikel |
| `PAGES` | Weitere allgemeine Unterseiten |
| `render()` | Zentrale Routing- und Rendering-Funktion |

Die Inhalte lassen sich im JavaScript-Teil ändern, ohne das Design anfassen zu müssen.

## 2. Routing

Der Router nutzt das URL-Fragment (Hash). Es werden keine separaten HTML-Dateien oder Server-Rewrites benötigt.

| Route | Inhalt |
|---|---|
| `#/` | Startseite |
| `#/projekte` | Projektübersicht |
| `#/projekte/apps` | made4edu Apps |
| `#/projekte/blattkomma-desktop` | Blattkomma Desktop |
| `#/wissen` | Wissensübersicht |
| `#/wissen/modulare-arithmetik` | Beispielartikel |
| `#/wissen/binaerzahlen` | Beispielartikel |
| `#/ueber` | Über made4edu |

Neue Projekte und Artikel erhalten automatisch eine eigene Route anhand ihres Slugs. Der Browser-Zurück-Button funktioniert durch die Hash-Navigation.

## 3. Ein Projekt hinzufügen

Ein neues Objekt in das Array `PROJECTS` einfügen:

```javascript
{
    slug: "mein-projekt",
    title: "Mein Projekt",
    category: "Unterrichtsmaterial",
    icon: "document",
    description: "Eine kurze Beschreibung für die Projektübersicht.",
    sections: [
        {
            title: "Über das Projekt",
            paragraphs: [
                "Hier steht die erste Beschreibung.",
                "Weitere Informationen findest du unter [Wissen](#/wissen)."
            ],
            items: [
                "Funktion A",
                "Funktion B"
            ]
        },
        {
            title: "Weitere Informationen",
            markdown: "Ein **formatierter** Absatz."
        }
    ],
    link: {
        label: "Projekt öffnen",
        url: "https://example.org/"
    },
    links: [
        { label: "Verwandte Artikel", url: "#/wissen" }
    ]
}
```

- `slug`: eindeutig, kleingeschrieben, ohne Leerzeichen; verwende z. B. `mein-projekt`.
- `icon`: `browser`, `document` oder ein beliebiger anderer Wert (dann wird der Anfangsbuchstabe des Titels verwendet).
- `sections`, `link` und `links` sind optional.
- `link` ist der Hauptbutton für ein externes HTTP(S)-Ziel. Für weitere bzw. interne Links nutze `links` oder Markdown.

Das Projekt erscheint automatisch auf der Startseite und unter `#/projekte`. Die Detailseite lautet `#/projekte/mein-projekt`.

## 4. Einen Wissensartikel hinzufügen

Ein neues Objekt in `ARTICLES` anlegen:

```javascript
{
    slug: "lineare-funktionen",
    title: "Lineare Funktionen",
    subject: "Mathematik",
    topic: "Funktionen",
    description: "Eine Einführung in lineare Funktionen.",
    markdown: `
## Definition

Eine lineare Funktion lässt sich in der Form f(x) = mx + b schreiben.

## Beispiel

- m = 2
- b = 3

[Weitere Artikel](#/wissen)
`,
    links: [
        { label: "Projekte", url: "#/projekte" }
    ]
}
```

Die URL lautet `#/wissen/lineare-funktionen`. Neue Fächer entstehen automatisch durch einen neuen Wert in `subject`, beispielsweise `"Physik"`. Artikel desselben Fachs werden in der Wissensübersicht gruppiert. Die Startseite zeigt bis zu vier Einträge aus dem Array in der dort festgelegten Reihenfolge.

## 5. Allgemeine Unterseiten

Das Objekt `PAGES` um einen Eintrag erweitern:

```javascript
"/kontakt": {
    title: "Kontakt",
    lead: "So erreichst du made4edu.",
    sections: [
        {
            title: "Kontaktmöglichkeiten",
            markdown: "[E-Mail schreiben](mailto:kontakt@example.org)"
        }
    ]
}
```

Zum Verlinken in der Navigation oder im Footer:

```html
<a href="#/kontakt" data-route="/kontakt">Kontakt</a>
```

Mit `data-route` wird der Link automatisch als aktiv markiert, wenn die betreffende Route geöffnet ist. Optional können allgemeine Seiten wie Projekte direkt ein `markdown`-Feld und ein `links`-Array enthalten.

## 6. Markdown und Links

Unterstützt werden Absätze, Überschriften, Listen, Tabellen, Zitate, Fett/Kursiv, Inline-Code und Codeblöcke.

```markdown
## Ein Abschnitt

**Fett** und *kursiv*.

[Interner Link](#/wissen/lineare-funktionen)
[Externer Link](https://app.made4edu.com/)
[E-Mail](mailto:kontakt@example.org)
```

Der integrierte Parser ist bewusst klein und implementiert nicht den gesamten Markdown-Standard. HTML wird als Text dargestellt. Links müssen ohne unkodierte Leerzeichen geschrieben werden.

**Wichtig bei JavaScript-Template-Literalen:** Backticks in Markdown-Codeblöcken und Inline-Code müssen mit einem Backslash maskiert werden, damit der JavaScript-String nicht vorzeitig endet. Gleiches gilt für eine wörtliche Sequenz aus Dollarzeichen und öffnender geschweifter Klammer.

Alternativ kannst du Inhalte als `paragraphs`, `items` oder als separate `links`-Objekte eintragen.

## 7. Datenschutz und Impressum

Das sind normale Links, keine internen SPA-Seiten. Setze im Objekt `SITE` deine tatsächlichen Ziel-URLs:

```javascript
const SITE = {
    legalLinks: {
        privacy: "/datenschutz/",
        imprint: "/impressum/"
    }
};
```

Auch vollständige externe URLs sind möglich. Die angezeigten Standardpfade sind zunächst Annahmen; die Zielseiten müssen von dir separat bereitgestellt werden.

## 8. Design und Veröffentlichung

- Die CSS-Variablen in `:root` steuern das Farbschema und die maximale Seitenbreite.
- Im Block `@media (prefers-color-scheme: dark)` werden die Dark-Mode-Farben festgelegt.
- Projekt- und Artikelkarten nutzen ein responsives Grid und füllen die verfügbare Breite; ein einzelner Eintrag nimmt die ganze Zeile ein.
- Die Seiteninhalte selbst nutzen ebenfalls die gesamte Breite des zentralen Containers.
- Die Navigation wird mobil als Menü dargestellt.

Zum lokalen Testen kannst du die HTML-Datei direkt im Browser öffnen oder im Ordner der Datei einen lokalen Webserver starten:

```bash
python3 -m http.server 8080
```

Öffne anschließend `http://localhost:8080/made4edu.html`. Für GitHub Pages die Datei als `index.html` in den vorgesehenen Veröffentlichungsordner legen.

### JavaScript deaktiviert

Die Seite benötigt JavaScript für Navigation und Inhalte. Bei deaktiviertem JavaScript wird ausschließlich eine Hinweisseite angezeigt. Das ist keine Zugriffskontrolle: Der HTML-Quelltext bleibt grundsätzlich abrufbar.

### Checkliste nach Änderungen

- Alle Slugs eindeutig?
- Neue Route direkt aufrufbar und Browser-Zurück-Button funktionsfähig?
- Links und externe Zieladressen korrekt?
- Darstellung auf Smartphone und Desktop getestet?
- Light und Dark Mode kontrolliert?
- Datenschutz- und Impressumslinks erreichbar?
