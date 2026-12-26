# GNC Route

Primera versión web móvil para localizar estaciones GNC registradas en OpenStreetMap.

## Contenido
- `index.html`: aplicación web.
- Mapa Leaflet + OpenStreetMap.
- Geolocalización del navegador.
- Consulta de estaciones etiquetadas como `fuel:NG=yes` mediante Overpass API.

## Importante
Esta versión es un prototipo. OpenStreetMap puede tener datos incompletos y no confirma si una estación está abierta, averiada o suministrando GNC en tiempo real. La opción de enlace Waze recoge el enlace, pero todavía no analiza el trazado de la ruta.

## Publicación
Sube `index.html` y `README.md` a la raíz del repositorio GitHub. Para probar geolocalización, abre la web mediante HTTPS (por ejemplo, GitHub Pages); los navegadores normalmente exigen HTTPS para permitir GPS.

## Dependencias externas
- Leaflet 1.9.4 (CDN)
- OpenStreetMap tiles
- Overpass API
