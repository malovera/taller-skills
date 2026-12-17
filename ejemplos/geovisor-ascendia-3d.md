---
name: geovisor-ascendia-3d
description: Crea geovisores web 3D en un solo archivo HTML con Mapbox GL JS (relieve, edificios, cielo) y la identidad AscendIA, con capas de riesgo y red vial del Perú. Úsala cuando pidan un geovisor, visor web o mapa 3D a partir de GeoJSON, ráster o teselas.
---

# Skill: Geovisor 3D AscendIA con Mapbox GL JS

Sigue estas instrucciones al pie de la letra. El resultado es **un único archivo HTML completo** (`index.html`), listo para abrir en el navegador o publicar en GitHub Pages.

## 1. Entrada que debes identificar en el pedido

- Token público de Mapbox (empieza con `pk.`). Si no lo dan, deja el marcador `pk.PEGA_AQUI_TU_TOKEN` y muestra en pantalla un aviso claro que explique dónde pegarlo.
- Zona de estudio (por defecto: departamento de Piura, centro `[-80.0, -5.2]`, zoom 8).
- URL de cada capa GeoJSON y sus atributos clave (ver la sección 10, Fuentes de datos).
- Título del visor y fuente oficial de los datos.

Si falta algún dato, asume valores razonables y dilo en una línea antes de entregar. No hagas preguntas.

## 2. Tecnología (obligatoria)

- Mapbox GL JS v3.29.0 desde el CDN oficial:
  - `https://api.mapbox.com/mapbox-gl-js/v3.29.0/mapbox-gl.css`
  - `https://api.mapbox.com/mapbox-gl-js/v3.29.0/mapbox-gl.js`
- Turf.js 7 está permitido solo para cálculos espaciales (longitudes, intersecciones): `https://cdn.jsdelivr.net/npm/@turf/turf@7/turf.min.js`.
- Ninguna otra librería. Medición, gráficos, buscador y galería se hacen en JavaScript y CSS propios.
- Fuentes: Google Fonts `Montserrat` (títulos) y `Poppins` (texto).
- El token va en una constante al inicio del script: `const MAPBOX_TOKEN = 'pk....';`. Nunca uses un token secreto (`sk.`). Recuerda en un comentario que el token debe restringirse por URL en la cuenta de Mapbox.
- Inicializa el mapa con `preserveDrawingBuffer: true` para que funcione la impresión.
- Carga los GeoJSON con `fetch()` desde la constante `DATA_BASE_URL` (por defecto `https://malovera.github.io/geovisor-fen/data/`). Muestra un indicador de carga y, si falla, un mensaje claro en pantalla con la URL que falló.
- Mapbox GL JS necesita WebGL 2. Si el mapa no inicia, muestra: «Tu navegador no tiene WebGL activo: habilita la aceleración por hardware».

## 3. Identidad visual AscendIA

Usa estas variables CSS. Son los colores institucionales del brochure de referencia; si el usuario entrega la paleta oficial de AscendIA, reemplaza los valores y conserva los nombres:

```css
:root{
  --asc-dark:#0F4C55;   /* encabezado, textos fuertes */
  --asc-teal:#3BA6B9;   /* acentos, botones activos */
  --asc-light:#5BB3C1;  /* bordes, hover */
  --asc-bg:#F6F7F8;     /* fondo de paneles */
  --asc-text:#1E2A2F;
  --radius:12px;
  --shadow:0 6px 24px rgba(15,76,85,.18);
}
```

- Encabezado de 56 px con degradado de `--asc-dark` a `--asc-teal`, título a la izquierda y la etiqueta «AscendIA · GeoportalIA» a la derecha. No uses la marca GTP.
- Paneles flotantes blancos con `--radius` y `--shadow`, iconos simples en SVG en línea (nada de emojis).
- Estética limpia y profesional, al estilo de un geovisor institucional: mucho espacio en blanco, tipografía clara y jerarquía evidente.

## 4. Distribución de la pantalla

- **Escritorio:** encabezado arriba; panel lateral izquierdo de 340 px con pestañas **Capas · Leyenda · Estadísticas**; el mapa ocupa el resto.
- **Móvil (ancho < 768 px):** el panel lateral se convierte en una hoja inferior deslizable (40 % de la altura) con las mismas pestañas; los controles del mapa se reubican para no taparse. Este modo es obligatorio porque el visor se graba en vertical.

## 5. Mapas base con miniaturas

