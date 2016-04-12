En esta página se recopilan las decisiones ya tomadas.

### Datasets prioritarios

[Enlace a la lista](https://github.com/codeforspain/datos/wiki/Proyecto-%E2%80%93-Datasets-prioritarios)

### Formatos y estándares a seguir

Vamos a tener los datos en los siguientes formatos:

* CSV
* JSON
   * [Convención de nombres, campos](https://project-open-data.cio.gov/v1.1/schema/)
* GeoJSON – Para datos geográficos
   * Consideraremos ofrecerlo también en TopoJSON.
   * Se ha descartado inicialmente Shapefile por ser un formato propietario. Si hay demanda, habrá que considerar tenerlos en ese formato también.

En un futuro consideraremos tenerlos en otros formatos y/o ofrecer una API o SparQL para acceder directamente a los mismos.

Fuente original de las recomendaciones: http://dataprotocols.org/

[Hilo de discusión](https://github.com/codeforspain/datos/issues/7)

### Licencia de las fuentes

Solo usaremos aquellas fuentes que permitan la redistribución de sus datos. Para aquellas fuentes que no lo permitan, intentaremos hablar con sus propietarios para que nos den permiso de redistribución.

[Hilo de discusión](https://github.com/codeforspain/datos/issues/10)

### Reformatear vs enlazar

Si la fuente original está en los formatos estándar, enlazaremos; si no, reformatearemos. Esto lo tendremos que decidir caso por caso para tener claro qué consideremos una fuente como válida.

[Hilo de discusión](https://github.com/codeforspain/datos/issues/8)

### Actualización de los datos

Si reformateamos los datos de una fuente, vamos a pedir el script documentado para poder volver a ejecutarlo y reformatear los datos actualizados. No nos servirán solo los datos reformateados, necesitamos comprobar que el proceso es correcto y que se pueda volver a ejecutar en un futuro.

[Hilo de discusión](https://github.com/codeforspain/datos/issues/9)


### Enlaces interesantes compartidos en los debates

* W3C working draft [Publishing Open Government Data](https://www.w3.org/TR/gov-data/)
* [10 principios de datos abiertos para administraciones] (http://sunlightfoundation.com/policy/documents/ten-open-data-principles/)
* [Buenas prácticas de Code For America](https://www.codeforamerica.org/practices/open/open-data/#publishing) 
* [Niveles de certificación de datos abiertos de la OpenDataInstitute] (https://certificates.theodi.org/en/about/badgelevels) que aconsejan diferentes niveles de calidad de datos.
* [OpenData HandBook](http://opendatahandbook.org/)
