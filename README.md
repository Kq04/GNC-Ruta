# GNC Route v1.4

Aplicación web estática para localizar estaciones de Gas Natural Comprimido (GNC) en España.

## Funciones
- Geolocalización del dispositivo y búsqueda alrededor de la posición actual: 30 km por defecto o 60 km.
- Fuentes: API pública de carburantes del MITECO y OpenStreetMap/Overpass.
- El precio €/kg se muestra cuando la fuente lo publica; una estación sin precio publicado no se descarta si el registro identifica GNC.
- Detección de estaciones OSM etiquetadas con `fuel:cng`, `fuel:ngv`, `fuel:NG`, `fuel:gas` o `compressed_natural_gas`.
- Enlaces para abrir cada estación en Waze o Google Maps.
- Pegado del mensaje compartido de Waze. Extrae el destino del texto, obtiene el GPS actual y calcula una ruta aproximada por carretera mediante OSRM. Busca estaciones OSM y MITECO en un corredor de 10 km alrededor de esa ruta.

## Limitación importante de Waze
Los enlaces compartidos recientes con `a=sd3&token=...` no proporcionan públicamente el trazado completo a una web externa. Por tanto, la búsqueda de ruta de esta versión calcula un recorrido aproximado desde el GPS actual hasta el destino extraído del mensaje. No debe confundirse con el trazado exacto que Waze ha compartido. La app lo indica en pantalla.

## Publicación en GitHub Pages
1. Descomprime el ZIP.
2. En la raíz del repositorio `kq04/GNC-Ruta`, sustituye `index.html` y `README.md`.
3. Haz commit de los cambios.
4. Espera a que GitHub Pages publique la nueva versión.

## Servicios externos
- MITECO: `https://energia.serviciosmin.gob.es/ServiciosRESTCarburantes/PreciosCarburantes/EstacionesTerrestres/`
- OpenStreetMap / Overpass: consultas de estaciones etiquetadas como GNC.
- OSRM demo: cálculo aproximado de ruta por carretera.
- Nominatim: geocodificación del destino.
- Leaflet y teselas OpenStreetMap: visualización del mapa.

La aplicación requiere conexión a internet y permiso de ubicación para las búsquedas GPS y de recorrido. Los servicios públicos pueden limitar peticiones o estar temporalmente indisponibles. La presencia de una estación en el mapa no garantiza que esté abierta ni que el surtidor funcione en ese momento.


## v1.5 – corrección Overpass

Se corrige la consulta de OpenStreetMap: las claves de etiquetas con dos puntos (por ejemplo, `fuel:cng` y `fuel:ngv`) ahora se escriben entre comillas, como exige Overpass QL. Se simplifica la consulta con `nwr`, se amplía el timeout y se muestra más detalle si el servidor devuelve un error. En MITECO se conserva la estación cuando el campo específico de GNC existe aunque no tenga precio publicado; el precio solo se muestra si es numérico y mayor que cero.

La consulta externa no se ha podido probar en directo desde el entorno de creación; debe validarse en el iPhone tras publicar la versión.
