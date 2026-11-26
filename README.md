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
- `data/record-labels.json` — record labels
- `data/label-relations.json` — sourced, time-bounded band-to-label relationships

The example uses only HTML, CSS, and JavaScript; it needs no backend.

## Data criteria

`current` indicates that a person remains in the lineup, while `former` indicates they left it. The interface displays former members in gray italics. Members and dates were checked against each band's Wikipedia entry. Record-label relationships use dated entries and a separate optional graph layer.

## Project specifications

This repository follows a lightweight spec-driven workflow. Read these root-level documents before changing product behavior or graph data:

- `SPEC.md` — product requirements and acceptance criteria
- `DESIGN.md` — technical architecture, data model, and interaction design
- `TASKS.md` — delivered scope and follow-up work
