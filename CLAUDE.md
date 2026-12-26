# CLAUDE.md — A13I Lab

Landing del laboratorio de Axel Laban: experimentos, MVP funcionales y productos digitales, en formato portfolio.

## 🏁 Visión General

- **Rol:** vitrina, nada más. No es un funnel: no hay formularios, ni webhooks, ni CTA de venta.
- **Premisa de diseño:** **una sola pantalla, sin scroll.** Todo entra siempre: logo, título, bajada y las fichas de todos los proyectos. El detalle de cada uno está plegado y se abre al tocar la ficha.
- **Tecnología:** HTML/CSS/JS puros, un solo archivo, sin build, sin bundler, sin framework. Deploy en Vercel.
- **Contexto global:** las reglas de negocio (ICP, marca, voz, decisiones) viven en la raíz global, `../01-estrategia.md` a `../05-decisiones.md`. Leerlos antes de tocar copy.
- **Idioma:** inglés por defecto, español con el toggle `EN / ES` (ver «Los dos idiomas»).
- **Repos hermanos:** `a13i-accelerator` (DWY + lead magnets) y `a13i` / a13i-partner (DFY + conversión). De ahí sale el sistema de diseño.

## 📂 Estructura

```
a13i-lab/
├── index.html      # la página entera: estilos en <head>, lógica al final del <body>
├── vercel.json     # cleanUrls + cache + headers de seguridad
├── assets/
│   ├── exploding-chemicals-dexter.gif   # el meme del encabezado
│   ├── mom.png        # la madre de Dexter, recortada — la usa la nota del Mom Test
│   ├── mom.jpg        # el original que subió Axel; de acá salió el .png, la página no lo usa
│   ├── og-lab-en.jpg  # la preview de compartir que usa la página, en inglés (ver abajo)
│   └── og-lab.jpg     # la anterior, en español; la página ya no la usa
├── favicon/        # mismo set que accelerator
└── README.md
```

## 🧱 Anatomía

```
logo A13I_LAB
título + bajada   |   meme        ← dos columnas en desktop, apiladas en mobile
[ 01 ] … [ 06 ]
[ 07 ] … [ 12 ]                         ← grilla portfolio (hoy son 12)
madre de Dexter + nota del Mom Test     ← al pie, explica la regla del pitch
```

Cada ficha es **arte + una sola frase**. Nada más: ni número, ni etiqueta, ni "ver el detalle" — repetidos seis veces no agregaban información. La única pista de que se abre es un `+` que aparece al pasar por encima (`.plus`, oculto en mobile).

La grilla lleva **columnas explícitas, no `auto-fit`**: `repeat(6, …)`, que con 12 fichas da 6+6 (con 8 daba 6+2).

⚠️ **El número de columnas es contraintuitivo y hay que elegirlo midiendo, no a ojo.** Más columnas hacen las fichas más angostas y, como el arte es 16:10, también más bajas — así el `fit()` no tiene que bajar tanto y **la letra sale más grande**. Pero el renglón se acorta y el pitch se parte en más líneas. Medido a 1440×900 con 8 fichas:

| Columnas | Pitch | Ancho de ficha | Líneas | |
|---|---|---|---|---|
| 4 (4+4) | 12,9px | 287px | 2 | parejo pero ilegible |
| 5 (5+3) | 13,9px | 227px | 3 | |
| **6 (6+2)** | **14,4px** | **187px** | **4** | **el elegido** |
| 7 (7+1) | 14,4px | 158px | 5 | |
| 8 (una fila) | 16,3px | 136px | 7 | **el texto desborda** |

**Con 12 fichas (28-11-2026) el 6 se mantiene y ya no deja hueco: 6+6.** Medido de nuevo, el desktop queda igual (14,9px, 4 líneas) y la laptop baja de 12,6 a 12,2px. La tabla de abajo es la medición con 8, se deja por el razonamiento.

**Con 8 fichas el 6+2 dejaba un hueco en la última fila, y era a propósito:** repartir parejo en 4+4 cuesta 1,5px de letra, y eso se nota más que el hueco. Si cambia la cantidad de proyectos, **repetir esta medición** — no copiar el 6.

### Breakpoints

La ficha **nunca** se convierte en una fila horizontal con un thumbnail al costado: así el arte queda diminuto y la grilla deja de leerse como portfolio. En todos los tamaños es arte arriba, frase abajo; lo único que cambia es cuántas columnas hay.

| Ancho | Columnas | Qué más cambia |
|---|---|---|
| > 820px | 6 fijas (6+6) | el meme a la derecha del título |
| 560–820px | 4 | el meme se achica y sube al lado del título; el `+` queda fijo y tenue, porque en touch no hay hover |
| < 560px | 4 | con 12 fichas, 3 columnas eran 4 filas y el fit bajaba a 0,75 en un iPhone SE (pitch de 8,2px); con 4 son 3 filas y queda en 9,7px. Con 8 fichas eran 3 columnas, porque 2 daban 4 filas y el pitch quedaba en 5px. A ~80px de ancho, "bonaerense" y "movimientos" no entran en un renglón: llevan un guion opcional (`\u00AD`) en el `pitch`. `hyphens:auto` se probó y cortaba media grilla |
| < 400px o alto < 700px | 2 | el h1 se achica más que el resto: es el bloque más caro y, si paga él, el texto de las fichas queda legible |
| landscape, alto < 540px | 6 en una fila | se oculta el meme; con 390px de alto no entran dos filas |

Otros detalles táctiles: `-webkit-tap-highlight-color` transparente con un `:active` que hunde la ficha, la ✕ del detalle flotando sobre el arte con `min-width/height:44px` (el mínimo de un target táctil), y `env(safe-area-inset-*)` en el padding de `.screen`, del `.ov-body` y de la ✕.

