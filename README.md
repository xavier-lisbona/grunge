# Grunge Network

Static GitHub Pages example.

## Structure
- `index.html` — interface
- `css/style.css` — styles
- `js/app.js` — application logic
- `data/people.json` — people
- `data/bands.json` — bands and their cities of origin
- `data/cities.json` — cities
- `data/memberships.json` — person-to-band relationships
- `data/band-relations.json` — sourced direct links between bands, such as shared shows, tours, compilations, or recording credits
- `data/record-labels.json` — record labels
- `data/producers.json` — credited music producers
- `data/albums.json` — album-to-band, album-to-label, and album-to-producer relationships, with years and sources

The example uses HTML, CSS, and JavaScript; it needs no backend. Force Graph 1.52.1 is loaded from jsDelivr. The graph uses a force-directed canvas layout with wheel zoom, background panning, draggable nodes, and clickable node selection. Record-label links and producer links each have a separate, disabled-by-default toggle; producers use burgundy nodes and links.

## Data criteria

`current` indicates that a person remains in the lineup, while `former` indicates they left it. The interface displays former members in gray italics. Member information uses the cited Wikipedia articles. Album producer credits use Wikipedia or AllMusic credit pages; Goldcard uses the AllMusic source requested for that band. Record-label links are derived from album records in the optional graph layer.

## Project specifications

This repository follows a lightweight spec-driven workflow. Read these root-level documents before changing product behavior or graph data:

- `SPEC.md` — product requirements and acceptance criteria
- `DESIGN.md` — technical architecture, data model, and interaction design
- `TASKS.md` — delivered scope and follow-up work
