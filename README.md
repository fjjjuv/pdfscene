# SCENE — PDF Scene Graph

**Portable structural view of a PDF page.** Semantic elements —
titles, paragraphs, list items, images, tables, drawings — with
stable content-derived identifiers, bounding boxes, reading order
and column layout. JSON, not draw calls.

- **Spec:** [SPEC.md](SPEC.md) — version 1.0 (Stable)
- **Schema:** [scene.schema.json](scene.schema.json) — JSON Schema 2020-12
- **License:** [Apache-2.0](LICENSE) — implementations are free, including commercial
- **Author:** [fjjjuv](https://github.com/fjjjuv)

## Why

A PDF file is a drawing program; SCENE is the document it draws.
Consumers — agents, diff tools, validators, converters — get a
semantic view without reverse-engineering content streams:

- **elements** carry roles (`title`, `para`, `list_item`), joined
  text, dominant style and bounding boxes;
- **tables** expose `rows` (cell texts) and `cells` (per-cell bboxes)
  for direct addressing (`table[0].row[1].cell[2]`);
- **ids** are content-derived (`e<base36>`): stable across
  re-analysis, changed by any real mutation — the substrate of
  semantic diffs and certificates;
- **columns** and `body_size` make layout explicit instead of
  re-detected per consumer.

## Related specifications

| Spec | Repo | Relation |
|---|---|---|
| PDFSP — PDF Scene Patch | [fjjjuv/pdfsp](https://github.com/fjjjuv/pdfsp) | Addresses the nodes SCENE exposes (`e*` ids, `table[i].cell` paths) |
| DTP — Document Transaction Protocol | [fjjjuv/pdfdtp](https://github.com/fjjjuv/pdfdtp) | Certificates hash SCENE nodes (`scene_hashes` Merkle roots) |
| PDFAD — PDF Agent Descriptor | [fjjjuv/pdfad](https://github.com/fjjjuv/pdfad) | `doc_id` = hash of per-page SCENE roots; `elements_index` counts SCENE nodes |

**Compatibility:** SCENE/1.0 is the graph vocabulary consumed by
PDFSP/1.0, hashed by DTP/1.0 and indexed by PDFAD/1.0.

## Example

See [`examples/report-page0.scene.json`](examples/report-page0.scene.json)
— a real exported page scene, and [`examples/min.scene.json`](examples/min.scene.json)
for the minimal conformant document.

Reference implementation: **[pdfbadger](https://github.com/fjjjuv/pdfbadger)**
(`Engine.export_scene(page)`).
