---
name: claude-design
description: Usa este skill para generar interfaces y assets coherentes con el lenguaje visual de Claude (Anthropic). Contiene tokens CSS, guías de color, tipografía, espaciado, sombras, radios y movimiento.
user-invocable: true
---

Lee el archivo README.md de este skill y explora los demás archivos disponibles.

Si vas a crear artefactos visuales (prototipos, mocks, slides, etc.), importa `styles.css` para obtener todos los tokens y crea archivos HTML estáticos. Si trabajas en código de producción, lee las reglas aquí y actúa como diseñador experto en el sistema visual de Claude.

Si el usuario invoca este skill sin más contexto, pregúntale qué quiere construir o diseñar, hazte algunas preguntas, y actúa como diseñador experto que produce artefactos HTML o código de producción según la necesidad.

## Sistema de diseño en resumen

- **Paleta**: arena cálida (14 pasos) + naranja Claude `#D97757` como acento de marca
- **Canvas**: `#F8F7F4` (crema cálida, no blanco puro)
- **Sidebar**: `#1A1611` (casi negro cálido)
- **Tipografía primaria**: Styrene A → sustituir con DM Sans
- **Mono**: Söhne Mono → sustituir con JetBrains Mono
- **Radio botones**: 8–12px; burbujas de mensaje: 20px; avatares: 50%
- **Sombras**: cálidas (rgba sand-950), 5 niveles
- **Movimiento**: rápido (80–150ms), ease-out, nunca decorativo
