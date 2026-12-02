# Aphelion

**English** | [Español](./README.es.md)

> **WIP / Experimental** — Early-stage open-source project.

Modern, high-performance **Rust** software for astrometry, asteroid detection, and astronomical photometry, designed with a UI-agnostic scientific engine and a native **GPUI** frontend.

## Architecture (Cargo Workspace)

- `crates/aphelion-core`: UI-agnostic scientific engine (FITS loading, dynamic stretch, WCS/astrometry, moving-object detection, MPC/ADES export).
- `crates/aphelion-cli`: Command-line interface for testing, automation, and benchmarks.
- `crates/aphelion-ui`: Native GPUI desktop interface (consumes `aphelion-core`).

## Roadmap

See [ROADMAP.md](./ROADMAP.md) ([Español](./ROADMAP.es.md)) for the phased plan (Workflow A → Workflow B).
