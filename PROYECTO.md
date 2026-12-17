# Taller de skills · AscendIA — documento de proyecto

Documento para continuar el proyecto en Claude Code. Reúne el objetivo, el estado actual, las decisiones tomadas y las cinco propuestas de visualización para skills largas.

---

## 1. Objetivo

Crear una herramienta web **fácil, visual y lúdica** para que cualquier persona (no solo programadores) pueda:

1. **Cargar** una skill de Claude (un archivo `SKILL.md`: instrucciones en texto plano con un formato).
2. **Entenderla de un vistazo**: ver su flujo (pasos, decisiones, secciones) como algo visual, no como texto.
3. **Modificarla** de forma agradable: arrastrar, agregar y editar puntos con animaciones, sin escribir Markdown a mano.
4. **Obtener el `SKILL.md` actualizado** listo para copiar.

La herramienta no debe sentirse técnica: debe dar gusto usarla. La traducción de lo visual al texto tiene que verse (para que se entienda la relación), pero sin que el texto ocupe la pantalla, porque el usuario casi nunca lee la skill completa.

### Público

- Nace en el contexto de **AscendIA** (cursos de mapas digitales e interactivos: geógrafos, ingenieros geógrafos, analistas, desarrolladores, administradores).
- Pero la herramienta es **de uso general**: sirve para revisar cualquier skill, no solo las de mapas.
- Marca visible: **AscendIA** (nunca GTP).
- Idioma de la interfaz: **español**.

---

## 2. Estado actual

### Dónde está

- **Repositorio:** `https://github.com/malovera/taller-skills` (rama `main`). Hoy es **privado**.
- **Versión pública prevista:** `https://malovera.github.io/taller-skills/`. Pendiente: hacer público el repositorio (Settings › General › Danger zone › Change visibility) y activar Pages (Settings › Pages › rama `main`, carpeta raíz).
- **Versión personal en Claude** (artefacto de claude.ai): igual al `index.html` del repositorio, pero dentro de Claude además tiene una barra para **pedir cambios a Claude por voz o por escrito**. Fuera de Claude esa barra se oculta sola.

### Archivos

| Archivo | Qué es |
| --- | --- |
| `index.html` | Toda la herramienta en un solo archivo (HTML + CSS + JS, sin build). **No modificar al prototipar las vistas nuevas**: es la versión estable. |
| `README.md` | Descripción corta. |
| `PROYECTO.md` | Este documento. |
| `ejemplos/geovisor-ascendia-3d.md` | Skill larga real usada como caso de prueba (ver sección 5). |

### Qué hace hoy `index.html`

- **Ficha de la skill** arriba: nombre y descripción (frontmatter) editables. Un aviso indica si la descripción dice “cuándo usarla” (por ejemplo «Úsala cuando…»), porque Claude decide con ella si activa la skill. El campo crece solo con el texto.
- **El recorrido** (vista principal): la skill se dibuja como un sendero que serpentea de izquierda a derecha y baja por filas.
  - Cada `##` sección es una **franja/zona** con su nombre (el nombre se coloca en el lado opuesto al que entra el sendero, para no cruzarse).
  - Cada paso numerado es un **pin** con número; las decisiones («Si…, entonces…») son **cruces** en rombo con un cartel de desvío encima; las notas y los bloques de código tienen su propio pin.
  - Marcadores de **Inicio** y **Entrega/bandera** al principio y al final.
  - Botones **+** a mitad de cada tramo del sendero para insertar ahí (menú: paso, decisión, nota, plantilla, nueva sección) con explosión de confeti.
  - **Arrastrar** un pin lo reordena; las demás paradas se acomodan con transición elástica.
  - **Tocar** un pin abre un editor flotante (en celular, hoja inferior) con cambio de tipo, Quitar y Listo.
- **Recorrer como Claude**: un marcador camina por el sendero, se detiene en cada parada y explica en un globo qué hace ahí (en las decisiones: «Si es así, me desvío… si no, sigo la ruta»).
- **Traductor** (franja fija abajo): escribe con efecto de máquina de escribir la línea del `SKILL.md` que generó el último cambio.
- **Cajón lateral “Ver texto”**: el `SKILL.md` completo con líneas resaltadas (al pasar por un pin se marcan sus líneas) y modo **Editar texto** (el mapa se redibuja mientras escribes). “Pegar texto” abre este cajón.
- **Cinco escenarios** (botones encima del mapa); cambian fondo, sendero, forma de los pines, decoraciones **y vocabulario**:

