# Premium Dark-Tech Landing — Plantilla de Patrones de Diseño

Sistema de patrones reverse-engineered, agnóstico de contenido — reutilizable para cualquier landing premium de venta/producto.

---

## 1. Dirección de arte — prompt base

> "Landing dark-tech premium. Fondo navy/carbón casi negro, un acento frío de acción (lima o similar alto-contraste) y un acento cálido de prestigio/escasez (dorado/ámbar), más un acento azul-frío para datos/información neutra. Tipografía display geométrica black-weight con tracking negativo en titulares; mono uppercase tracking amplio en eyebrows/etiquetas técnicas. Un motivo visual ilustrado (SVG a mano) usado como metáfora recurrente de progreso/transformación, repetido en el hero y en puntos clave del recorrido. Cada sección larga tiene su propio movimiento de scroll — no reveals genéricos de fade. Alta densidad de detalle pero retícula estricta y mucho negative space entre bloques."

### Paleta (tokens genéricos)
```
--bg-1 / --bg-2 / --bg-3     3 profundidades de navy/carbón (del más claro al más oscuro)
--fg-1 / --fg-2 / --fg-3     texto casi blanco → gris frío
--border-1 / --border-2      hairline sutil sobre fondo oscuro
--border-focus                color de foco de marca
--accent / --accent-hover    acento de acción (CTA) — alto contraste, saturado
--link                        acento informativo neutro (azul-frío)
acento-prestigio              dorado/ámbar — escasez, autoridad, cumbre/logro
acento-urgencia               naranja — badges, countdown, urgencia
--sh-glow-*                  sombras de glow (40px blur) en el color del acento correspondiente
```
**Regla de uso:** cada acento tiene un rol fijo y no se mezclan arbitrariamente — acción vs. prestigio/escasez vs. dato neutro. Máximo 3 acentos sobre base navy.

### Tipografía
- Display/UI: fuente geométrica en pesos black/extrabold/semibold, tracking negativo en titulares grandes.
- Mono: eyebrows y etiquetas técnicas, siempre uppercase, tracking amplio.
- Acento script/serif opcional: para una cita o firma destacada puntual — nunca para cuerpo de texto.

### Motion language
- Reveals por sección activados por atributos de scroll (no transición CSS simple genérica).
- Micro-loops en `@keyframes`: partículas ascendiendo con fade, brillo pulsante, glow de botón pulsante, anillos/halos pulsantes, bounce en indicadores de "ver más" o CTAs secundarios.
- **Draw-on-scroll**: paths SVG con `pathLength="1"` + `stroke-dashoffset` animado al scroll — para rutas, curvas de comparación, diagramas de proceso.
- **Typewriter CSS puro**: `clip-path:inset()` + `animation-timing-function:steps(n,end)` segmentado — simula tecleo sin JS, útil para frases rotativas.
- **Marquee infinito**: contenido duplicado al 200%, `translateY`/`translateX` en loop lineal, velocidades distintas por columna/fila para evitar sincronía mecánica — útil para testimonios, logos, prueba social.
- **Órbita**: elementos rotando en círculo a velocidades y direcciones opuestas — útil para mapas de proceso o constelaciones de beneficios.
- Respetar siempre `prefers-reduced-motion: reduce` desactivando loops decorativos.

---

## 2. Anatomía de secciones (esqueleto reutilizable)

| Rol de sección | Patrón de diseño |
|---|---|
| Nav | Sticky, blur de fondo translúcido, wordmark con gradiente de marca recortado en texto, lane de anclas con scroll horizontal propio en mobile |
| Hero | Split copy / escena ilustrada interactiva (parallax por mouse), badges de prueba social, doble CTA (primario + secundario de texto), video player con poster custom animado |
| Problema / tensión del mercado | Scrollytelling: contenedor sticky + curvas SVG que se dibujan al scroll mostrando divergencia de dos caminos; big numbers con contador y tooltip de fuente |
| Segmentación de audiencia | Selector tipo tarjeta-radio con estado seleccionado (check + glow), contenido condicional completo según segmento elegido |
| Propuesta de valor | Blobs radiales decorativos duales (uno por acento), badge pill, línea de énfasis con border-left de color |
| Detalle de beneficio/capacidad | Grid de tarjetas glass uniformes con bullet de color por categoría |
| Proceso / jornada | Mapa interactivo con órbitas rotando, botones con bounce al click, foco accesible en color de prestigio |
| Contenido / currículo | Grid o acordeón de módulos, blobs cruzados de dos acentos |
| Ecosistema / herramientas | Diagrama full-bleed con halo radial y pulsos tipo radar |
| Transición narrativa | Gradiente vertical de 3 paradas de color + blobs opuestos — puente entre bloques de alta densidad |
| Bonos / extras | Layout orbital o carrusel, panel de descripción con scrollbar custom en color de prestigio |
| Prueba social | Fondo plano sin efectos — respiro visual deliberado tras tramos densos |
| Oferta / pricing | Fondo con gradiente radial sutil, precio ancla + precio final, countdown/urgencia en acento cálido |

