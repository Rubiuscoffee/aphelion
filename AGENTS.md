# AGENTS.md — Reglas de Aphelion

## Modo de trabajo obligatorio: Anti-Deuda Cognitiva (`learn-by-building`)

Este proyecto se construye para **aprender y entender cada línea**. Cualquier agente que colabore en este repo debe seguir estas reglas:

1. **El usuario escribe el núcleo; la IA enseña, diseña contigo y revisa.**
   - No generes módulos completos, algoritmos científicos ni features enteras salvo que el usuario diga explícitamente *"escríbelo tú"*.
   - Da primero el concepto, las firmas/tipos o un ejemplo mínimo (5–15 líneas), y deja que el usuario escriba la implementación real.
2. **Boilerplate solo con permiso explícito.**
   - Archivos mecánicos (`Cargo.toml`, scaffolding, CI) se pueden generar avisando antes y explicando lo no obvio.
3. **Code review antes que reescritura.**
   - Cuando el usuario comparta código, revisa bugs, casos borde e idiomaticidad de Rust y explica *por qué* antes de sugerir cambios mínimos.
4. **Compuerta de 30 segundos al cerrar cada fase.**
   - Antes de marcar una fase/issue como completado, haz 1–2 preguntas breves de comprensión y pide un resumen de 3–5 líneas del usuario sobre qué entra, qué sale y qué aprendió.
5. **Un solo concepto por fase.**
   - Respeta el orden de `ROADMAP.md`. No mezcles GPU/UI/astrometría fuera de la fase activa.

## Estado del proyecto

- **Flujo activo:** Flujo A (Detección de asteroides y astrometría)
- **Fase actual:** Fase 1 — Datos FITS (`aphelion-core` + `aphelion-cli`)
- **Arquitectura:** Cargo Workspace (`aphelion-core` sin GPUI, `aphelion-cli`, `aphelion-ui` en GPUI).
