# Institute for Peripatetic Studies

*Collegium Itinerantium — Solvitur Ambulando*

The Institute for Peripatetic Studies advances **Peripatetics**: the interdisciplinary study of place through movement. Drawing on geography, ecology, history, culture, observation, cartography, and conversation, it treats walking as a method of inquiry into landscapes and the worlds they contain.

---

## About the Project

A small, mostly static website for a deliberately fictional academic institution devoted to wandering, observation, and place-based inquiry.

The site includes institutional pages, academic notices, field notes, formal documents, and a handful of interactive curiosities. Its visual language draws on antique university prospectuses, naturalist field journals, historical cartography, and old scholarly publications.

The Institute is fictional. Its intellectual interests are not.

**Website:** [johbry17.github.io/Institute-for-Peripatetic-Studies](https://johbry17.github.io/Institute-for-Peripatetic-Studies/)

---

## Project Structure

```text
.
├── index.html
├── about.html
├── academic-affairs.html
├── excursion-generator.html
├── diploma-generator.html
├── field-card.html
│
├── field-notes/
│   ├── index.html
│   └── epistemology-of-unnecessary-detour.html
│
├── documents/
│   ├── charter.html
│   ├── dps-conferral.html
│   ├── dps-diploma.html
│   ├── institutional-archive.html
│   ├── notice-of-continuity.html
│   ├── office-of-peripatetic-standards.html
│   ├── position-on-detours.html
│   └── regulations-field-observations.html
│
├── assets/
│   ├── css/
│   │   └── main.css
│   ├── js/
│   │   └── generator.js   # Diploma PDF generation
│   └── images/            # Deployed images, banners, and ornaments
│
├── design-source/         # Original image assets, experiments, and design ideas
│
├── README.md
├── LICENSE.md
└── LICENSE-CODE.md
```

`assets/images/` contains the images actually referenced by the website. `design/` holds source artwork, unused variations, and other design materials that are not necessarily deployed.

---

## Local Development

This is a plain static website. There is no build step, package manager, or application server.

Clone the repository:

```bash
git clone https://github.com/johbry17/Institute-for-Peripatetic-Studies.git
cd Institute-for-Peripatetic-Studies
```

Open `index.html` directly in a browser, or run a simple local server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

The site loads Cinzel, EB Garamond, and Great Vibes from [Google Fonts](https://fonts.google.com/), so an internet connection is needed for the intended typography.

---

## Deployment

The site is hosted on GitHub Pages from the repository root.

- Branch: `main`
- Folder: `/` (root)
- URL: https://johbry17.github.io/Institute-for-Peripatetic-Studies/

Changes pushed to `main` are deployed through GitHub Pages. No build pipeline or additional configuration is required.

---

## Documents and PDF Export

Several institutional documents include print styles and a **Print / Save as PDF** control.

To create a PDF:

1. Open the document in Chrome or Edge.
2. Select **Print / Save as PDF**, or use the browser's print command.
3. Choose **Save as PDF**.
4. Save the document.

The diploma generator also supports printing both the diploma and its accompanying letter of conferral.

The D.P.S. diploma includes an **Export as PNG** option. It uses [html2canvas](https://html2canvas.hertzen.com/) via CDN to render the diploma as a high-resolution image. Allow fonts and images to load before exporting.

---

## Visual Identity

The site's visual style is inspired by historical academic and naturalist publications.

| Element | Treatment |
|---|---|
| Primary colors | Forest green, antique gold, parchment, charcoal |
| Display typography | Cinzel / Cinzel Decorative |
| Body typography | EB Garamond |
| Accent typography | Great Vibes |
| Imagery | Engraved landscapes, botanical plates, antique maps, scholarly still lifes |
| Decorative elements | Institutional seal, botanical ornaments, compass roses, engraved rules |

---

## License

Original written content, documentation, and visual materials are licensed under [CC BY 4.0](LICENSE.md).

Source code is licensed separately under the [MIT License](LICENSE-CODE.md).

Third-party materials remain subject to their respective licenses and terms.

---

*An independent creative project. All distinctions conferred by the Institute are self-created, self-conferred, and entirely non-accredited.*

Bryan Johns, December 2026  
[bryan.johns@informedwanderer.com](mailto:bryan.johns@informedwanderer.com) | [LinkedIn](https://www.linkedin.com/in/b-johns/) | [GitHub](https://github.com/johbry17) | [Portfolio](https://informedwanderer.com)  
— Fluent in Data. Fluent in Human.