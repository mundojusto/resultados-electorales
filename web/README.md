# Web de visualización · M+J

App estática (React + Vite + TypeScript + Leaflet) para explorar los resultados
electorales de M+J por **comunidad autónoma, provincia y municipio**, en formato
**listado** y **mapa**.

## Desarrollo

```bash
cd web
npm install
npm run dev      # http://localhost:5173
```

`npm run dev` y `npm run build` ejecutan antes `scripts/copiar-datos.mjs`, que
copia los JSON de [`../resultados-oficiales-procesados/`](../resultados-oficiales-procesados)
a `public/datos/` y genera un `index.json` con las elecciones disponibles y un
`historico.json` (serie cronológica por tipo de proceso con los votos agregados
por comunidad autónoma, para la vista de histórico). Por eso `public/datos/`
está en `.gitignore`: la **fuente de verdad** son los JSON procesados del
repositorio.

## Build de producción

```bash
npm run build    # genera dist/ (sitio estático)
npm run preview  # sirve dist/ localmente
```

`vite.config.ts` usa `base: "./"`, así que `dist/` funciona en cualquier hosting
estático (incluido GitHub Pages en un subpath).

## Tests, lint y type-check

```bash
npm run lint       # eslint
npm run typecheck  # tsc -b
npm test           # vitest (tests de src/data.ts)
```

Se ejecutan automáticamente en cada Pull Request junto con el build, mediante
[`../.github/workflows/ci.yml`](../.github/workflows/ci.yml).

## Cómo funciona

La app tiene estas vistas (pestañas en la cabecera):

- **Resultados electorales**: una elección concreta, en listado y mapa. Es la
  vista que se abre por defecto (sin hash) y también se enlaza con `#resultados`.
- **Histórico** (`src/components/PanelHistorico.tsx`): evolución del número de
  votos (o % sobre válidos) a M+J a lo largo del tiempo, **configurable por tipo
  de proceso electoral** (Congreso, Parlamento europeo, Cabildos…) y **por
  comunidad autónoma** (o total nacional). Dibuja un gráfico de barras (SVG, sin
  dependencias) más una tabla, a partir de `historico.json`.

- **Avales 29-N** (`src/avales/`): página informativa para la recogida de
  avales de las generales del 29 de noviembre (calendario con cuenta atrás,
  mapa y ficha por provincia, escenarios de esfuerzo, guía y preguntas
  frecuentes). Ya no aparece en la portada: se llega desde el botón «Avales y
  calendario 29-N (archivo)» del pie o con `#avales` (el histórico, con `#historico`). Los datos por provincia están en
  `src/avales/provincias-29n.json`; el mínimo legal y los objetivos se calculan
  a partir del censo. Para publicar recuentos, marcar las provincias elegidas o
  activar el enlace de Boreal, basta con rellenar en ese JSON `seleccionada`,
  `avales_papel`, `avales_boreal`, `estado` y `url_boreal`: al fusionar en
  `main` la web se republica sola. Las hojas de firmas oficiales (modelo C.2,
  una por idioma) están en `public/avales/`.

- **Listas y calendario 29-N** (`src/avales/PanelListas.tsx`, cálculos en
  `src/avales/listas.ts`): instrucciones generales para las sedes. Incluye el
  calendario día a día con el próximo plazo, los requisitos para ir en una
  lista, las personas necesarias por provincia (mapa, ficha y tabla), las
  funciones que nombra cada sede, las tareas semanales con casillas (se guardan
  solo en el navegador), las figuras electorales, el dinero, las prohibiciones y
  lo que se envía a la Comisión. Se enlaza con `#listas`. Las personas
  necesarias se calculan a partir de los escaños (Congreso + 2 × Senado, más dos
  suplentes recomendados). El seguimiento por provincia se rellena en el mismo
  `provincias-29n.json` (`personas_confirmadas`, `aceptaciones_recibidas`,
  `mujeres`, `hombres`, `cabeza_lista_congreso_confirmada`,
  `representante_designado`, `administrador_designado`, `fecha_presentacion`,
  `proclamada`), siempre con cifras agregadas: ni nombres ni documentos.

### Exploración por territorio

- **Datos**: se cargan los JSON de M+J por municipio y se agregan en cliente por
  CCAA / provincia / municipio (`src/data.ts`).
- **Listado** (`src/components/PanelLista.tsx`): tabla con drill-down
  España › CCAA › provincia › municipios.
- **Mapa de provincias** (`src/components/MapaProvincias.tsx`): coropleta con
  Leaflet y `public/geo/provincias.geojson` (códigos INE), coloreada por votos o
  % sobre válidos. Al hacer clic en una provincia se entra en su mapa municipal.
- **Mapa de municipios** (`src/components/MapaMunicipios.tsx`): al seleccionar
  una provincia se carga **bajo demanda** `public/geo/municipios/<CPRO>.json` y
  se dibuja la coropleta de sus municipios (join por código INE `CUMUN`).

### Contornos de municipios

Los ~8.000 municipios se reparten en 52 ficheros (uno por provincia, ~50–200 KB)
en `public/geo/municipios/`, y solo se descarga el de la provincia que se abre.
Se generan con [`scripts/generar-municipios.sh`](scripts/generar-municipios.sh)
a partir de las secciones censales del INE (disueltas por municipio, simplificadas
y divididas por provincia). Solo hay que reejecutarlo si cambian los límites
municipales.

## Despliegue

El workflow [`../.github/workflows/desplegar-web.yml`](../.github/workflows/desplegar-web.yml)
publica en GitHub Pages. De momento es **manual** (hosting por decidir).