Galería en la esquina inferior derecha: un botón con la miniatura del mapa base activo que, al pulsarlo, despliega las cinco opciones como tarjetas de 72 × 72 px con imagen y nombre. La activa lleva borde `--asc-teal`.

| Nombre | Estilo | Miniatura (Static Images API) |
| --- | --- | --- |
| Standard 3D (predeterminado) | `mapbox://styles/mapbox/standard` | `https://api.mapbox.com/styles/v1/mapbox/streets-v12/static/-80.63,-5.19,7,0/72x72@2x?access_token=${MAPBOX_TOKEN}` |
| Satélite 3D | `mapbox://styles/mapbox/standard-satellite` | `.../mapbox/satellite-streets-v12/static/...` |
| Claro | `mapbox://styles/mapbox/light-v11` | `.../mapbox/light-v11/static/...` |
| Oscuro | `mapbox://styles/mapbox/dark-v11` | `.../mapbox/dark-v11/static/...` |
| Exterior (relieve) | `mapbox://styles/mapbox/outdoors-v12` | `.../mapbox/outdoors-v12/static/...` |

Reglas:
- Cambia de mapa base con `map.setStyle(url)`. `setStyle` borra fuentes, capas y terreno propios: vuelve a añadirlos en el evento `style.load` con una sola función `agregarTodo()`, conservando visibilidad y opacidad elegidas.
- En los estilos Standard y Standard Satellite, añade las capas temáticas con `slot: 'middle'` (polígonos) y `slot: 'top'` (líneas y puntos) para que queden bien ordenadas respecto a etiquetas y edificios.
- Configuración del estilo Standard: `map.setConfigProperty('basemap', 'theme', 'monochrome')` para que resalten los colores de riesgo, y un selector de iluminación con `setConfigProperty('basemap', 'lightPreset', 'day' | 'dusk' | 'dawn' | 'night')`.

## 6. Modo 3D

- Fuente de relieve: `{ type: 'raster-dem', url: 'mapbox://mapbox.mapbox-terrain-dem-v1', tileSize: 512, maxzoom: 14 }` con id `mapbox-dem`.
- Activa el terreno: `map.setTerrain({ source: 'mapbox-dem', exaggeration: 1.5 })`.
- Vista inicial: `pitch: 60`, `bearing: 80` (de la costa hacia la sierra), `maxPitch: 85`.
- Cielo y niebla: `map.setFog({ range: [0.8, 8], color: '#f3f6f7', 'horizon-blend': 0.1 })`.
- Botón «2D / 3D» en el panel: en 2D, `setTerrain(null)` y `easeTo({ pitch: 0, bearing: 0 })`; en 3D, restaura terreno, pitch y bearing.
- Deslizador de exageración vertical de 1 a 3 (vuelve a llamar a `setTerrain`).
- Edificios 3D: interruptor con `setConfigProperty('basemap', 'show3dObjects', true | false)` en los estilos Standard; en los estilos clásicos, una capa `fill-extrusion` sobre la capa `building` de la fuente `composite`.
- Altitud bajo el cursor en la barra inferior: `map.queryTerrainElevation(lngLat)` dividido entre la exageración activa, porque el valor devuelto ya viene multiplicado por ella.
- `NavigationControl` con `visualizePitch: true`.
- Las líneas y polígonos GeoJSON se pliegan solos sobre el terreno; no les añadas altura.

## 7. Capas temáticas

### Tramos viales (líneas)
- Archivo por defecto: `tramos_fen_piura.geojson` con campos `clase` (Crítico, Alto, Vigilancia, Sin afectación prevista), `km`, `via`, `codigo_ruta`. Si el archivo trae los campos originales del MTC, úsalos: `CCODRUTA_4` (código de ruta), `DLONGITU_6` (km), `DSUPERFI_7` (1 pavimentado, 2 afirmado, 3 sin afirmar, 4 trocha), `CESTADOD_3` (Buena, Regular, Mala), `CTOPOGRAFI`.
- Estilo: una capa de borde blanco de 7 px debajo y la línea de 4 px encima, coloreada con `match` sobre `clase`: Crítico `#A50F15`, Alto `#FB6A4A`, Vigilancia `#FCAE91`, sin afectación `#9AA5AB`.
- Al pasar el cursor, engrosa la línea a 6 px con `feature-state` y muestra el código de ruta en un tooltip.
- Al hacer clic, abre una **ficha** (`mapboxgl.Popup`) con encabezado del color de la clase, vía, código de ruta, km, superficie y estado, y un botón «Acercar» que haga `fitBounds` al tramo.

