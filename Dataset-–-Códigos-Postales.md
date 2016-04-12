**Responsable**: @fesja


Info:

- Coordenadas (latitud y longitud)
- Con ciudades y barrios
- GeoJSON
- Actualizado al menos cada año

@jalbertoroman
> CartoCiudad proporciona los códigos postales que provienen de correos.

Nota: Por si os sirve el curro de la semana pasada:

CartoCiudad son 28 GB descomprimido. Se descarga por provincias y dentro de cada carpeta provincia hay un shapefile llamado CODIGO_POSTAL. 
Para unir todas los shapefiles de cada provincias hay que renombrar cada uno, para que tengan nombres distintos. No se pueden unir en uno solo de otra manera sin hacer un script, vamos que yo sepa... 
Propongo crear un script para renombrar los archivos o un para hacer el merge.

El shapefile de toda España lo podéis encontrar aquí, por si os hace falta: https://dl.dropboxusercontent.com/u/1442140/codigos-postales-ES.zip

Para convertir de shp a geojson: http://ben.balter.com/2013/06/26/how-to-convert-shapefiles-to-geojson-for-use-on-github/

El geojson de los códigos postales de España: https://dl.dropboxusercontent.com/u/1442140/codigos-postale.geojson

Un par de Screenshots de info en QGIS:
![Codigos-Postales-General](https://dl.dropboxusercontent.com/u/1442140/Screenshot%202016-04-12%2013.18.55.png)
![Codigos-Postales-Detalle](https://dl.dropboxusercontent.com/u/1442140/Screenshot%202016-04-12%2013.19.42.png)
