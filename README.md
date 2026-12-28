# GNC Route — versión 1.3

Aplicación web para localizar estaciones de Gas Natural Comprimido (GNC).

## Novedades de la versión 1.3
- Geolocalización con mensajes diferenciados si el permiso está denegado, el GPS falla o se agota el tiempo de espera.
- El mapa se centra inmediatamente en la ubicación o destino recibido.
- Radio de búsqueda seleccionable: 30 km o 60 km; al cambiarlo se repite la búsqueda.
- Consulta combinada de MITECO y OpenStreetMap, con varios servidores Overpass de respaldo.
- Búsqueda desde enlaces de Waze que incluyan coordenadas; si el enlace solo contiene un token o no permite extraer el destino, permite escribir una población o dirección y localizarla.
- Detección de etiquetas OSM `fuel:cng`, `fuel:ngv` y `fuel:NG`; deduplicación de estaciones cercanas.
- Se muestran precio €/kg cuando MITECO lo proporciona, distancia y enlaces a Waze/Google Maps.

## Instalación / actualización en GitHub Pages
1. Descomprime el ZIP.
2. En el repositorio `kq04/GNC-Ruta`, sustituye `index.html` y `README.md` en la raíz.
3. Guarda los cambios con **Commit changes**.
4. Espera a que GitHub Pages publique la actualización y abre `https://kq04.github.io/GNC-Ruta/`.

## Importante
- Para usar el GPS, abre la web mediante HTTPS y concede permiso de ubicación al navegador.
- Un enlace de Waze que solo incluya un token privado no expone necesariamente las coordenadas. En ese caso la app pide el destino manualmente. Esta versión busca estaciones alrededor del destino, no a lo largo de toda la geometría de la ruta.
- MITECO y Overpass son servicios externos: pueden tardar, limitar peticiones o no responder temporalmente.
- La presencia de una estación en el mapa no confirma que esté abierta ni que el surtidor tenga GNC disponible en ese momento.
- La app no integra directamente REPOSTAgyh porque no se dispone de una API pública documentada para su consulta automática.
