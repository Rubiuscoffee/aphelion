# Roadmap — Aphelion

**English** | [Español](./ROADMAP.es.md)

**Current phase:** Phase 1 (FITS Data)

## Workflow A — Asteroid Detection & Astrometry (v1)

Goal: deliver an end-to-end asteroid detection workflow (Astrometrica / IASC style) on real FITS sets, with zero memory crashes and validated astrometric accuracy.

### Phase 1 — FITS Data (`aphelion-core` + `aphelion-cli`)
- Select and integrate a Rust FITS crate (`fits-well` or `fitsio-pure`).
- Read a real FITS file and print key headers (`NAXIS1`, `NAXIS2`, `BITPIX`, `DATE-OBS`, `EXPTIME`).
- Compute basic pixel statistics (`min`, `max`, median, MAD / robust deviation).

### Phase 2 — Dynamic Stretch & First Viewer (`aphelion-core` + `aphelion-ui`)
- Implement dynamic stretch (`u16`/`f32` → `RGBA8`, linear + `asinh`/STF) in `aphelion-core`.
- **5-day GPUI spike:** open 1 real FITS image in `aphelion-ui` with real-time contrast/brightness sliders.
- Validate responsiveness across macOS, Windows, and Linux.

### Phase 3 — Multi-Frame Viewer & Blinking (`aphelion-ui`)
- Load 4+ FITS frames into memory without leaks or OOM errors.
- Implement smooth zoom, pan, and configurable-speed blinking.
- Align frames for clean visual inspection.

### Phase 4 — Astrometry & WCS Coordinates (`aphelion-core`)
- Integrate plate solving via ASTAP (swappable backend).
- Convert pixel coordinates `(x, y)` to celestial coordinates `(RA, Dec)` using WCS.
- Validate astrometric residuals against a known Astrometrica report.

### Phase 5 — Moving-Object Detection & MPC/ADES Export (`aphelion-core` + `aphelion-ui`)
- Detect stellar sources and linear-motion candidates across frames.
- Provide visual verification (blinking per candidate) to filter false positives.
- Export valid **MPC / ADES** reports.

---

## Future — Workflow B (v2+)
- Automated multi-night differential photometry and asteroid lightcurves (**ALCDEF**).
- GPU-accelerated synthetic tracking (`wgpu`).
