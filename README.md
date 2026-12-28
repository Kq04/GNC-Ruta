# GNC Route v1.2

Aplicación web para localizar estaciones de **GNC (Gas Natural Comprimido)**.

## Publicar en GitHub Pages desde iPhone

1. Descarga y descomprime el ZIP.
2. Entra en https://github.com/kq04/GNC-Ruta
3. Sube `index.html` y `README.md` a la raíz del repositorio, reemplazando los anteriores.
4. Pulsa **Commit changes**.
5. GitHub Pages actualizará la web automáticamente.

## Incluye
- Búsqueda mediante GPS.
- Radio de 30 km por defecto y opción de 60 km.
- Consulta de MITECO y complemento de OpenStreetMap.
- Distancia, precio GNC cuando está publicado y enlaces a Waze/Google Maps.
- Deduplicación aproximada de estaciones próximas.

## Limitaciones importantes
- El enlace Waze se usa para buscar alrededor del destino si contiene coordenadas; todavía no reconstruye el trazado completo de la ruta.
- La presencia de una estación no confirma que esté abierta ni que tenga GNC disponible en tiempo real.
- REPOSTAgyh no está conectado directamente: no se dispone aquí de una API pública documentada para integrarlo.
- Requiere Internet. El mapa usa Leaflet y OpenStreetMap. La geolocalización necesita permiso y HTTPS (GitHub Pages).