Al tocar una ficha se abre un modal centrado (`.overlay`, colgado del `<body>`) con el arte a la izquierda y el detalle a la derecha, sobre un fondo oscurecido (`.backdrop`). Mide `min(1080px, 92vw) × min(660px, 82vh)`; en mobile pasa a pantalla completa. Se cierra con la ✕, con Escape, tocando afuera **o con el botón atrás del navegador**.

### El detalle vive en el historial

Abrir una ficha hace `pushState` con el slug del proyecto (`#copiloto-de-entrevistas`) y cerrarla hace `history.back()`, que consume esa entrada. **Esto no es un extra, es lo que hace que el modal funcione en mobile:** ahí ocupa toda la pantalla y el gesto natural para volver es el botón atrás — sin esto te sacaba del sitio en vez de cerrar la ficha.

Dos cosas que hay que respetar si se toca esto:

- **Cerrar nunca toca el DOM directo, llama a `history.back()`** y deja que el `popstate` haga el cierre visual (`cerrarUI`). Si cerrás a mano además de navegar, la entrada queda colgada y el siguiente atrás no hace nada.
- **Entrando por link directo hay que armar el par base → detalle.** Un `replaceState` solo no deja entrada a la cual volver, y la ✕ termina sacando al visitante del sitio. Por eso el `boot()` hace `replaceState` a la URL sin hash y después `pushState` al detalle.

De regalo, cada proyecto queda con URL propia y se puede compartir el link a uno solo. Un hash que no matchea ningún proyecto se ignora.

Al pie hay una sola nota (`.momtest`): la madre de Dexter recortada más una línea que explica el Mom Test, la regla que gobierna el `pitch` de cada ficha. No es un footer — no lleva links, ni copyright, ni nav.

No hay header fijo, nav, filtros ni footer. Agregar cualquiera de esas cosas rompe la premisa de la pantalla única.

## 🌐 Los dos idiomas (26-12-2026)

La página sale **siempre en inglés**; no se mira el idioma del navegador. Arriba a la derecha hay un toggle chico, `EN / ES` (`.lang`), a la altura del logo y en `position:absolute` para no sacarle alto al `fit()`. La elección se guarda en `localStorage` (`lab_lang`).

- **En `PROYECTOS`, cada texto es un par `{ en:'…', es:'…' }`**, uno al lado del otro. Lo que es igual en los dos (nombres propios, `Three.js`) va como string suelto. `t()` elige. ⚠️ Un texto en español sin par sale en español también en la versión en inglés, y no avisa.
- **Los textos fijos** (h1, bajada, Mom Test) están en inglés en el HTML; su versión en español, en `ESTATICOS_ES`. Las etiquetas del detalle, en `UI`.
- **`tokens` y `costo` son números** (millones y dólares): `fmtTokens()` y `fmtCosto()` les ponen el `~` y el formato: `~4.800 M` / `~4,800M`.
- **La URL y el nombre en GA salen siempre del título en español** (`nombre()`), así los links ya compartidos siguen andando y las métricas no se parten. El evento suma `idioma`, y el toggle dispara `lab_idioma`.
- Los nombres de producto no se traducen (Encendé una huellita, Envía un Lorito); los descriptivos sí (Interview Copilot, Mock Interview).
- En inglés se usa el apóstrofo tipográfico (`’`): así no hay que escapar los strings.
- **Al sumar una ficha hay que medir los dos idiomas.** Hoy los dos entran sin scroll ni recorte en los siete viewports.
- La `og:image`, el título y la descripción para compartir están solo en inglés: los scrapers no corren JS.

## 🔒 Cómo se garantiza que entre todo sin scroll

Dos escalas, las dos manejadas por JS, las dos con búsqueda binaria:

- **`--s`** (en `:root`) escala la página entera. Todo el layout está en `em` sobre el `font-size` de `.screen`, así que bajar `--s` achica todo proporcionalmente. `fit()` lo baja hasta que `.inner` entra en el alto del viewport (piso 0.45).
- **`--so`** (en `.overlay`) hace lo mismo con el detalle abierto: `fitOverlay()` lo baja hasta que el contenido entra en el modal (piso 0.5), así nunca aparece scroll interno. Con el modal a 660px de alto hoy no necesita bajar de 1 en ningún viewport probado; si un proyecto trae mucho más texto, escala en vez de recortar.

**El piso de `fit()` es de legibilidad, no de geometría.** Vale `S_MIN = 0.62`. Antes era 0.45, y eso hacía que el fit "entrara" siempre, aunque el resultado fuera ilegible: al pasar a 8 fichas, un 375×667 terminaba en `--s` 0.47 con el pitch en **5 px**. Por debajo de 0.62 ahora habilita el scroll de `.screen`. Cortar o achicar el contenido hasta que no se lea es peor que scrollear; la premisa de la pantalla única no vale romper el contenido para sostenerla.

Las dos se recalculan en `resize`. El `font-size` base ya es responsive por su cuenta (`clamp(10.5px, min(3.1vw, 1.78vh), 17px)`); `--s` es el ajuste fino encima de eso.

**Consecuencia práctica:** cuantos más proyectos se sumen, más se achica todo. **Con 12 fichas (28-11-2026), `--s` y pitch:** wide 1,00 (17,3px) · desktop 0,91 (14,9px) · laptop 0,88 (12,2px) · tablet 1,00 (15,8px) · iPhone 1,00 (11,2px) · iPhone SE 0,90 (9,7px) · landscape 1,00 (8,4px), sin scroll ni recorte en ninguno. El detalle abierto de las fichas nuevas baja `--so` a 0,81–0,91 en desktop y 0,74–0,85 en iPhone, sin scroll. Con 8 fichas el estado medido era: wide 0,99 · desktop 0,89 · laptop 0,88 · tablet 1,00 · iPhone 1,00 · iPhone SE 0,87 · landscape 0,99, sin scroll ni recorte en ninguno. **En teléfonos la letra ya está en su máximo físico:** subir el `clamp()` de la base no sirve porque `fit()` lo compensa bajando `--s` y el producto queda igual. El único margen ahí sería menos contenido por ficha. **Al sumar el decimotercero hay que repetir esa barrida**, revisar el número de columnas (ver arriba) y, si hace falta, acortar los `pitch`.

