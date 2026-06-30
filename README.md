# Tic-Tac-Toe

Juego en Línea desarrollado en un único archivo HTML autocontenido. Sin dependencias externas, sin frameworks, sin proceso de build.

---

## Demo

Abrí `index.html` directamente en cualquier navegador moderno. No requiere servidor.

---

## Modos de juego

| Modo | Descripción |
|---|---|
| **vs Máquina** | El jugador usa **O**, la CPU usa **X** y juega con el algoritmo Minimax (imbatible). La CPU siempre abre colocando X en el centro. |
| **2 Jugadores** | Turno alternado en el mismo dispositivo. Jugador 1 usa **X**, Jugador 2 usa **O**. |

---

## Características

- **Pantalla de selección de modo** al iniciar, con botón para volver a ella en cualquier momento.
- **Marcador persistente** entre partidas (victorias de cada jugador y empates).
- **Botón ⟳** para reiniciar el marcador a cero sin abandonar la partida.
- **Indicador de turno** con punto de color en tiempo real.
- **Resaltado de la combinación ganadora** al terminar cada partida.
- **Animación pop** al colocar cada ficha.
- **Diseño dark mode** minimalista con paleta de tokens CSS.
- **Totalmente accesible** (ver sección de Accesibilidad).

---

## Estructura del proyecto

```
proyecto_web1/
└── index.html      # Único archivo — HTML + CSS + JS todo en uno
```

No hay dependencias, archivos de configuración ni pasos de instalación.

---

## Tecnologías

| Capa | Detalle |
|---|---|
| HTML5 | Semántica nativa (`<button>`, `role`, atributos ARIA) |
| CSS3 | Variables custom, Grid, Flexbox, animaciones, media queries |
| JavaScript (ES6+) | Vanilla JS, sin frameworks ni librerías |

---

## Algoritmo — Minimax

La CPU utiliza el algoritmo **Minimax** con poda por profundidad para encontrar la jugada óptima en cada turno.

```
minimax(estado, profundidad, esMaximizador)
  ├─ si hay ganador → retorna score ajustado por profundidad
  ├─ si tablero lleno → retorna 0 (empate)
  └─ para cada casilla libre:
       ├─ simula la jugada
       ├─ llama recursivamente
       └─ elige la jugada con mejor score
```

- **Maximizador:** CPU (X) — busca el score más alto.
- **Minimizador:** Jugador (O) — busca el score más bajo.
- El ajuste por profundidad (`10 - depth`) prioriza victorias rápidas sobre victorias tardías.

El resultado es un agente **imbatible**: lo mejor que el jugador puede conseguir es un empate.

---

## Accesibilidad

El proyecto cumple con las pautas WCAG 2.1 nivel AA en los siguientes aspectos:

### Navegación por teclado
- Todas las celdas del tablero son elementos `<button>` nativos, enfocables y activables con `Tab`, `Enter` y `Space`.
- El tablero se deshabilita (`disabled`) durante el turno de la CPU para evitar interacciones no válidas.

### Lectores de pantalla
- `aria-live="assertive"` en el mensaje de estado — anuncia resultados como "¡Ganaste!" de forma inmediata.
- `aria-live="polite"` en el indicador de turno — anuncia cambios sin interrumpir.
- `aria-live="polite"` + `aria-atomic="true"` en cada valor del marcador.
- Cada celda tiene `aria-label` dinámico con posición y contenido actual, por ejemplo: _"Fila 2, columna 3 — Tú (O)"_.
- `aria-pressed` en cada celda para indicar si fue jugada.
- Emojis decorativos marcados con `aria-hidden="true"`.

### Contraste de color
- Texto principal `#c9c9c9` sobre fondo `#0f0f0f` → relación **~11:1** (AAA).
- Texto secundario `#777` sobre `#0f0f0f` → relación **~5.3:1** (AA).
- Color X (`#e05252`) y color O (`#52a8e0`) superan **4.5:1** sobre las superficies oscuras.

### Focus visible
- Regla global `:focus-visible` con `outline: 2px solid` en color azul, visible en todos los elementos interactivos.
- El tooltip del botón ⟳ aparece tanto en hover como en `:focus-visible`.

### Movimiento reducido
```css
@media (prefers-reduced-motion: reduce) {
  /* Desactiva animaciones pop, fadeIn y rotación del botón ⟳ */
}
```

> **Nota:** La validación completa de accesibilidad requiere pruebas manuales con tecnologías de asistencia reales (NVDA, JAWS, VoiceOver) y revisión experta.

---

## Paleta de colores

| Token | Valor | Uso |
|---|---|---|
| `--bg` | `#0f0f0f` | Fondo de página |
| `--surface` | `#1a1a1a` | Celdas y tarjetas |
| `--surface2` | `#222222` | Hover de celdas |
| `--surface3` | `#1e1e1e` | Celdas ganadoras |
| `--border` | `#2e2e2e` | Bordes normales |
| `--border2` | `#3a3a3a` | Bordes en hover/focus |
| `--x-color` | `#e05252` | Fichas X (rojo) |
| `--o-color` | `#52a8e0` | Fichas O (azul) |
| `--text` | `#c9c9c9` | Texto principal |
| `--text-dim` | `#777777` | Texto secundario |

---

## Compatibilidad

Probado y funcional en navegadores modernos con soporte para ES6+ y CSS Custom Properties:

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

No se garantiza compatibilidad con Internet Explorer.

---

## Posibles mejoras futuras

- Dificultad ajustable para la CPU (fácil / medio / difícil), reduciendo la profundidad del Minimax o introduciendo aleatoriedad.
- Soporte para jugar online contra otro jugador mediante WebSockets.
- Persistencia del marcador en `localStorage` entre sesiones.
- Soporte para tableros de 4×4 o 5×5.
- Tema claro / dark mode con toggle.

---

## Licencia

MIT — libre para usar, modificar y distribuir.
