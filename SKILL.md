---
name: image-to-html-symbol
description: Use when Codex needs to turn a reference image or existing symbol HTML into HTML/SVG symbol work, especially when matching an existing style, rebuilding a branched diagram, preserving exact geometry, or exporting SVGs.
---

# Image To Html Symbol

## Overview

Use this skill to turn a reference image into a compact HTML symbol or panel that matches a nearby exemplar, or to take an existing symbol HTML file and export it to SVG without changing its geometry. Infer geometry from the source, preserve the visible visual language from the target style, and keep the output self-contained.

## Workflow

1. Identify the source asset before drawing anything: reference image, existing HTML symbol file, or both, plus the style exemplar.
2. Treat the source asset as the authority for geometry and topology.
3. Treat the exemplar as the authority for style tokens, color system, typography, panel chrome, and UI language.
4. If the source is an existing HTML symbol file, read it first and preserve its rendered geometry, stroke sizes, spacing, and framing instead of redrawing it from scratch.
5. Build a geometry map before coding: trunk path, takeoff origin, takeoff height, symbol centers, node inventory, node heights, dashed versus solid segments, terminal positions, and relative x/y offsets.
6. Write a tiny anchor table for branched diagrams before coding. Include at minimum: trunk entry, branch takeoff, each breaker box, each node/terminal, and the generator connection target.
7. Preserve the source silhouette unless the user explicitly asks for balancing, centering, or restyling.
8. Keep the result self-contained with inline CSS and, when precision matters, inline SVG.
9. Prefer one SVG for contiguous symbol runs that must stay aligned under zoom instead of stacking separate divs or line elements.
10. For HTML-to-SVG work, you can consider it as two steps to create final version SVG:
    - create an SVG that matches the original HTML presentation
    - keep this new SVG creation's identical geometry and styling but with a transparent background, remove only the background or panel fill/chrome the user wants omitted; keep the same viewBox, line placement, glow, stroke widths, and overall scale.
11. Re-render and compare against the reference until the topology, proportions, and stroke treatment match.

## Output Rules

- Keep the HTML dependency-free unless the exemplar already uses a library and the request requires parity.
- For HTML-to-SVG conversions, prefer native SVG over `foreignObject` wrappers unless the user explicitly asks for a wrapper export.
- For HTML-to-SVG conversions, emit an SVG with a transparent-background unless the user asks otherwise.
- Keep the transparent SVG geometrically identical to original symbol. Remove only background-bearing shapes, not symbol geometry.
- Do not invent new UI chrome that is not present in the reference image.
- Do not guess unreadable labels. Keep the structure and call out ambiguity instead of hallucinating text.
- Keep classes and styles small, local, and easy to edit.
- Preserve the requested look and feel without changing the source geometry unless the user asks for that change.
- Do not "improve" a single-line diagram by rebalancing, enlarging, or regularizing it when the reference already defines the layout.
- Do not snap a branched schematic onto a cleaner card grid, symmetric column layout, or centered composition if the source is offset.
- Do not move a branch takeoff to the nearest box center; anchor it to the same trunk segment as the source.
- Do not merge or mirror lower nodes into paired columns if the source has distinct node heights or a dashed middle drop.
- Do not retarget a generator connection to a visually convenient column; trace it to the exact source node/column.

## Geometry Checks

- Confirm the main trunk follows the source path and only stays on-axis when the source does.
- Confirm branch takeoffs leave the trunk at the same height and from the same trunk segment as the reference.
- For vertically mirrored symbols, confirm the intended mirrored runs are symmetric at the raw-coordinate level; when the source calls for equal top/bottom stems or equivalent mirrored segments, verify those lengths are actually equal in the code.
- For vertically mirrored symbols, confirm attachment relationships mirror too: stem-to-circle, stem-to-coil, or stem-to-body gaps/touches must match on both sides, not just the raw segment lengths.
- Confirm every node/terminal in the source is counted and recreated with the same count and height tiers.
- Confirm lower node count, lower node heights, and lower column spacing match the source exactly.
- Confirm dashed and solid columns remain in the same columns as the source and do not get swapped, merged, or mirrored.
- Confirm the generator connection lands on the same lower node or column as the source, not the nearest neat endpoint.
- Confirm label boxes stay at the source size and do not get normalized to a new card grid.
- Confirm terminal circles, dashed drops, and generator symbols keep the source spacing and scale.

## Branched Trace

Before coding a branched single-line diagram, write down:
- trunk path
- takeoff origin
- takeoff height
- symbol centers
- node count
- node heights
- dashed versus solid segments
- generator connection target

If any of those disagree with the source image, follow the source image, not the cleaner-looking layout.
If the source has asymmetric lower structure, preserve that asymmetry instead of normalizing it.

## Repo Patterns

Treat the repo's symbol files as the local style guide. `v7` shows the older Tailwind-based variant, while `v8` is the cleaner self-contained HTML/CSS direction. For zoom-stable electrical runs, prefer inline SVG and a shared coordinate system over stacked boxes and div lines. When the user asks for `v7` look and feel, keep that styling, but do not let it override the source geometry.

## Verification

Compare the final render against the reference image and the exemplar. Verify both style parity and geometry parity.

Check these before considering the result complete:
- trunk path matches the source
- branch takeoffs match the source heights
- branch takeoff origin matches the source trunk segment
- for vertically mirrored symbols, raw mirrored segment lengths match where the source is symmetric
- for vertically mirrored symbols, mirrored attachment or gap relationships also match; equal lengths alone are not enough
- lower node count and column order match the source
- node inventory and node height tiers match the source
- dashed versus solid columns match the source
- generator connection target matches the source
- stroke consistency matches the exemplar
- do not call a vertically mirrored symbol ready until both the raw-coordinate symmetry check and the rendered symmetry check have been performed
- for HTML-to-SVG exports, the final SVG matches the source HTML framing and geometry
- for HTML-to-SVG exports, the final SVG keeps the same structure and symbol geometry as the original HTML symbol
- for HTML-to-SVG exports, the final SVG has a transparent background