## ➕ Cómo agregar un proyecto

Todo sale del array `PROYECTOS` en el `<script>` de `index.html`. Es la única fuente de verdad: la ficha, su numeración (`01`, `02`, …) y el panel de detalle se generan de ahí, en el orden del array.

```js
{
  titulo:  { en: 'Interview Copilot', es: 'Copiloto de Entrevistas' },   // obligatorio — se ve solo en el detalle
  pitch:   { en: 'It whispers…', es: 'Te sopla qué responder…' },        // obligatorio
  familia: { en: 'Loro Universe', es: 'Universo Loro' },                 // opcional — etiqueta, solo en el detalle
  lead:    { en: '…', es: '…' },                  // opcional
  items: [                                        // opcional — sub-productos o versiones
    { n: { en, es }, d: { en, es } },
    { n: { en, es }, bullets: [{ en, es }, { en, es }] }
  ],
  link:    'https://…',                           // opcional
  // — ficha técnica, todo opcional —
  modelos: [{ n:'Opus 5', p:60 }, { n:'Sonnet 5', p:40 }],  // ⚠️ objetos {n,p}, no strings.
                                                  //    p es el porcentaje y tiene que sumar 100
  tech:    ['Three.js', { en: 'Live transcription', es: 'Transcripción en vivo' }],  // 2 o 3
  ritmo:   { en: '67 commits in 13 days', es: '67 commits en 13 días' },  // de git (ver la salvedad abajo)
  tokens:  380,                                   // número, en millones — estimación
  costo:   380,                                   // número, en dólares — los tokens a precio de API
  prompts: '1',                                   // solo si fue uno o dos
  nota:    { en: 'A fork of…', es: 'Es un fork de…' },  // aclaración al pie del detalle
  art:    'copiloto',                             // clave de ART (arte generado)
  imagen: '/assets/loro.webp'                     // opcional — si está, reemplaza al arte
}
```

Reglas:
- **`pitch` es lo único que se lee en la ficha cerrada.** Una sola frase de 8 a 10 palabras que se explique sola, sin jerga: tiene que pasar el Mom Test — si tu vieja la lee y entiende de qué va, sirve. El nombre del proyecto, la familia y el detalle aparecen recién al abrirla; en la ficha redundaban seis veces y no sumaban nada.
- `items` admite `n`, `d` y `bullets`. Se pueden combinar o usar sueltos.
- `familia` agrupa productos que son parte de algo más grande sin necesidad de una ficha paraguas: los cuatro productos del Universo Loro tienen ficha propia y comparten esa etiqueta, que se ve en el detalle.
- El label del link se deriva de la URL (se le saca el protocolo y la barra final).
- `modelos` / `tech` / `ritmo` / `tokens` / `costo` arman la ficha técnica al pie del detalle: una barra con el reparto de modelos y debajo una grilla de celdas. **El orden va de lo medido a lo estimado** — tecnología y ritmo salen de los repos, tokens y equivalente se infieren de eso. La credibilidad se gana en ese orden: primero lo que se puede verificar, y recién ahí la estimación.
- `ritmo` son commits y días activos. Es el dato más legible de la ficha — cuando Axel describe un proyecto no dice "27 M de tokens", dice "estuve dos semanas". **Los días siempre salen de git; los commits también, salvo en Copiloto y Simulacro**, que comparten repo y llevan un prorrateo (está explicado en la sección de tokens). No lo presentes como "exacto de git" sin esa salvedad.
- **`modelos` es de memoria de Axel, y la página lo marca "aprox."** El patrón que él describe: casi siempre Opus 5, con Sonnet 5 alrededor del 40%, y Sonnet nunca falta cuando hay algún modelo de Claude. ⚠️ **GTA XI rompe ese patrón: es 100% Opus 5.5**, confirmado por él. El patrón describe los proyectos de julio a septiembre, no es una regla. Simulacro y el Dashboard son solo Opus + Sonnet (sin Fable). Loro Run y Arquitectura Transformer son 100% GPT-6-Astra. El reparto exacto donde entra Fable (15%) es una suposición, no un dato que él haya dado.
- **`tokens` es una estimación y la página lo dice** (la etiqueta es "Tokens estimados"). Ver abajo de dónde sale. Al lado lleva una **`i`** que abre una nota flotante (`.bench`) con el método en una línea y el benchmark público contra el que se contrasta. Aparece sola cuando el proyecto tiene `tokens`; el texto está en `UI.benchmark`, en los dos idiomas, así que **si cambian las cifras hay que actualizar el "380 M" que menciona la nota**.
- Todo el contenido pasa por `esc()` antes de entrar al DOM. No romper eso al agregar campos.

## 🖼️ El arte de las fichas

El objeto `ART` tiene un SVG por proyecto, dibujado a mano en la paleta del sitio. **Todos tienen movimiento propio, y el movimiento cuenta lo que el producto hace** — no es decoración:

