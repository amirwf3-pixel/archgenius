# ArchGenius

**Deterministic, offline-first architectural planning and CAD generation.**

ArchGenius is an experimental engineering software project for generating structured residential floor-plan candidates from parametric site and building inputs. Its core is written in TypeScript and is designed to keep geometry, validation, and CAD export independent of the user interface.

> **Branch and release status:** `main` still contains the earlier MVP snapshot. The published [`v1.2.0` release tag](https://github.com/amirwf3-pixel/archgenius/releases/tag/v1.2.0) is on a separate history line and is an ancestor of the expanded implementation in [draft PR #1](https://github.com/amirwf3-pixel/archgenius/pull/1); it is not reachable from `main`. The PR adds later work but currently conflicts with `main` and is not ready to merge. The latest observed CI run on the PR head passed. Do not treat the PR as merged or the `main` branch as containing the tagged release.

## What is implemented

The current MVP targets rectangular sites and small residential buildings. It includes:

- A typed project and building model.
- 2D geometry primitives and spatial operations.
- Basic space programming and room-adjacency inputs.
- Deterministic, slice-based layout generation for rectangular rooms.
- Wall, door, window, stair, and parking geometry for the supported scope.
- Geometric validation and structured findings.
- ASCII DXF generation with architectural layers.
- A React-based interface for parameter entry, plan preview, and DXF export.
- Unit and integration test infrastructure.

The core is intended to be deterministic: a fixed input and seed should produce reproducible geometry and export output.

## Architecture

The repository is an npm-workspaces monorepo:

| Package | Responsibility |
| --- | --- |
| `packages/core` | Domain model, geometry, layout generation, validation, and DXF export |
| `packages/web` | React/Vite user interface over the core |
 
The intended pipeline is:

`Project input → constraints → space program → layout generation → validation → DXF export`

The core is kept separate from the UI so its calculations and geometry can be tested independently.

## Current boundaries

The current MVP has important limits:

- Rectangular site and rectangular-room assumptions dominate the first implementation.
- Regulation support is an abstraction with a stub/limited pack; it must not be interpreted as verified compliance with Iranian national or municipal regulations.
- Multiple-candidate optimization, comprehensive regulation packs, irregular sites, and advanced building typologies remain roadmap work.
- DXF output is a generated drafting artifact, not a permit-ready or construction-approved architectural package.
- No BIM/IFC or 3D modelling is claimed.

See [ARCHITECTURE.md](ARCHITECTURE.md), [DECISIONS.md](DECISIONS.md), and [ROADMAP.md](ROADMAP.md) for the technical design and implementation status.

## Requirements

- Node.js 20 or newer
- npm

## Getting started

```bash
git clone https://github.com/amirwf3-pixel/archgenius.git
cd archgenius
npm install
npm run build
npm test
npm run typecheck
```

To start the web workspace:

```bash
npm run dev
```

Available scripts and workspace details are defined in the root [package.json](package.json). Run the checks before treating a change as verified.

## Engineering principles

1. **Deterministic by design** — reproducible inputs and outputs.
2. **Geometry before presentation** — the structured model is the source of truth; the UI is a consumer.
3. **Explicit validation** — hard errors, soft findings, and advisory review items should remain distinguishable.
4. **No invented compliance** — unverified regulatory requirements must remain explicitly unverified.
5. **Inspectable deliverables** — exported CAD should be traceable to the generated model.

## Roadmap

The next meaningful milestones are stronger candidate generation and scoring, verified regulation packs with source traceability, multi-floor consistency, richer architectural constraints, and professional drawing/report output.

The detailed checklist lives in [ROADMAP.md](ROADMAP.md).

## Source documents and rights

The repository also contains third-party regulatory/reference PDFs. They are source material, not original project code, and are not automatically covered by any future software license. Their copyright, permitted use, and redistribution terms must be assessed separately before republishing or bundling them in a release.

## License

No license file is currently declared in this repository. Unless and until a license is added, all rights are reserved by the repository owner; do not assume permission to reuse or redistribute the code.
