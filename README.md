# Reference Architecture for Hybrid Multi-Agent Systems in German Public Administration

Web-based visualization of the reference architecture designed in the master thesis
*Designing a Hybrid Multi-Agent Architecture for German Public Administration*.

**Live version:** https://angi6.github.io/reference-architecture-visualization/

**Repository:** https://github.com/Angi6/reference-architecture-visualization

The thesis contains the complete description of the reference architecture in Chapter 5 and its appendices.
The web page presents the same description for interactive exploration. The thesis remains complete without it.

## Content

The page is organized in four chapters.

| Chapter | Content |
|---|---|
| 1 Introduction | Purpose, scope and process families, classification, stakeholders and the steps from the reference architecture to a derived system |
| 2 Reference Architecture | Overview of the layers and components, agent anatomy and archetypes, orchestration and interaction, control plane, data and semantics |
| 3 Design process | Derivation from system requirements through meta-requirements and design principles to architecture decisions, traceability tree and coverage matrix |
| 4 Glossary | The central terms with the same wording as the glossary in the thesis appendix |

Selecting an element opens its full record with the design principles, architecture decisions and components that relate to it.

## Structure

```
index.html              Page markup and rendering logic
assets/js/ra-data.js    All content of the page
assets/css/ra.css       Layout and components
assets/css/design-tokens.css  Colors, type scale and spacing
assets/fonts/           Ubuntu font files
assets/logos/           Logos used in the header
```

Content lives in `assets/js/ra-data.js` only. `index.html` renders it and contains no content of its own.
The glossary block between the markers `GLOSSARY:BEGIN` and `GLOSSARY:END` is generated from the glossary of the thesis and is not edited by hand.

## Run locally

The page is static and loads no external resources. Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

and open http://localhost:8000.

## Version

Version 1, December 2026. It is the first published version, and the thesis refers to it.