| Clave | Qué muestra | Qué se mueve |
|---|---|---|
| `copiloto` | la onda de voz que entra y la respuesta que sale | la onda vibra, la flecha fluye y los bullets de la respuesta aparecen de a uno |
| `simulacro` | anillo de puntaje + los cinco indicadores | el anillo se dibuja, el tilde se traza y las barras crecen: el informe armándose |
| `lorito` | el ave y el reloj | el ave recorre la estela con `offset-path`, la estela corre y la aguja gira |
| `fitness` | figura con landmarks de pose | las alas aletean, el cuerpo rebota y los carriles se vienen encima |
| `eday` | radar chart + heatmap del fact checking | el radar se deforma con el pitch y el heatmap se va pintando bloque a bloque |
| `astra` | bloques de transformers | la atención corre entre los dos stacks y los bloques laten |
| `gta` | grilla de calles, la ruta, el tren del Roca y las estrellas de búsqueda | el auto recorre la ruta con `offset-path`, el tren cruza, los faroles laten y las estrellas se prenden de a una |
| `fighter` | las dos barras de vida y los dos peleadores | el brazo tira la piña, el rival acusa el golpe, estalla la estrella de impacto y la barra de vida baja de golpe |
| `habita` | un ambiente vacío, con ventana y piso | una línea de luz barre el ambiente y atrás van apareciendo la alfombra, el sillón, la lámpara, el cuadro y la planta |
| `turnia` | un celular con un chat y una agenda | entra el mensaje del paciente, Sofi escribe y contesta, la onda de voz late y un turno libre de la agenda se pinta con su tilde |
| `maru` | un CV y tres búsquedas | las búsquedas entran de a una con su barra de match y en el CV se resaltan los renglones que se adaptan |
| `huellita` | papel picado, la huella, dos velas y cempasúchil | el papel picado se mece, la huella brilla, las llamas tiemblan y caen pétalos |

 Todos usan `viewBox="0 0 200 125"` (16:10, igual que `.art`) y `preserveAspectRatio="xMidYMid meet"`: así llenan exacto la ficha en desktop y se ven enteros, sin recorte, en el thumbnail cuadrado de mobile. El fondo de `.art` y `.ov-art` es plano `#FFFDF8` para que el encuadre nunca se note.

**Para poner una captura real** en lugar del SVG: dejar el archivo en `assets/` y agregarle `imagen: '/assets/loquesea.webp'` al proyecto. El SVG queda como fallback si algún día se saca la imagen.

⚠️ Dos trampas al dibujar el arte:

- Los `<style>` dentro de un SVG aplican a **todo el documento**, no solo a ese SVG. Por eso cada arte lleva su propio prefijo (`cop-`, `sim-`, `lor-`, `fit-`, `ed-`, `as-`). Dos artes con la misma clase se pisan entre sí.
- Cada arte apaga sus animaciones con su propio bloque `@media(prefers-reduced-motion:reduce)` adentro del SVG. Verificado: con la preferencia activada las seis quedan quietas.
- No poner `transform-box` / `transform-origin` en un elemento que ya trae un `transform="rotate(a cx cy)"` como atributo: el origen se aplica encima del que declara el rotate y el elemento se dibuja corrido. Solo hacen falta cuando la animación misma escala o rota, y el elemento no tiene transform propio.

## 🎨 Sistema de diseño

Mismos tokens que `a13i-accelerator`. Tokens en `:root`, nunca hardcodear hex.

```css
--bg: #FEFBF2   --card: #FFFFFF  --border: #E8E3DE  --border-2: #EAD9C8
--text: #1A1410  --muted: #6B5A4A  --faint: #8C7A68
--accent: #D4612A  --accent-2: #E15E3F  --accent-deep: #A04510
--green: #1E8E5A  --amber: #B5790A
```

- **Tipografía:** `Geist` para el texto, `Geist Mono` para numeración, chrome y URLs, `Space Grotesk` 700 solo para el wordmark.
- **Wordmark:** `A13I_LAB` con `13` y `_` en naranja y `LAB` en itálica — mismo patrón que `A13I_ACCELERATOR`.
- **Fondo:** textura de ruido SVG al 1.5% + un radial cálido arriba a la izquierda.
- **Fichas:** blancas, radio `1.15em`, borde `--border-2`, hover con `translateY(-3px)`, un leve zoom del arte y el `+` que aparece en la esquina.

### El meme

El encabezado tiene un recuadro con un GIF del laboratorio de Dexter. La fuente sale de la constante `MEME_SRC`, arriba del script, y acepta las dos formas:

- un archivo del repo: `'/assets/exploding-chemicals-dexter.gif'` (el que está hoy, 220×165, justo la proporción 4:3 del recuadro)
- una URL directa a un gif externo: `'https://media.giphy.com/media/xxxx/giphy.gif'`

La nota del Mom Test usa `assets/mom.png`. El original que subió Axel (`mom.jpg`) venía con el tablero de ajedrez de la transparencia horneado en los píxeles, porque JPEG no soporta alpha. El `.png` se generó sacándolo con un flood fill desde los bordes: el tablero rodea a la figura y el blanco de la camisa queda encerrado por el contorno negro, así que no se toca. Si alguna vez hay que rehacerlo, ese es el método — un color-key directo le haría agujeros a la ropa.

**Si no carga ninguna, el `onerror` del `<img>` muestra un dibujo propio de matraces** (inline en el HTML, clase `.meme-fb`) y la página no se ve rota. Es material de Cartoon Network / Warner: uso de meme, decisión de Axel.

### La preview de compartir (`og:image`)

`assets/og-lab-en.jpg`, 2400×1260 (el doble de los 1200×630 estándar, para que no se vea blando en pantallas retina). **Es ilustración propia, no un frame del dibujito:** un matraz explotando entre dos tubos de ensayo, en la paleta del sitio, con el wordmark, el título y el mismo subrayado de roughjs del H1. Dexter aparece nombrado en el texto, no dibujado — una cosa es un meme adentro de la página y otra es que la tarjeta que representa el sitio en WhatsApp o LinkedIn sea material de un tercero.

**Cómo se rehace.** No se edita el JPG, se regenera. La fuente está en el scratchpad de la sesión que lo creó, pero reconstruirlo es directo: un HTML de 1200×630 con el diseño, y una captura con Playwright a `deviceScaleFactor: 2`. Dos detalles que hacen falta si el entorno bloquea CDNs:

- Las tipografías salen de npm, no de Google Fonts: `npm pack geist` y `npm pack @fontsource/space-grotesk`, y se declaran con `@font-face` apuntando a los `.woff2` locales. Sin eso el render sale con la fuente del sistema y no matchea la marca.
- Para el subrayado, `npm pack roughjs@4.6.6` y se sirve el `bundled/rough.js` local.

