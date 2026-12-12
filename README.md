# Visor Navegando Progreso · Fase II

Visor web (Leaflet) del proyecto Navegando Progreso, La Guajira. Parte del visor de shapes previo (25 capas base) e incorpora:

| Capa | Fuente | Registros |
|---|---|---|
| Embarcaciones | KMZ *Embarcaciones y Organizaciones de Pescadores Navegando Progreso Fase II* | 177 |
| Organizaciones de pescadores | mismo KMZ (con NIT) | 99 |
| Actividades Navegando Progreso | shape `actividades_navegando_progreso` (MAGNA Origen Nacional → WGS84) | 136 fotos en 44 eventos |

- Las actividades se agrupan por evento (actividad + fecha + participante + ubicación); el número de fotos queda en `N_FOTOS` y los nombres en `FOTOS`.
- Los iconos de embarcaciones (`icons/bote.png`) y organizaciones (`icons/casa.png`) son los del KMZ.
- Buscador: escribe un nombre de embarcación, organización o actividad para ir directo a ella.

## Publicar en GitHub Pages
1. Sube el contenido de esta carpeta a la raíz de un repositorio.
2. Settings → Pages → Branch `main` / root.

## Probar en local
`python -m http.server` y abrir http://localhost:8000 (con doble clic el navegador bloquea la carga de datos).

## Actualizar datos
Reemplaza `data/Embarcaciones.geojson`, `data/Organizaciones.geojson` o `data/Actividades.geojson` y ajusta `count` en `data/layers.json`.