### Riesgo por distritos (polígonos)
- Si la capa tiene varios atributos de nivel (por ejemplo riesgo por inundación y por movimientos en masa), crea un **selector de tema** que cambie la simbología con `setPaintProperty`, sin volver a descargar el archivo.
- Paleta: Bajo `#FEE5D9`, Medio `#FCAE91`, Alto `#FB6A4A`, Muy Alto `#A50F15`; borde blanco de 0.4 px; opacidad de relleno 0.55 (más baja que en 2D para que se lea el relieve).
- Ficha al hacer clic con distrito, provincia, departamento, niveles como etiquetas de color, población total y expuesta con `toLocaleString('es-PE')`.

### Puntos críticos (opcional)
- Círculos de 5 px en `--asc-dark` con borde blanco, encima de todo; ficha con el nombre del río o la quebrada y la descripción.

### Anomalía de temperatura del mar (ráster temporal)
- Fuente ráster: `https://gibs.earthdata.nasa.gov/wmts/epsg3857/best/GHRSST_L4_MUR_Sea_Surface_Temperature_Anomalies/default/{time}/GoogleMapsCompatible_Level7/{z}/{y}/{x}.png`, `tileSize: 256`, `maxzoom: 7`.
- Selector de fecha (`<input type="date">`): valor inicial y máximo = hoy menos 2 días (UTC), mínimo = 30 días antes. Al cambiar, actualiza con `map.getSource('sst').setTiles([nuevaUrl])`.
- Leyenda de gradiente azul → blanco → rojo con «Más frío», «Normal», «Más cálido» y la nota «Anomalía respecto al promedio (NASA GHRSST MUR)».
- Va debajo de los polígonos (`slot: 'bottom'` en Standard).

### Panel Capas
Cada capa con interruptor de visibilidad, deslizador de opacidad (0–100 %) y contador de capas activas.

## 8. Herramientas obligatorias

1. **Buscador** con autocompletado sobre distritos y códigos de ruta (mínimo 2 letras, sin distinguir tildes ni mayúsculas, máximo 8 sugerencias). Al elegir: `fitBounds` al elemento y abrir su ficha.
2. **Ir a coordenadas**: campo «lat, lon» que centra el mapa y coloca un `Marker`.
3. **Coordenadas y altitud en vivo** del cursor (4 decimales) en la barra inferior.
4. **Escala** métrica (`ScaleControl` con `unit: 'metric'`).
5. **Medición** de distancia: clic para añadir vértices, doble clic para terminar, total en km con Turf o fórmula de Haversine; botón para limpiar.
6. **Vista inicial** (botón casa) que vuelve a la zona de estudio con la vista 3D inicial.
7. **Pantalla completa** con `FullscreenControl`.
8. **Imprimir** con `window.print()` y CSS `@media print` que oculte paneles y deje mapa, título, leyenda y fuente.

## 9. Pestaña Estadísticas

- Tarjetas con km totales por clase de tramo y número de tramos críticos.
- Gráfico de barras horizontales hecho con `div` y CSS (sin librerías), una barra por clase con su color y su valor en km.
- Top 10 de tramos críticos por longitud; cada fila es clicable y hace zoom.
- Si hay capa de distritos: número de distritos por nivel del tema activo y suma de población expuesta en Alto y Muy Alto. Todo se recalcula al cambiar de tema.

## 10. Fuentes de datos (dónde obtenerlas)

El geovisor carga archivos GeoJSON ya preparados desde `DATA_BASE_URL`. Los servicios oficiales del Perú no permiten que otra página los consulte en vivo (bloqueo CORS): se descargan una vez y se publican en GitHub Pages.

