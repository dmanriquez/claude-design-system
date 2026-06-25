# Claude Design System

Sistema de diseño basado en los tokens CSS de la interfaz de **Claude** (Anthropic). Cubre la paleta cromática cálida, tipografía, espaciado, sombras, radios y movimiento — todo lo necesario para construir interfaces coherentes con el lenguaje visual de Claude.

---

## CONTENT FUNDAMENTALS

### Voz & tono
- **Idioma**: inglés por defecto; multilingüe sin preferencia de registro
- **Persona**: primera persona singular ("I") — Claude habla como una entidad, no una institución
- **Tono**: cálido, directo, sin jerga corporativa; ni demasiado casual ni excesivamente formal
- **Casing**: sentence case en toda la UI; nunca ALL CAPS salvo etiquetas micro (BETA, NEW)
- **Emoji**: raramente; solo cuando el contexto lo pide, nunca como adorno
- **Longitud**: respuestas calibradas al contexto — breves para saludos, profundas para análisis
- **Errores**: honestos, sin dramatismo; Claude reconoce incertidumbre sin disculparse en exceso

### Copy de ejemplo
- Placeholder del composer: *"How can I help you today?"*
- Título de hilo nuevo: *"New conversation"*
- Botón enviar: ícono flecha (sin texto)
- Sidebar section: *"Recents"* / *"Starred"*
- Empty state: *"Ask me anything"*

---

## VISUAL FOUNDATIONS

### Paleta cromática

