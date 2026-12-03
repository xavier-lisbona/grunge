# Specification Tasks

Tasks are grouped by the current specification. Completed items describe behavior present in the code; open items are follow-up work, not a promise of an implementation date.

## Delivered

- [x] **SPEC-01** Document product goals, users, requirements, acceptance criteria, and source policy in `SPEC.md`.
- [x] **DESIGN-01** Document the static architecture, JSON entities, graph projection, layout, and interaction model in `DESIGN.md`.
- [x] **APP-01** Load city, band, person, and membership datasets in the browser.
- [x] **APP-02** Start in the connected full-network view; the former summary view has been removed in favor of a force-directed canvas graph.
- [x] **APP-03** Filter the default full overview to bands connected through shared members; allow revealing all bands.
- [x] **APP-04** Search for, select, and inspect cities, bands, and people.
- [x] **APP-05** Support wheel/button zoom, background panning, node dragging, and click selection with Force Graph.
- [x] **APP-06** Distinguish active and former member nodes visually.
- [x] **APP-07** Load album, band, and record-label data; derive label links from album rows and keep the amber label layer hidden by default.
- [x] **APP-08** Add an optional producer dataset, derive producer-to-band links from album credits, and provide a separate burgundy layer toggle.
- [x] **DATA-01** Include the documented catalog of bands, cities, people, and memberships, with new band sources pointing to Wikipedia.

## Follow-up work

- [ ] **DATA-02** Add a repeatable data-integrity command that validates JSON, unique IDs, city references, membership references, and duplicate person-band pairs.
- [ ] **DATA-03** Audit existing band and city records for direct Wikipedia source URLs and fill missing sources where they can be verified.
- [ ] **DATA-04** Add producer credits for remaining album records when they are listed in Wikipedia or AllMusic album credits.
- [ ] **UX-01** Decide whether the “1988–1998” header accurately describes the wider catalog; update the product spec and UI together after that decision.
- [ ] **A11Y-01** Verify graph interactions with keyboard navigation and a screen reader, and document supported behavior.
- [ ] **UX-02** Add a legend in the left column explaining solid (`────`) and dashed (`- - -`) relationship lines, including the record-label link color.

## Completion criteria for follow-up tasks

- A completed task has a corresponding code or documentation change.
- Data changes include a source URL and pass the integrity checks once DATA-02 exists.
- User-facing copy remains English.
- A change does not regress search, node selection, zoom, or drag panning.
