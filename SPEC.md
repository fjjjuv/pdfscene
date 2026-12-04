# SCENE — PDF Scene Graph Format

**Version 1.0 — © 2026 fjjjuv — Apache License 2.0**

## 1. Abstract

SCENE defines a portable **structural view of a PDF page**: semantic
elements (titles, paragraphs, list items, images, tables, drawings)
with stable content-derived identifiers, bounding boxes, reading
order and column layout. It is the substrate on which PDFSP patches
operate, DTP certificates attest mutations, and PDFAD manifests index
documents.

A PDF file is a drawing program; SCENE is the document it draws.

## 2. Producing and consuming

An engine produces a SCENE document per page
(`export_scene(page)`). Consumers are agents, differ tools,
validators and converters — they must not assume internal knowledge
of the producing engine beyond this specification.

The canonical machine-readable schema is
[`scene.schema.json`](scene.schema.json) (JSON Schema 2020-12).

## 3. Coordinate system

Coordinates are PDF-space points unless the producer declares
otherwise: `bbox = [x0, y0, x1, y1]` with `x0 ≤ x1`, `y0 ≤ y1`.
Producers MUST document their axis orientation in `coordinate_space`
(`"y-down"` for screen-convention engines, `"y-up"` for native PDF
engines). Deltas between two scenes MUST be computed within one
coordinate space.

## 4. Document structure

```json
{
  "page": 0,
  "width": 595.0,
  "height": 842.0,
  "coordinate_space": "y-down",
  "body_size": 11.0,
  "columns": [{"index": 0, "bbox": [0, 0, 297, 0]},
              {"index": 1, "bbox": [297, 0, 595, 0]}],
  "elements": [ ... ],
  "tables":   [ ... ],
  "drawings": [ ... ]
}
```

| field | type | meaning |
|---|---|---|
| `page` | int | 0-based page index |
| `width`/`height` | number | page box in pt |
| `coordinate_space` | string | `"y-down"` \| `"y-up"` (default `"y-down"`) |
| `body_size` | number | dominant body text size (pt) — roles are relative to it |
| `columns` | array? | detected text columns (empty/omitted = single column) |
| `elements` | array | semantic blocks in document order |
| `tables` | array | detected tables |
| `drawings` | array | vector drawing regions |

## 5. Elements

```json
{
  "id": "e2f8",
  "type": "para",
  "bbox": [56.7, 120.4, 540.1, 134.9],
  "column": 0,
  "lines": [
    {"id": "e2f8.0", "text": "Hello world", "bbox": [...],
     "origin": [56.7, 131.2], "size": 11.0, "font": "Helvetica",
     "flags": 0, "color": "#1a1a1a"}
  ],
  "text": "Hello world"
}
```

| field | type | meaning |
|---|---|---|
| `id` | string | stable content-derived id (§6) |
| `type` | enum | `title` \| `para` \| `list_item` \| `image` \| `draw` |
| `bbox` | array[4] | element bounding box |
| `column` | int? | column index when `columns` non-empty |
| `lines` | array | text lines (absent on `image`/`draw`) |
| `text` | string | joined line text |

Line fields: `id` (sub-id), `text`, `bbox`, `origin` (baseline
point), `size` (dominant span size), `font` (resource name),
`flags` (font flags bitmask), `color` (`#rrggbb`).

Role assignment (`type`) is producer-defined; the reference
implementation uses: `title` = size > 1.25×`body_size` heading-like,
`list_item` = bullet/numbering prefix, `para` otherwise.

## 6. Identifiers

`id` values are **content-derived**, format
`e<base36(hash(page | style-signature | text))>` truncated to 4+
chars. They are stable across re-analysis of identical content and
change when the element's content or position changes — they are
*not* database keys. Producers MUST document their derivation.

Sub-identifiers (`e2f8.0` for lines, table cells) address inside an
element.

## 7. Tables

```json
{
  "id": "e91a",
  "bbox": [50, 200, 545, 420],
  "rows": [["Region", "Total"], ["North", "12.5"]],
  "cells": [[[50,200,300,215], [300,200,545,215]], ...]
}
```

- `rows` — cell texts, row-major; `null` = cell covered by a span
- `cells` — per-cell bboxes (row-major, `null` for spanned cells);
  enables direct addressing `table[i].cells[r][c]`

## 8. Drawings

`{"id", "bbox"}` — a vector drawing region (paths merged by
producer). Detailed path data is out of scope for v1.0.

## 9. Reading order

`elements` is emitted in document order. Consumers wanting reading
order sort by `column` then `bbox[1]` (top edge) then `bbox[0]`.

## 10. Conformance

A producer is SCENE-conformant if its output validates against
`scene.schema.json` and honors §3 (declared coordinate space) and §6
(documented id derivation). Optional keys may be omitted, not nulled.