**Arena (Sand)** — el esqueleto neutral de la UI. Tono cálido (ligeramente amarillo-anaranjado), nunca frío. La escala de 14 pasos va de `--sand-0` (#FFFFFF) hasta `--sand-1000` (#0D0B08).

**Naranja Claude** — `--brand` · `#D97757`. El cobre cálido que identifica a Claude: presente en el avatar, el logo, los CTAs principales, los focus rings. No es un naranja brillante — es orgánico, humano.

**Estado** — green/red/yellow/blue usados exclusivamente para feedback semántico (éxito, error, advertencia, info). Nunca decorativos.

### Fondos y superficies
- **Canvas principal**: `--bg-100` `#F8F7F4` — crema cálida, no blanco puro
- **Burbuja de usuario**: `--bg-200` `#EDE8DF` — ligeramente más oscura que el canvas
- **Sidebar**: `--bg-sidebar` `#1A1611` — casi negro con tinte cálido (nunca azul-negro)
- **Modales / paneles flotantes**: `--bg-000` blanco puro, elevado con sombra

### Tipografía
- **Primaria**: Styrene A (Klim Type Foundry) — geométrica con matices humanistas. *Sustituida por DM Sans en este sistema.*
- **Display/editorial**: momentos de énfasis (onboarding, títulos de features). *Sustituida por DM Serif Display.*
- **Mono**: Söhne Mono (Klim). *Sustituida por JetBrains Mono.*
- ⚠️ **Las tipografías propietarias requieren licencia de Klim Type Foundry.** Reemplaza los `@import` de Google Fonts con `@font-face` locales cuando dispongas de los archivos.

### Espaciado & layout
- Unidad base: **4px**
- Columna de mensajes: máx **680px** centrada (`--layout-max-prose`)
- Sidebar: **260px** fija (`--layout-sidebar-width`)
- Gap entre turnos de conversación: **24px** (`--message-gap`)
- Padding lateral del thread: **32px** (`--thread-padding-x`)

### Sombras
Todas son cálidas (rgba sand-950) — nunca azul-grises frías. Cinco niveles desde `--shadow-xs` (tooltip) hasta `--shadow-xl` (overlay de pantalla completa). El focus ring usa naranja con alpha (`--shadow-focus`).

### Radios de borde
Elemento más característico del sistema: **generoso redondeado en elementos interactivos**.
- Botones: `--radius-md` (8px) a `--radius-full` (pill)
- Burbujas de mensaje: `--radius-2xl` (20px)
- Composer / input area: `--radius-xl` (16px)
- Avatares: `--radius-full` (50%)
- Bloques de código: `--radius-md` (8px)

### Cards
- Background: `--bg-000` blanco
- Border-radius: `--radius-lg` (12px)
- Shadow: `--shadow-sm`
- Sin bordes de color lateral — el sistema usa sombra + radio, no borde-acento

### Hover & press
- Hover: cambio de `--bg-200` → `--bg-300` (sin opacidad, cambio de superficie)
- Press/active: `--bg-400`
- Botón primario hover: `--brand-hover` (#C4643F)
- Sidebar items: `--bg-sidebar-hover` (#2A251F)

### Animación y movimiento
- Filosofía: **rápido, funcional, nunca decorativo**
- Duración habitual: 80–150ms para micro-interacciones
- Entrance: fade-in + translateY(6px → 0) simultáneo
- Easing por defecto: `ease-out` (cubic-bezier(0,0,0.2,1))
- El botón de enviar tiene un sutil spring (`--ease-bounce`)
- Sin bounces en chrome de navegación — solo en acciones afirmativas del usuario

### Iconografía
- Íconos de trazo fino (1.5–2px stroke) — estilo Lucide / Heroicons outline
- Tamaños: 16px (sm), 20px (md), 24px (lg) — tokens en `--icon-*`
- Color: hereda del texto del contexto, nunca hard-coded
- El avatar de Claude es el único elemento con color de marca sólido

### Imágenes
- Fotografía cálida, no saturada; grain sutil aceptable
- Sin ilustraciones de trazo en la UI principal
- Miniaturas de adjuntos: cuadradas, `--radius-sm`

---

## TOKENS

| Archivo | Contenido |
|---|---|
| `tokens/colors.css` | Primitivos sand + orange + estado; aliases semánticos |
| `tokens/typography.css` | Familias, escala de tamaños, pesos, leading, tracking |
| `tokens/spacing.css` | Escala base-4 + semantic layout + icon/avatar sizes |
| `tokens/shadows.css` | 5 niveles de elevación + focus ring |
| `tokens/radii.css` | 9 valores + aliases semánticos por componente |
| `tokens/motion.css` | Duraciones, easings, transition shorthands |
| `tokens/fonts.css` | @import Google Fonts (sustitutas) |

---

## FILE INDEX

```
claude-design-system/
├── styles.css               Punto de entrada — importa todos los tokens
├── readme.md                Este archivo
├── SKILL.md                 Definición de skill para agentes
│
├── tokens/
│   ├── colors.css           Paleta + aliases semánticos
│   ├── typography.css       Fuentes, tamaños, pesos, leading
│   ├── spacing.css          Escala 4px + layout semántico
│   ├── shadows.css          Elevación + focus ring
│   ├── radii.css            Border radius + aliases
│   ├── motion.css           Duración, easing, transitions
│   └── fonts.css            @import Google Fonts (sustitutas)
│
└── guidelines/
    ├── colors-brand.card.html      Escala de naranja Claude
    ├── colors-sand.card.html       Escala de arena neutral
    ├── colors-surfaces.card.html   Tokens de superficie semánticos
    ├── colors-text.card.html       Jerarquía de texto
    ├── colors-status.card.html     Estados semánticos
    ├── type-scale.card.html        Escala tipográfica completa
    ├── type-families.card.html     Sans · Display · Mono
    ├── type-weights.card.html      Pesos + tracking
    ├── spacing-scale.card.html     Escala de espaciado visual
    ├── spacing-layout.card.html    Contenedores semánticos
    ├── shadows.card.html           5 niveles de sombra
    ├── radii.card.html             9 valores de radio
    └── motion.card.html            Duraciones + easings
```

---

## NOTAS Y CAVEATS

- **Tipografía**: Styrene A y Söhne Mono son fuentes propietarias de Klim Type Foundry. Este sistema usa DM Sans y JetBrains Mono como sustitutos de Google Fonts. El espaciado y las métricas de línea pueden diferir levemente.
- **Tokens exactos de producción**: los valores aquí son reconstruidos desde la observación de la interfaz de Claude; pueden diferir en algunos decimales de los tokens internos de Anthropic.
- **Componentes**: este sistema cubre exclusivamente la capa de fundamentos (tokens). Los componentes React de la UI de Claude no se incluyen.