**Patrón recurrente:** alternar secciones de alta densidad (blobs, SVG, motion) con secciones planas de "respiro" — nunca dos bloques intensos seguidos.

---

## 3. Componentes premium — specs reutilizables

**A. Escena hero ilustrada e interactiva** — SVG en capas (fondo atmosférico → elemento intermedio → elemento principal iluminado → fade de niebla → halo de highlight → trazo/ruta con glow) con filtro de blur/merge para el brillo. Capa HTML superpuesta con tarjetas glass simulando interfaces reales. Glow que sigue al cursor (`onMouseMove`) para profundidad sin WebGL.

**B. Scrollytelling de dos caminos** — track alto + sticky interno + paths con `pathLength` dibujándose por scroll, representando una bifurcación (statu quo vs. transformación). Métricas con contador y tooltip de fuente citada, accesible por foco.

**C. Glassmorphism consistente** — fórmula fija: fondo oscuro semitransparente, `backdrop-filter:blur(16–20px)`, borde blanco al 7–10% de opacidad, radio 12–22px. Aplicar a toda superficie flotante tipo "mockup de interfaz".

**D. Typewriter CSS puro** — múltiples frases en secuencia vía `clip-path` + `steps()`, sin JavaScript, loop reiniciable.

**E. Marquee infinito** — columnas o filas duplicadas, velocidades desincronizadas, para prueba social o logos en loop continuo.

**F. Layout orbital** — elementos dispuestos radialmente en vez de grid, con panel de detalle anexo con scroll custom.

**G. Video player con poster animado** — en vez de imagen estática, un SVG decorativo animado (ej. trazo tipo "cometa") como poster; botón play circular con gradiente de marca y glow; swap a iframe real al click (carga diferida).

**H. Selector de audiencia/segmento** — tarjetas tipo radio-button con estado controlado, check visual en la selección, contenido completo de la página condicionado al segmento activo.

---

## 4. Iconografía
Librería de iconos stroke-only (no fill), color heredado del contexto según el rol del acento (acción/información/prestigio). Ilustración SVG manual propia reservada solo para la pieza narrativa central (hero), nunca para iconos de UI genéricos.

## 5. Accesibilidad
- Foco visible explícito en el color de prestigio/marca, con offset generoso (3–6px), en todo elemento interactivo custom.
- `prefers-reduced-motion: reduce` desactiva loops decorativos y animaciones de proceso.
- Tooltips alcanzables por `:hover`, `:focus` y `:focus-within` simultáneamente — nunca solo mouse.

---

## 6. Cápsulas por elemento — narrativa + feature técnico

Cada cápsula documenta: **rol narrativo** (qué historia cuenta al usuario) y **feature técnico** (cómo está construido, responsive/a11y incluido). Nombres entre comillas son ejemplos de copy del caso fuente — sustituibles por el copy propio de cada landing.

**Hero**
- Narrativa: presenta la promesa central a través de una escena ilustrada que actúa como metáfora de progreso (punto de partida → ruta → cumbre/meta), reforzando la transformación antes de leer una palabra.
- Técnico: SVG en capas con `ref` + `onMouseMove` para parallax de un glow radial siguiendo el cursor; `ResizeObserver` sobre el contenedor de escena conmuta a un layout "compact" bajo cierto ancho (evita recalcular en cada resize del propio nodo — se observa el wrapper estable, no el nodo que cambia de tamaño a sí mismo); tarjetas glass flotantes con `sc-if` para ocultarlas en mobile; video poster con SVG animado en vez de imagen, swap a iframe real solo al click.

**"El mercado se parte en dos" (sección de tensión/problema)**
- Narrativa: convierte una estadística fría en una bifurcación visual — dos caminos que divergen, uno pasivo (seguir igual) y uno activo (aprender la habilidad), dejando la elección en evidencia antes del pitch.
- Técnico: `#split-track` (contenedor alto) + `#split-sticky` (sticky real) para ganar "tiempo de scroll" narrativo; paths SVG con `pathLength="1"` + `stroke-dashoffset` atado al progreso de scroll (dibujo progresivo, no solo aparición); big numbers con `data-cu`/`data-cu-suffix` (contador numérico animado) y tooltip de fuente citada activable por `:hover`/`:focus`/`:focus-within` para accesibilidad por teclado.

**"The [Producto] Experience" (sección de propuesta de valor)**
- Narrativa: aterriza la promesa abstracta en una afirmación concreta de valor, con un matiz jerárquico explícito ("primero X, luego Y") que ordena expectativas antes de los detalles.
- Técnico: badge pill + H2 con `data-vp-in` para secuenciar el reveal elemento por elemento (no como bloque único); línea de énfasis con `border-left` de color de acento como separador visual ligero sin caja ni fondo.