La versión en inglés se hizo sobre la original: se borró la zona del texto interpolando el fondo y se escribió encima. **Si se cambia, va con otro nombre de archivo:** `/assets/` se sirve con caché `immutable` de un año.

Se exporta a JPEG progresivo con calidad 90: queda en ~180 KB, contra 1,6 MB del PNG. Ningún scraper se queja de eso.

### Subrayado y resaltado del H1

Los dos están **portados del hero de `a13i-accelerator`**, que no usa rough-notation sino **roughjs directo** (`https://unpkg.com/roughjs@4.6.6/bundled/rough.js`, pinneada). Eso es lo que da el trazo dibujado a mano; rough-notation con parámetros parecidos queda bastante peor.

Se marcan en el HTML con `data-hl="underline"` o `data-hl="highlight"` más `data-hl-color`. Hoy: subrayado en "científico loco" (`#D4612A`) y resaltado en "laboratorio como el de Dexter" (`rgba(225,94,63,0.22)`). Para mover el efecto, se cambia de span — el JS toma todos los `[data-hl]` que encuentre.

- **Subrayado:** dos pasadas de línea, ida y vuelta.
- **Resaltado:** una sola línea del grosor del renglón (`r.height * 0.88`), `roughness 2.4`, dibujada en un SVG insertado **antes** del span para que quede detrás del texto.

Dos ajustes propios sobre la versión de accelerator, los dos por una razón concreta:

- El subrayado se dibuja a `r.height * 0.87`, en la zona del descendente, **no al pie de la caja del span**. Con `line-height` ajustado esa caja ya invade la línea de abajo — medido en mobile: el pie del span quedaba 2,4px por debajo del techo del renglón siguiente — y el trazo terminaba encima del texto.
- El grosor y el temblor acompañan al `font-size` (`strokeWidth` entre 1.5 y 2.5, `bowing` 0.7 abajo de 28px). Los valores fijos de accelerator son para un título de 50px; a los 23px de mobile quedan gruesos y se van de línea.

Se dibuja después de `document.fonts.ready` (si no, queda desalineado) y se redibuja en cada `resize` y después de cada `fit()`. Si el CDN no carga, no pasa nada: el texto queda legible sin la decoración.

**Para verlo en local:** unpkg puede estar bloqueado según el entorno. `npm pack roughjs@4.6.6`, sacar `package/bundled/rough.js` y apuntar el `<script>` ahí.

## ⚙️ Convenciones

1. Sin build tooling: HTML/CSS/JS plano.
2. Un solo archivo: estilos en `<style>` dentro del `<head>`, lógica en `<script>` al final del `<body>`.
3. Variables CSS para todo el color; medidas en `em` para que `--s` pueda escalar todo.
4. Todo texto visible va en inglés y en español. El español es rioplatense, voz de Axel; el inglés, igual de directo. Respetar el "filtro anti-IA" de `../03-marca-y-voz.md`.
5. JS vanilla. Única dependencia externa: roughjs.
6. Responsive real hasta 390px; `prefers-reduced-motion` respetado (corta las animaciones del arte y las transiciones).
7. Sin tests ni linter: seguir el estilo existente por convención.

## 📊 Analítica

Solo **GA4** (`G-FV5WCTFBC3`, la misma propiedad que accelerator y partner). Dispara `lab_proyecto_abierto` con el título al abrir una ficha. Sin Meta Pixel: acá no hay conversión que trackear ni ads apuntando al sitio.

## 🧪 Desarrollo

```bash
python3 -m http.server 8080
# http://localhost:8080/index.html
```

Push a `main` o a `claude/eloquent-fermi-73ktof` (la rama por defecto, que es la que publica hoy) → auto-deploy en Vercel.

## 📌 Pendientes

1. Capturas reales de los proyectos, para reemplazar el arte generado (campo `imagen`). Hoy las seis fichas usan el SVG.
2. **Confirmar el dominio final.** Hoy el `<head>` tiene `https://a13i-lab.vercel.app` hardcodeado en cuatro lugares — `og:url`, `og:image`, `twitter:image` y el `<link rel="canonical">` — porque **`og:image` tiene que ser absoluta o la preview no sale** (los scrapers de WhatsApp y Facebook no resuelven rutas relativas). Al confirmar el dominio hay que cambiar esas cuatro.

## 🔢 De dónde salen los tokens

**2026-09-16: esta sección se rehízo entera.** El método anterior (`commits × 120k + churn × 300`) daba ~27 M para Copiloto y **estaba bajo por un factor de ~14**. Lo que lo desmintió es una medición real: el panel de uso de Claude Code de Axel, en una sesión del 15 de septiembre.

### Las cuatro anclas medidas

| Ancla | Valor | De dónde sale |
|---|---|---|
| Tasa de quemado | **283 M tokens por hora de API** | 135,4 M en 28 min 43 s de API |
| Precio real | **US$ 0,98 por millón** | US$ 133,01 / 135,4 M, todo Opus 5 |
| Techo de 5 horas | **~135 M** → 27 M por hora de reloj | esa sesión dejó el medidor en 100% |
| Techo semanal | **~1,04 B** | la misma sesión dejó el semanal en 13% |

El desglose de esa sesión: **132,1 M de lectura de caché (97,6%)**, 3,3 M de escritura de caché, 2,4 k de salida, 568 de entrada.

⚠️ Los dos techos son **restricciones físicas**, y son lo que hace que esto no sea una invención. Un primer intento sin ellos daba 4,2 B para Copiloto — imposible, porque excede lo que el plan deja quemar en esas horas. El límite de 5 h es el que manda.

### Las horas de trabajo salen de git

No de los commits: de los **timestamps**. Se agrupan los commits en sesiones (un hueco de más de 90 min corta la sesión) y se suma la duración de cada una, más 25 min de arranque antes del primer commit de cada sesión. El script está en el historial de la sesión; se reproduce con `git log --format=%ct`.