| Escenario | Aspecto | Sección / paso / decisión |
| --- | --- | --- |
| **Cuaderno** (por defecto, neutro) | Papel cuadriculado, sendero punteado negro, pines naranjas | Sección / Paso / Decisión |
| **Relieve** (el de AscendIA) | Curvas de nivel, ruta magenta | Región / Parada / Cruce |
| **Metro** | Cada sección es una línea con color y distintivo L1, L2…; estaciones blancas; transbordos en cápsula; calles, río y parques de fondo | Línea / Estación / Transbordo |
| **Espacio** | Fondo noche, estrellas aleatorias que titilan, nebulosas, planeta con anillos, asteroides, estrella fugaz; pines‑planeta | Sector / Planeta / Agujero de gusano |
| **Parque** | Pasto, sendero de tierra, **pocos árboles y solo en los bordes**, un estanque, dos bancas; paradas como farolitos, bifurcaciones como letreros de madera | Zona / Parada / Bifurcación |

- Otros: ejemplos cargables (resumen de reuniones —el inicial, general—, mapa de calor desde CSV, publicar capa en GeoServer, en blanco), abrir archivo (botón con flecha hacia **arriba**), soltar archivo sobre la página, deshacer/rehacer (Ctrl+Z / Ctrl+Y), copiar `SKILL.md`, recuerda el último estado y el escenario en `localStorage` (`taller-skill`, `taller-tema`).
- Responsivo probado a 1300, 720 y 400 px. En celular el sendero baja por la izquierda con las tarjetas a la derecha.
- Contraste verificado (texto vs. fondo ≥ 4.5:1) en los cinco escenarios, en modo claro y oscuro.

### Cómo está construido (para orientarse en el código)

- `parse(md)` → `{name, description, extra, title, nodes[]}`. Tipos de nodo: `sec`, `step`, `dec` (`kw`, `cond`, `then`), `note`, `code` (`lang`, `text`).
  - `---` frontmatter; `# ` título; `##`–`######` → `sec`; `1.` o `-` → `step` (o `dec` si coincide con «Si/Cuando/If/When … , entonces/then …»); párrafos → `note` (o `dec`); bloques con triple comilla → `code`.
- `ser(state)` → texto normalizado + mapa `nodo → líneas` (para resaltar y para el traductor).
- `layout()` calcula posiciones del sendero (filas en zigzag, K columnas según ancho; 1 columna en celular) y los tramos como curvas Bézier; `drawMap()` reutiliza los elementos por `id` para animar con transiciones CSS.
- `decorate()` dibuja las decoraciones del escenario con aleatoriedad con semilla, evitando pines, etiquetas, cabeceras y el sendero.
- `VOC[tema]` guarda el vocabulario de cada escenario; los temas son variables CSS en `:root[data-t=...]`.
- La barra de Claude usa `window.claude.use('sample')` y `use('dictation')`; solo existen dentro de claude.ai. En GitHub Pages no aparece.

### Limitaciones conocidas del parser

1. **Tablas** Markdown se convierten en una nota larga y truncada (deberían verse como tabla).
2. Las **subsecciones** `###` se aplanan como secciones al mismo nivel que `##` (deberían quedar dentro de su sección).
3. **Listas anidadas** se aplanan como pasos sueltos.
4. Al reescribir, el texto se **normaliza** (numeración, formato de decisiones «Si …, entonces …»): pueden cambiar detalles de formato del original.
5. Con skills largas el recorrido crece demasiado en vertical (ver sección 5): **es el problema principal a resolver ahora.**

---

## 3. Preferencias del usuario (respetarlas)

- **Lúdico y fuera de lo común**, nada de diagramas de flujo formales o “lo que uno espera”.
- **Acabados cuidados**: alineaciones exactas (el + centrado en el sendero), espaciado generoso, flechas de selectores con su margen, iconos correctos (subir archivo = flecha arriba), contraste de botones al cambiar de escenario. Revisar estos detalles antes de dar algo por terminado.
- **El texto de la skill no debe robar espacio**: mostrar la traducción visual→texto de forma compacta.
- Decoraciones **con moderación**: que nunca impidan leer la skill.
- Por defecto, el escenario **más neutro**.
- La versión pública (GitHub Pages) es **solo edición manual**, sin IA (para no gastar créditos). La edición por voz con IA queda solo en la versión personal dentro de Claude.

---

## 4. Cómo trabajar en Claude Code

- No tocar `index.html` (versión estable) al prototipar.
- Crear cada vista nueva en su carpeta, autocontenida y publicable en GitHub Pages:

```text
vistas/
  zoom-niveles/index.html
  ciudad-3d/index.html
  torre-ascenso/index.html
  planeta/index.html
  constelacion/index.html
ejemplos/
  geovisor-ascendia-3d.md
```

- Opcional pero recomendable: extraer `parse()` y `ser()` a `lib/skill.js` para compartirlos entre vistas (y añadir ahí el soporte de tablas, subsecciones y listas anidadas). Si se hace, que `index.html` siga funcionando igual.
- Cada vista debe: cargar el ejemplo largo por defecto, aceptar abrir/pegar/soltar otro `SKILL.md`, permitir al menos editar el texto de un nodo y copiar el `SKILL.md` resultante, y tener un enlace de vuelta a la vista clásica.
- Librerías por CDN con versión fija (por ejemplo Three.js desde cdnjs o jsDelivr). Sin build.
- Probar cada vista a 1300, 720 y 400 px y en modo claro/oscuro; sin errores en consola.
- Agregar en `index.html` (al final, cuando haya vistas listas) un selector discreto «Otras vistas» que enlace a ellas.