**"Tu semana apalancada" (sección de capacidad/detalle)**
- Narrativa: hace tangible el beneficio traduciéndolo a una unidad de tiempo reconocible (una semana) repartida en categorías — el usuario se imagina viviendo el resultado, no solo leyéndolo.
- Técnico: grid de tarjetas glass uniformes (`rgba` + blur + hairline), cada una con un dot de color categórico de 12px como único diferenciador visual entre tipos de beneficio — evita iconografía redundante.

**"[ EL ARCO DE TRANSFORMACIÓN ]" (sección de proceso/jornada)**
- Narrativa: la etiqueta mono entre corchetes señala "sección de sistema/metodología" (convención tech), seguida de un timeline de hitos que dramatiza el antes/después como un arco narrativo con nombre propio — da peso de "marco propietario" a un proceso de N pasos.
- Técnico: `role="group" aria-label` describe el número de hitos para lectores de pantalla; `sc-if` con `tjWide`/`tjNarrow` intercambia el layout del timeline (horizontal ↔ vertical) vía `ResizeObserver` sobre la sección completa; micro-interacción de bounce (`tj-click-bounce`) al interactuar con cada hito; mapa de fondo con anillos SVG en órbita (`tj-orbit-spin`, dos velocidades y direcciones opuestas) puramente decorativo, desactivado en `prefers-reduced-motion`.

**"The [Marca IA] Ecosystem" (sección de herramientas/integración)**
- Narrativa: eleva una herramienta puntual a la categoría de "ecosistema/inteligencia conectada" — el copy explícitamente niega la categoría menor ("no es un chat, es...") para resetear la expectativa del lector antes de listar piezas.
- Técnico: full-bleed con blobs radiales superpuestos + pulsos tipo radar (`eco-pulse`/`eco-halo`, animación de `stroke-dashoffset` + escala); `ResizeObserver` sobre la sección conmuta `ecoNarrow` y dispara un recálculo de scroll-sync asociado (`_onEcoScroll`) — el diagrama no es solo responsive en CSS, también reajusta su lógica de animación.

**Bonos (layout orbital)**
- Narrativa: cada bono se presenta como una pieza que "resuelve un obstáculo real" específico — no como lista plana de extras, sino como respuestas a objeciones ya anticipadas.
- Técnico: contenedor `#bonus-wrap` estable observado por `ResizeObserver` (nunca el nodo que cambia de tamaño a sí mismo — ese fue justamente el bug de loop infinito corregido: observar el wrapper, no el stage); panel de descripción con scrollbar custom (`::-webkit-scrollbar`, thumb en color de prestigio semitransparente); indicador "ver más" con bounce infinito (`bonus-more-bounce`) para afirmar que hay contenido oculto por descubrir; modal de detalle cerrable por `Escape` (listener global) además de click fuera.

**Mural de testimonios**
- Narrativa: "mural" en vez de "carrusel" — sugiere multitud espontánea y viva, no una selección curada y estática; el movimiento continuo (nunca se detiene del todo) comunica "esto sigue llegando", reforzado por un rating agregado destacado antes del mural.
- Técnico: contenido repartido en 3 columnas (`wallColumns`, distribución round-robin de reseñas) cada una con su propio `.wall-track` duplicado al 200% y animación `wall-up` a duración distinta por columna (62s/78s/54s) — evita que las columnas se sincronicen visualmente; `wall-carousel:hover { animation-play-state: paused }` para permitir leer sin que el contenido se escape; máscara de gradiente (`-webkit-mask-image`) en los bordes superior/inferior para difuminar la entrada/salida de las tarjetas en vez de un corte duro; `wall-clamp` (`-webkit-line-clamp`) trunca reseñas largas de forma consistente.

---

## 7. Prompt maestro consolidado (plantilla reusable)

> "Diseña una landing de ventas premium, dark-tech. Paleta: navy/carbón casi negro + un acento de acción de alto contraste (CTA) + un acento cálido de prestigio/escasez + un acento frío para datos/información neutra — máximo 3 acentos, cada uno con rol fijo. Tipografía display geométrica black-weight con tracking negativo en titulares, mono uppercase tracking amplio en eyebrows. Un motivo visual ilustrado central (SVG a mano) como metáfora de progreso, repetido en puntos clave. Cada sección larga lleva su propio movimiento de scroll (paths dibujándose, contadores, parallax de blobs) en vez de fades genéricos. Glassmorphism consistente en toda superficie flotante. Alternar tramos densos con tramos planos de respiro. Foco visible en color de marca, reduced-motion respetado, tooltips accesibles por teclado."
