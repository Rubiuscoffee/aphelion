# Roadmap — Aphelion

[English](./ROADMAP.md) | **Español**

**Fase actual:** Fase 1 (Datos FITS)

## Flujo A — Detección de asteroides y astrometría (v1)

Objetivo: completar de principio a fin el flujo de campañas de detección de asteroides (estilo Astrometrica / IASC) sobre lotes FITS reales, sin crashes de memoria y con precisión validada.

### Fase 1 — Datos FITS (`aphelion-core` + `aphelion-cli`)
- Elegir e integrar un crate FITS en Rust (`fits-well` o `fitsio-pure`).
- Leer un archivo FITS real e imprimir cabeceras clave (`NAXIS1`, `NAXIS2`, `BITPIX`, `DATE-OBS`, `EXPTIME`).
- Calcular estadísticas básicas de píxeles (`min`, `max`, mediana, MAD / desviación robusta).

### Fase 2 — Estiramiento dinámico y primer visor (`aphelion-core` + `aphelion-ui`)
- Implementar *stretch* (`u16`/`f32` → `RGBA8`, escala lineal + *asinh*/STF) en `aphelion-core`.
- **Spike GPUI (5 días):** abrir 1 FITS real en `aphelion-ui` con slider de contraste/brillo en tiempo real.
- Validar rendimiento en macOS/Windows/Linux.

### Fase 3 — Visor multi-frame y *blinking* (`aphelion-ui`)
- Cargar lotes de 4+ imágenes FITS en memoria sin fugas ni OOM.
- Implementar zoom, pan y *blinking* fluido a velocidad configurable.
- Alinear frames para inspección visual limpia.

### Fase 4 — Astrometría y coordenadas WCS (`aphelion-core`)
- Integrar *plate solving* delegando a ASTAP (backend intercambiable).
- Convertir coordenadas de píxel `(x, y)` a coordenadas celestes `(RA, Dec)` usando WCS.
- Validar precisión astrométrica contra un reporte conocido de Astrometrica.

### Fase 5 — Detección de movimiento y reporte MPC/ADES (`aphelion-core` + `aphelion-ui`)
- Detectar fuentes estelares y candidatos en movimiento lineal entre frames.
- Permitir verificación visual (*blinking* sobre cada candidato) para filtrar falsos positivos.
- Exportar reporte válido en formato **MPC / ADES**.

---

## Futuro — Flujo B (v2+)
- Fotometría diferencial automatizada multinoche y curvas de luz (formato **ALCDEF**).
- *Synthetic tracking* acelerado en GPU (`wgpu`).
