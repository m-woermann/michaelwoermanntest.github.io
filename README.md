# Ausstellungswebsite

## Ordnerstruktur

```
exhibition/
├── index.html       ← Alles in einer Datei: CSS, Artikel, Loader
├── README.md
└── assets/
    ├── images/      ← Bilder hier ablegen (.jpg, .png, .webp)
    └── videos/      ← Videos hier ablegen (.mp4, .webm)
```

## Öffnen
Einfach `index.html` per Doppelklick im Browser öffnen — kein Server nötig.

---

## Neuen Artikel hinzufügen

In `index.html` im `ARTICLES`-Array ein neues Objekt eintragen
(das auskommentierte Beispiel am Ende des Arrays als Vorlage nutzen):

```js
{
  id:    'mein-projekt',   // Anker-ID
  title: 'Mein Projekt',  // Anzeigename im Header
  render: () => `

    <div style="
      --article-bg:     #ffffff;
      --article-accent: #c8a96e;
    ">
      <div class="article-content">

        <p class="block-kicker">Kategorie · Jahr</p>
        <h2 class="block-headline">Titel</h2>
        <p class="block-intro">Einleitungstext</p>
        <p class="block-text">Fließtext</p>

      </div>
    </div>

  `
},
```

---

## Design pro Artikel anpassen

Jeder Artikel hat einen `style`-Block mit CSS-Variablen:

```js
--article-bg:           #ffffff;   /* Hintergrund             */
--article-text:         #1a1a18;   /* Textfarbe               */
--article-accent:       #c8a96e;   /* Akzent (Kicker, Zitat)  */
--article-muted:        #888880;   /* Captions, Metadaten     */
--article-heading-font: 'Playfair Display', serif;
--article-body-font:    'DM Sans', sans-serif;
```

---

## Block-Typen

| Klasse | Beschreibung |
|---|---|
| `block-kicker` | Kleiner Text über dem Titel |
| `block-headline` | Großer Artikeltitel |
| `block-intro` | Einleitungstext (größer) |
| `block-text` | Normaler Absatz |
| `block-quote` | Hervorgehobenes Zitat |
| `block-divider` | Trennlinie |
| `block-caption` | Bild- / Videounterschrift |
| `block-image-full` | Bild — Rand-zu-Rand |
| `block-image-wide` | Bild — breiter als Textspalte |
| `block-image-text` | Bild — in der Textspalte |
| `block-video-full` | Video — volle Breite |
| `block-video-inline` | Video — in der Textspalte |
| `block-columns` | Zwei-Spalten-Layout |
| `article-hero` | Hero-Bild ganz oben im Artikel |