| Producto | Commits | Sesiones | Horas | Commits/hora |
|---|---|---|---|---|
| GTA XI · Conurbano | 10 | 2 | **3,5** | 2,9 |
| Copiloto | 106 | — | **51,0** | 2,4 |
| Simulacro | 88 | — | **40,3** | 3,1 |
| `loro` total | 308 | 49 | 91,3 | 3,4 |
| Envía un Lorito | 84 | 23 | 31,7 | 2,6 |
| Dashboard eDay | 67 | 19 | 26,2 | 2,6 |
| Loro Run | 4 | 3 | 1,4 | 2,8 |
| Arquitectura Transformer | 9 | 3 | 2,3 | 3,9 |

Las sesiones de Copiloto y Simulacro se solapan, así que las 91,3 h de `loro` se reparten 55,9/44,1 igual que los commits.

**Dato lindo y estable:** Axel hace **2,4 a 3,4 commits por hora** en los cuatro proyectos grandes. Una firma consistente de cómo trabaja.

### La fórmula

```
tokens = horas de sesión × 0,28 × 27 M     (≈ 7,6 M por hora de sesión)
```

El `0,28` es el único parámetro que no se mide: qué fracción del techo del plan se satura, en promedio, por hora de sesión. No se satura el 100% porque entre prompt y prompt se lee, se prueba y se commitea. La banda razonable es 0,20–0,40, lo que da **±40%**.

**El 0,28 no se eligió a ojo: sale de contrastar contra lo que se publica** (ver abajo). Un primer intento con 0,35 daba US$ 31 por día activo en Simulacro, arriba del percentil 90 que reporta Anthropic. El 0,28 deja las seis fichas adentro de todas las bandas publicadas.

### Cuatro corroboraciones independientes

1. **Contra el techo semanal de Axel.** El modelo dice que Copiloto consumió ~82 M por semana, el **8%** del tope semanal. El medidor de Axel marcaba 13% el día de la medición. Cierra.
2. **Contra otra herramienta.** El README de `transformer-architecture` publica 83,7 M **medidos en Codex** para la sesión principal del proyecto original. Si esa sesión fue de ~10 h son 8,4 M/h, contra los 7,6 M/h que asume este modelo. Misma magnitud, con otro modelo y otra herramienta.
3. **Contra un usuario real de largo plazo.** El caso más citado de 2026: un desarrollador con **10 mil millones de tokens en 8 meses** de Claude Code — US$ 15.000 a precio de API, US$ 800 pagados en Max. Son 1,25 B/mes y, a 8 h/día, **7,1 M por hora**. Este modelo asume 7,6. Es la corroboración más fuerte que hay, porque es una medición larga de la misma herramienta.
4. **Contra la distribución que publica Anthropic.** Unos **US$ 6–13 por desarrollador por día activo**, con el 90% debajo de US$ 12–30, y US$ 150–250 al mes típico; los power users con automatización pesada van a US$ 500–2.000 al mes. Este modelo pone a Axel en **US$ 15–25 por día activo** y US$ 355–472 al mes en los meses de `loro`: adentro del percentil 90, arriba del típico, apenas debajo de la banda de power user. Es donde tiene que caer alguien que hace trabajo agéntico pesado con Opus pero no full-time.

### Contraste con lo publicado (benchmark del 16-09-2026)

| Referencia | Valor publicado | Este modelo |
|---|---|---|
| Anthropic, por día activo | US$ 6–13 (90% < US$ 12–30) | US$ 15–25 |
| Anthropic, por mes | US$ 150–250 típico | US$ 355–472 en los meses de `loro` |
| Power users, por mes | US$ 500–2.000 | apenas debajo |
| Dev con 10 B en 8 meses | 1,25 B/mes · 7,1 M/h | 0,36–0,48 B/mes · 7,6 M/h |
| Precio efectivo | US$ 1,50/M (ese dev) | US$ 0,98/M (medido en el panel de Axel) |

**Conclusión del benchmark:** las cifras caen adentro de todas las bandas publicadas y del lado conservador en la mayoría. Un ingeniero que las discuta va a encontrar que son *menos* agresivas que el caso público más citado.

**Esto está en la página.** La celda de Tokens lleva una `i` que abre la nota con el método y el caso de los 10 B. La idea es que el visitante que quiera discutir el número encuentre la referencia ahí mismo, sin tener que preguntar — y que el número se lea al lado de uno mucho más grande, no solo. Se cierra tocando afuera, con la `i` de nuevo o con Escape; Escape la cierra a ella primero y recién después el detalle.

### Lo que hay que contestar si alguien lo discute

- Las horas salen de git y se reproducen.
- La tasa, el precio y los dos techos salen de un panel que Axel puede mostrar.
- El único supuesto es el 0,28, acotado por arriba por un límite físico del plan y contrastado contra cuatro referencias públicas.
- **Sigue siendo una estimación**, con banda de ±40%. La etiqueta de la página dice *Tokens estimados* y así tiene que quedar.

**Dos casos nuevos (01-10-2026).** *GTA XI · Conurbano*: 10 commits en 2 sesiones de un solo día, 3,5 h → ~27 M y ~US$ 16 (es 100% Opus 5.5, que tiene la caché 60% más barata — ver la sección del dólar). ⚠️ **Los ~27 M son probablemente un piso:** el techo de 27 M/hora salió de una sesión de Opus 5, y con Opus 5.5 los límites de Pro y Max subieron. No hay medición del techo nuevo, así que se deja el viejo. Cae clavado en la firma de Axel (2,9 commits/hora). *Almost Real Street Fighter* **no lleva tokens ni dólar**: lo de Axel ahí son 2 commits de configuración, y poner una cifra sugeriría que lo construyó él.