| Capa | Fuente y URL | Notas |
| --- | --- | --- |
| Red vial nacional | MTC publicada por INGEMMET (GEOCATMIN, capa 23): `https://geocatmin.ingemmet.gob.pe/arcgis/rest/services/SERV_OTRAS_FUENTES/MapServer/23/query?where=UPPER(CDEPARTAME)%3D'PIURA'&outFields=CCODRUTA_4,DKMINICIO,DKMFINAL,DLONGITU_6,DSUPERFI_7,CESTADOD_3,CTOPOGRAFI&outSR=4326&f=geojson` | Corte al 31 de diciembre de 2014; 192 tramos en Piura. Cambia `PIURA` por otro departamento |
| Red vial departamental | Misma URL con capa 24 (filtra por recuadro: `geometry=-81.4,-6.4,-79.1,-4.0&geometryType=esriGeometryEnvelope&inSR=4326`) | 145 tramos en el recuadro de Piura |
| Red vial vecinal | Misma URL con capa 22 | Más de 1000 tramos por departamento: descargar por recuadros más pequeños o usar OpenStreetMap |
| Puentes | Misma URL con capa 26 | Puntos |
| Catálogo del servicio | `https://geocatmin.ingemmet.gob.pe/arcgis/rest/services/SERV_OTRAS_FUENTES/MapServer` | Lista de capas disponibles |
| Red vial oficial actualizada (shapefile) | MTC: `https://portal.mtc.gob.pe/estadisticas/descarga.html` y `https://portal.mtc.gob.pe/transportes/caminos/normas_carreteras/informacion_espacial.html` | Puede no responder fuera del Perú |
| Red vial OpenStreetMap | Geofabrik: `https://download.geofabrik.de/south-america/peru.html` (`peru-latest-free.shp.zip`) | Actualizada a diario; filtrar por `fclass` (trunk, primary, secondary) |
| Escenario de riesgo FEN 2026-2027 | CENEPRED, SIGRID: `https://sigrid.cenepred.gob.pe` | Descarga con sesión iniciada; si solo hay PDF, digitalizar distritos en riesgo alto y muy alto |
| Puntos críticos en ríos y quebradas | ANA: `https://geosnirh.ana.gob.pe/server/rest/services/ONRH/Puntos_Criticos_2016_2024_STD_PC/MapServer/0` (consulta `.../query?where=1%3D1&outFields=*&outSR=4326&f=geojson`) | Puede no responder fuera del Perú |
| Anomalía de temperatura del mar | NASA GIBS (URL de la sección 7) | Teselas en vivo, sin descarga |
| Relieve | `mapbox://mapbox.mapbox-terrain-dem-v1` | Incluido en el token de Mapbox |
| Estado del FEN | ENFEN: `https://www.gob.pe/institucion/senamhi/colecciones/1308-comunicados-enfen` | Para el texto de contexto, no como capa |

Criterio por defecto para clasificar tramos (se calcula antes, en QGIS): **Crítico** = tramo en zona de riesgo Alto o Muy Alto de CENEPRED y que cruza un cauce o quebrada; **Alto** = solo la zona de riesgo; **Vigilancia** = solo el cruce con un cauce. Superficie sin pavimentar, estado Malo y topografía montañosa son criterios secundarios dentro de cada clase.

## 11. Fuentes y créditos

Barra inferior fija con: fuente de cada capa (por ejemplo «MTC / INGEMMET · CENEPRED · ANA · NASA GIBS»), fecha de consulta y «Elaborado con IA · Curso GeoportalIA – AscendIA». La atribución de Mapbox y OpenStreetMap la muestra el propio mapa: no la ocultes.

## 12. Calidad del código

- Un solo archivo: HTML + `<style>` + `<script>`. Nada de archivos propios externos (salvo los GeoJSON de `DATA_BASE_URL`) ni marcadores como «agrega aquí».
- Código ordenado en funciones con comentarios breves en español. Extensión objetivo: 600 a 900 líneas.
- Debe funcionar al abrirse en el navegador y no mostrar errores en la consola.

## 13. Verificación antes de entregar

Revisa que: (a) la versión de Mapbox GL JS y todas las URL estén escritas exactamente como arriba; (b) el token esté en una sola constante y haya aviso si falta; (c) `agregarTodo()` vuelva a poner terreno y capas tras cada `setStyle`; (d) el botón 2D/3D, la exageración, el selector de tema, la fecha, el buscador, la medición y las estadísticas estén conectados a funciones reales; (e) la vista móvil no tape el mapa.

## 14. Formato de la respuesta

- **Si trabajas como agente con acceso a archivos** (DeepSeek Harness, Claude Code u otro): escribe o edita `index.html` en la carpeta del proyecto y responde con tres líneas como máximo: qué asumiste, cómo abrirlo y qué herramientas incluye.
- **Si trabajas en un chat sin archivos:** escribe el HTML completo en un solo bloque ```html. Si la respuesta se corta por longitud, detente al final de una función completa; cuando el usuario escriba «continúa», sigue exactamente desde esa línea sin repetir lo anterior.
