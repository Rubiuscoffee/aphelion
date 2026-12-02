# Aphelion

[English](./README.md) | **Español**

> **WIP / Experimental** — Proyecto open source en desarrollo temprano.

Software moderno y rápido en **Rust** para astrometría, detección de asteroides y fotometría astronómica, diseñado con un motor científico desacoplado de la interfaz gráfica (**GPUI**).

## Arquitectura (Cargo Workspace)

- `crates/aphelion-core`: Motor científico sin dependencias de UI (lectura FITS, *stretch* dinámico, WCS/astrometría, detección de movimiento, reportes MPC/ADES).
- `crates/aphelion-cli`: Interfaz de línea de comandos para pruebas, automatización y benchmarks.
- `crates/aphelion-ui`: Interfaz gráfica nativa en GPUI (consume `aphelion-core`).

## Hoja de ruta

Consulta [ROADMAP.es.md](./ROADMAP.es.md) ([English](./ROADMAP.md)) para ver el plan por fases (Flujo A → Flujo B).