**Y apareció una quinta corroboración, la mejor para el techo.** El README de `almost-real-street-fighter` dice que el original se construyó en el hackathon de Anthropic **en una hora, con US$ 25 de tokens**. A los US$ 0,98 por millón medidos, son ~25,5 M en una hora de reloj — contra el techo de 27 M/hora que sale del límite de 5 h. Una hora de hackathon a fondo satura el techo casi exacto. Es la confirmación más directa de que el techo es real y de que el `0,28` es la fracción correcta para trabajo normal, no a fondo.

⚠️ **La salvedad más importante:** los límites de plan de hoy no son necesariamente los de julio, y Claude Code de hoy quema más que las herramientas de entonces (contextos de 150 k+). Esto es *lo que ese trabajo costaría hoy*, no necesariamente lo que Axel quemó en julio. Loro Run y Arquitectura Transformer además se hicieron con GPT-6-Astra, así que ahí la tasa es una extrapolación entre herramientas — por eso no llevan dólar.

### Los cuatro de octubre y noviembre: tokens por commit, no por hora (28-11-2026)

Habita IA, TurnIA Salud, Maru Coach y Encendé una huellita **no usan la fórmula de horas**. Ya no se trabaja con una sesión por vez: hay varias sesiones de Claude Code y de Codex en paralelo, en ramas distintas, y las horas de reloj que salen de git cuentan una sola. GTA XI lo muestra: con el uso **registrado** dio 1.903 M en 195 commits, unas cinco veces lo que daba la fórmula de horas.

Por eso estos cuatro se estiman con **el consumo por commit de GTA XI**, el único proyecto de la misma época, con los mismos modelos y herramientas, que tiene el uso registrado:

```
tokens   = commits de main × 9,76 M      (1.902,9 M / 195)
dólares  = commits de main × US$ 3,22    (US$ 627,29 / 195)
```

| Producto | Commits en main | Días activos | Tokens | Equivalente |
|---|---|---|---|---|
| Habita IA | 488 | 38 | ~4.800 M | ~US$ 1.600 |
| TurnIA Salud | 369 | 33 | ~3.600 M | ~US$ 1.200 |
| Maru Coach | 274 | 19 | ~2.700 M | ~US$ 900 |
| Encendé una huellita *(al 24-12-2026)* | 215 | 15 | ~2.100 M | ~US$ 700 |

- **Encendé una huellita se actualizó el 26-12-2026.** Pasó de 92 a 215 commits. Modelos según los `Co-Authored-By`: 92 de Opus 5.5, 27 de Sonnet 5.5 y 69 que dicen solo «Claude», todos del 21 al 24/12. Axel confirmó que usó Opus 5.6, que salió el 21/12, así que esos 69 se le asignan: 49/37/14, que la ficha redondea a **50/35/15**. Opus 5.6 cuesta lo mismo que 5.5 (US$ 4 / 20, caché US$ 0,20, según fuentes secundarias), por eso el dólar por commit no cambia. El repo tiene otra rama por defecto, atrasada: contar siempre `origin/main`.
- **Los commits son los de `origin/main`, sin merges ni bots** (`maru-match-bot`, `qa-bot`, Vercel). No se cuentan todas las ramas: cada PR se mergea con squash y el mismo trabajo aparecería dos veces (en `amoblaia` serían 873 en vez de 488).
- **Los días activos** son los días con commits en main, en hora de Argentina.
- **Contraste (con los números del 28-11):** los cuatro suman ~12.000 M en las 6,5 semanas que van del 13/10 al 28/11, unos 1.800 M por semana. La semana del GTA registró 1.903 M en 5 días. Cierra: es el mismo ritmo, repartido entre cuatro proyectos.
- **El equivalente ya mezcla Claude y Codex**, porque el de GTA también los mezclaba. Por eso Turnia, con ~40% de Codex, lleva dólar igual.
- **Cada ficha lo explica en la `i`:** el campo `metodo` reemplaza el texto de «Cómo se estima» (la constante `METODO_COMMITS` en `index.html`).
- **El reparto de modelos sale de los repos, no de la memoria de Axel:** los `Co-Authored-By` de los commits (casi todo Opus 5.5) y las ramas `codex/` contra las `claude/` (en `turniasalud` hay 61 contra 36). Los nombres de los modelos de Codex no quedan en git: la ficha dice «GPT (Codex)».
- ⚠️ **Habita y Maru son proyectos con Facundo Gregorini.** En `amoblaia` buena parte de los commits son suyos y `maru` es un repo de él (`facundogregorini-lab`). Los números son del proyecto entero y la `nota` de cada ficha lo dice.

## 💵 De dónde sale el costo en dólares

`costo` son los tokens estimados valuados a **precio de lista de la API de Anthropic**. No es lo que Axel pagó: trabajó con suscripciones, que son un abono fijo y no cobran por token. Por eso la etiqueta en la página es **"Equivalente en API"** y no "Costo": es una valuación, no un gasto, y la palabra elegida no arrastra la implicación de haberlo pagado.

La página **no aclara nada sobre suscripciones**, y es deliberado: una etiqueta que ya es correcta no necesita defensa, y agregarla le daría entidad a una pregunta que nadie se hace. El precio de suscripción además mide el plan, no el trabajo — dividirlo entre proyectos daría un número arbitrario que no informa nada.

Precios por millón de tokens:

| Modelo | Input | Output | Lectura de caché | Escritura de caché |
|---|---|---|---|---|
| **Opus 5.5** | **$4** | **$20** | **$0,20** | $5 (5 min) · $8 (1 h) |
| Opus 5 | $5 | $25 | $0,50 (0,1×) | $6,25 (1,25×) |
| Sonnet 5 | $2 | $10 | $0,20 (0,1×) | |
| Fable 5.1 | $10 | $50 | $0,25 (0,025×) | |