---

## 5. Caso de prueba: skill larga

`ejemplos/geovisor-ascendia-3d.md` (168 líneas, unos 15 KB). En la vista actual produce:

- **20 zonas** (14 secciones `##` + 6 subsecciones `###` aplanadas), **57 pasos**, **5 decisiones**, **11 notas**, **1 plantilla**.
- Un mapa de **unos 6.200 px de alto** (≈ 7 pantallas): se pierde la vista de conjunto.
- La tabla de mapas base y la de fuentes de datos quedan como notas truncadas.

Este es el criterio de éxito para las nuevas vistas: **ver esta skill completa y entenderla de un vistazo, y poder llegar a cualquier paso en uno o dos gestos.**

---

## 6. Las cinco propuestas de visualización para skills largas

Ordenadas de la más práctica a la más arriesgada. Idea recomendada: **combinar la 1 (para editar) con la 2 (para la vista general)**. Orden sugerido para prototipar: 2 (ciudad 3D, la más distinta), luego 1, luego 3.

### 6.1 Zoom por niveles (como un geoportal)

- Lienzo infinito con zoom y paneo (rueda, pellizco, arrastre).
- **Nivel lejano:** solo las secciones, como países o regiones con nombre, número de pasos y un color; las decisiones como marcas pequeñas.
- **Nivel medio:** aparecen los pines y el sendero de cada sección.
- **Nivel cercano:** texto completo de cada paso, editable.
- **Minimapa** en una esquina con el recuadro de la vista actual.
- **Buscador** con autocompletado que “vuela” (animación de cámara) hasta el paso.
- Por qué: es el lenguaje natural de un geógrafo (escalas y generalización cartográfica) y escala igual con 10 o 200 pasos.

### 6.2 Ciudad de la skill (3D, Three.js)

- Cada **sección es un edificio** en una cuadrícula de manzanas; **altura = número de pasos** (como una extrusión de Mapbox). Las secciones más pesadas se ven como torres altas (en el caso de prueba: «Capas temáticas» y «Fuentes de datos»).
- Las **decisiones** son pasarelas o puentes entre edificios (o balcones salientes en el piso del paso).
- Calles que conectan los edificios en el orden de la skill: el recorrido de Claude es un vehículo o una persona que va de edificio en edificio.
- Al **tocar un edificio**, la cámara entra/acerca y se ven sus **pisos**, uno por paso, con su texto en etiquetas HTML superpuestas (CSS2DRenderer o similar) para que se lea nítido.
- Cámara orbital con límites; vista inicial isométrica; etiquetas de los edificios siempre legibles.
- Paleta y estilo coherentes con los escenarios (al menos Cuaderno y Relieve).

### 6.3 Torre del ascenso (3D)

- La ruta sube en **espiral** alrededor de una torre; cada **sección es un nivel** con su anillo.
- Desplazarse (scroll) = subir. **«Recorrer como Claude» es un ascensor** que va parada por parada.
- Encaja con el nombre **AscendIA**.
- Las decisiones salen como pequeñas rampas o balcones hacia afuera de la espiral.

### 6.4 Planeta de la skill (3D)

- Las **secciones son continentes** sobre un globo que se gira con el dedo; los **pasos son pines**.
- La cámara **vuela** de pin en pin al recorrer (estilo Google Earth).
- Muy vistoso; cuidar la legibilidad cuando hay muchos pasos juntos (agrupar pines al alejar, como clústeres).

### 6.5 Constelación

- Cada sección es un **cúmulo de estrellas**; las estrellas son los pasos; líneas finas unen los cúmulos en orden.
- Ligera, encaja con el escenario Espacio, escala bien; más decorativa que práctica.

---

## 7. Mejoras pendientes del parser (para todas las vistas)

1. Detectar **tablas** y mostrarlas como tabla (en el editor y en la vista).
2. Mantener la **jerarquía** `##` › `###` (subsecciones dentro de su sección).
3. Conservar **listas anidadas** como sub‑pasos de su paso.
4. Intentar un **round‑trip** más fiel: no reescribir partes que el usuario no tocó.

---

## 8. Primer pedido sugerido para Claude Code

> Lee `PROYECTO.md`. Sin tocar `index.html`, crea `vistas/ciudad-3d/index.html` con la propuesta 6.2 usando Three.js por CDN, cargando por defecto `ejemplos/geovisor-ascendia-3d.md`. Reutiliza `parse()` y `ser()` de `index.html` (extráelos a `lib/skill.js` si conviene). Prueba a 1300, 720 y 400 px, en claro y oscuro, sin errores en consola, y súbelo a `main`.
