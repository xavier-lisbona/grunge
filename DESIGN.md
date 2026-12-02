# Technical Design: Grunge Network

**Status:** Describes the current implementation  
**Last updated:** 2026-12-02

## 1. System shape

The app is a static client-side site. `index.html` loads its stylesheet, app logic, eight JSON datasets, and the pinned Force Graph 1.52.1 browser build from jsDelivr. The browser builds the graph and renders it to a canvas using a d3-force simulation. GitHub Pages can serve the project without a backend or compilation step.

```text
index.html
  ├── css/style.css
  ├── js/app.js ── fetches ── data/{people,bands,cities,memberships,record-labels,producers,albums,band-relations}.json
  └── Force Graph canvas + sidebar controls
```

## 2. Data model

The JSON files are the source of truth. The graph itself is derived in the browser.

### City (`data/cities.json`)

```json
{"id":"seattle","name":"Seattle","country":"United States"}
```

A city is a band's recorded city of origin. Some records may include a `source` URL.

### Band (`data/bands.json`)

```json
{"id":"pearl-jam","name":"Pearl Jam","city":"seattle","from":1990,"to":null}
```

`city` references a city ID. `from` and `to` describe the overall span. `to: null` means ongoing. `periods` represents a discontinuous timeline. A direct Wikipedia URL belongs in `source` for new or updated records.

### Person and membership (`data/people.json`, `data/memberships.json`)

```json
{"person":"eddie-vedder","band":"pearl-jam","from":1990,"to":null,"status":"current","role":"vocals"}
```

A membership joins one reusable person node to one band. `status` is `current` or `former`; `role` is presentation text. The same person can have memberships in multiple bands, which connects those bands in the overview.

### Band relations (`data/band-relations.json`)

Each record links two bands through a documented connection such as a shared bill, tour, compilation, or recording credit. `type`, `description`, `year`, and `source` document why the edge exists.

### Record labels and albums (`data/record-labels.json`, `data/albums.json`)

```json
{"id":"nirvana-in-utero","title":"In Utero","year":1993,"band":"nirvana","label":"dgc-records","producers":["steve-albini"],"source":"https://en.wikipedia.org/wiki/In_Utero"}
```

An album record links one release to one band and label. Its `producers` array references IDs in `data/producers.json`. The graph derives one edge per distinct band-label and band-producer pair. Album records preserve changes in label and producer credits across a band's career.

### Producer (`data/producers.json`)

```json
{"id":"steve-albini","name":"Steve Albini","source":"https://en.wikipedia.org/wiki/Steve_Albini"}
```

Producer records provide reusable, sourced nodes. Album pages are the source for each band-album-producer relationship.

### Integrity rules

- IDs are unique within each entity file.
- Every band's `city`, membership's `person` and `band`, and album's `band`, `label`, and producer IDs resolve to existing IDs.
- A person-band pair appears at most once; represent timeline nuance in that record.
- Different albums represent label changes through a band's career.
- Dates use four-digit years; `null` represents an ongoing relationship.

## 3. View construction

There is one primary graph view; the former summary/full-view switch has been removed. With no selected node, the overview combines shared-member connections and documented band relations. Bands without those connections are filtered out unless **Show all bands** is enabled. The overview includes each visible band's members and city.

Selecting a city shows its bands. Selecting a band shows its city, members, and directly related bands. Selecting a person shows their bands and associated cities. Selecting a label shows every band represented in its album records. Selecting a producer shows credited bands and albums. The label and producer layers have separate toggles and independently add their nodes and album-derived links to the current projection; both are off initially.

## 4. Force layout and canvas rendering

The pinned Force Graph browser library lays out the current graph with d3-force and draws it on a canvas. Node types have distinct fills and outlines; labels are drawn in the canvas. Current members receive a brighter outline and former members are subdued. Record-label links are amber and dashed, producer nodes and links are burgundy, and documented band relations use a separate dashed style.

Force charge, link distance, and link strength vary by relation and node type. Nodes can be dragged to adjust their position. Saved positions are kept in memory while switching projections during the current page session.

## 5. Interaction state

State in `js/app.js` includes loaded datasets, selected node, all-bands, record-label and producer toggles, and the latest node positions. It resets on page reload.

- The Force Graph canvas handles mouse-wheel zoom, background pan, and node dragging.
- Toolbar controls zoom in, zoom out, or fit the graph.
- Clicking a node selects it; the search result buttons use the same selection path.
- A keyboard-accessible selector lists visible nodes for selection. Escape clears a graph selection.

## 6. Error handling and security

Core data fetch or JSON parse failures are shown in the details panel. Optional record-label data can fail without disabling the main graph. Names and detail strings are assigned with `textContent` or canvas text methods. Do not insert dataset content through `innerHTML`.

## 7. Deployment and maintenance

The repository can be hosted as static files. There is no package manager or build command. Force Graph is loaded from a version-pinned jsDelivr URL. After changing JavaScript or CSS, update the query-string asset version in `index.html` to avoid stale browser caches. Validate JSON syntax and all foreign-key references when changing datasets.

## 8. Current constraints

- The graph depends on the external jsDelivr CDN to load Force Graph.
- Large graphs can still become dense; overview filtering and zoom/pan are the primary navigation aids.
- Search and graph filters do not persist across reloads.
- The data schema supports sources, but older dataset entries may not yet include an inline `source` field.