⚠️ **Opus 5.5 cambia el cálculo más de lo que parece.** Bajó 20% el input y el output, pero **la lectura de caché bajó 60%** ($0,50 → $0,20) — y como el 97,6% del gasto es justamente lectura de caché, el costo por millón **se parte casi al medio**. Con la mezcla medida: US$ 0,64/M de lista en Opus 5 contra US$ 0,39 en Opus 5.5 con caché de 1 hora (−39%). Aplicando el mismo factor 1,53× que se midió entre lista y panel, queda en **US$ 0,60 por millón** para Opus 5.5, contra los US$ 0,98 de Opus 5. Por eso el GTA, que es 100% Opus 5.5, lleva ~US$ 16 y no ~US$ 26.

**Lo que domina el número no es el precio, es la caché.** Y desde el 16-09 esto está **medido, no inferido**: el panel de Claude Code de Axel valuó 135,4 M de tokens en US$ 133,01 — **US$ 0,98 por millón**, con 97,6% de lectura de caché. Ese es el número que usa la página.

La versión anterior estimaba US$ 0,75 por millón aplicando la mezcla del README de `transformer-architecture` a los precios de lista. Quedaba **24% baja**. La medición la reemplaza.

⚠️ **El precio medido no cuadra exactamente con el precio de lista, y conviene saberlo.** Con Opus 5 a US$ 5 input / US$ 25 output / US$ 0,50 lectura de caché, ese desglose debería dar US$ 86,74 (o US$ 99,11 si la escritura de caché va a TTL de 1 hora). El panel cobró US$ 133,01: **1,3–1,5× el precio de lista**. No se pudo determinar por qué desde acá — puede ser modo rápido (que en Opus 5 duplica la tarifa), puede ser cómo el panel computa la valuación. **Se usa el número medido, no el teórico**, porque es el que Axel puede mostrar en pantalla.

**La escritura de caché no está en la tabla, y da igual.** Anthropic cobra el *write* a 1,25× el input, y la valuación de arriba trata todo el input sin cachear como input común. Es la aproximación correcta: el write es un cargo de una sola vez sobre el 2,9% del volumen, y aunque *todo* ese 2,9% fuese write, el millón sube de US$ 0,75 a US$ 0,78 en Opus (+4,8%; +9,4% en Fable, que tiene la caché más barata). Está muy por debajo del ±3× de los tokens — no vale la pena modelarlo.

Los dos proyectos de GPT-6-Astra **no llevan costo**: es un modelo de OpenAI y no hay precio que se pueda verificar desde acá. Mejor no poner número que poner uno inventado.

**Dónde está lo flojo de la ficha, por si alguien la discute** — de lo más firme a lo más blando:

1. **Los precios** son exactos: están publicados.
2. **Los días activos** son exactos: salen de `git log` en todas las fichas.
3. **Los commits** son exactos en cuatro de las seis fichas. En Copiloto y Simulacro son un **prorrateo** de un repo compartido (ver la sección de tokens) — no se reproducen con un comando.
4. **El precio por millón** está medido (US$ 0,98) y es mostrable en una captura.
5. **Las horas de trabajo** salen de los timestamps de git y se reproducen con un script.
6. **Los tokens** son estimados, pero anclados a cuatro mediciones y acotados por un límite físico del plan: banda de ±40%.
7. **El dólar** hereda la incertidumbre de los tokens y no agrega nada propio — por eso no tiene sentido sacar uno y dejar el otro.
8. **El reparto de modelos** es el eslabón más débil: sale de la memoria de Axel, y el 15% de Fable en Copiloto y Envía un Lorito es directamente una suposición.

Si alguna vez hay que recortar la ficha, el orden de salida es de abajo hacia arriba: primero el reparto de modelos, no el dólar.

## 📚 De dónde salen las descripciones

Las de los cuatro productos del Universo Loro están escritas leyendo el código, no la landing:

| Ficha | Repo | Deploy |
|---|---|---|
| Copiloto de Entrevistas | `axellaban/loro` (ruta `/copiloto` → `/app`) | loreado.vercel.app/copiloto |
| Simulacro de Entrevistas | `axellaban/loro` (ruta `/mock` → `/simulador`) | loreado.vercel.app/mock |
| Envía un Lorito | `axellaban/Enviaunloro` | enviaunlorito.vercel.app |
| Loro Run | `axellaban/juego-fitness` | el-loro-corre.vercel.app |
| Arquitectura Transformer | `axellaban/transformer-architecture` (fork) | transformer-architecture.vercel.app |
| Dashboard eCommerce Day 2026 | `axellaban/eday-argentina-2026-eCommerce-StartUp-Competition` | eday-2026-argentina-demo-day.vercel.app |
| GTA XI · Conurbano | `axellaban/GTA`, **rama `conurbano`** (no `main`) | gta-6-conurba.vercel.app |
| Almost Real Street Fighter | `axellaban/almost-real-street-fighter` (fork) | almost-real-street-fighter.vercel.app |
| Habita IA | `axellaban/amoblaia` | www.habitaia.app |
| TurnIA Salud | `axellaban/turniasalud` | turniasalud.app |
| Maru Coach | `facundogregorini-lab/maru` | www.marucoach.com |
| Encendé una huellita | `axellaban/Encende-una-huellita` | encende-una-huellita.vercel.app |

`axellaban/universo-loro` es la página índice que los agrupa. Copiloto y Simulacro son **dos productos distintos** del mismo repo, no dos nombres de lo mismo.

⚠️ **`transformer-architecture` es un fork**, y la ficha ahora lo dice con el campo `nota`. El commit `8fad2fb` importa 91.046 líneas del proyecto original de Peter Gostev; lo de Axel son 7 commits del 13 de septiembre (~1.000 líneas): traducción al español, la narración y una página de diagnóstico.

**"Astra 6" es un modelo, no un proyecto.** El nombre real del proyecto es "Arquitectura Transformer"; GPT-6-Astra es con lo que se construyó — por eso aparece en `modelos` y no en `titulo`.
