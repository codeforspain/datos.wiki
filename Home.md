# :es: Datos abiertos de España :es:

Esta es una lista colaborativa de datos de España. Esperamos vuestra contribución :smile:

En [este artículo podéis ver el origen de esta iniciativa](https://medium.com/@fesja/codeforspain-una-iniciativa-para-mejorar-espa%C3%B1a-programando-9c4c8225d19#.263mvgcox). Buscamos datos que puedan ser reutilizados por otras personas. No queremos volcar la lista entera de datos abiertos de las comunidades, si no solo aquellos datos más comunes (códigos postales, aeropuertos, población, etc). Para contribuir edita esta página y añade el título, descripción y enlace a la fuente. Puede ser un sitio oficial, no oficial o enlace a tu Dropbox o Drive si está compartiendo una fuente que filtraste.

Toda esta lista la tendremos que filtrar para asegurarnos tener todos los datos correctos y en el formato que más nos interese para compartir.

## Debates iniciales

En **[está página del wiki estamos reflejando las decisiones ya acordadas](https://github.com/codeforspain/datos/wiki/Decisiones-tomadas)**.

El primer proyecto de Code For Spain va a ser asegurar que existan [10 datasets con los formatos que requerimos](https://github.com/codeforspain/datos/wiki/Proyecto-%E2%80%93-Datasets-prioritarios). Entra y colabora!

En la pestaña Issues estamos debatiendo los siguientes temas:

* [Requisitos para publicar datos](https://github.com/codeforspain/datos/issues/12)
* [Mejor forma para estar al tanto de lo que se avanza en Code For Spain](https://github.com/codeforspain/datos/issues/14)
* [Experiencias con iniciativas parecidas a esta](https://github.com/codeforspain/datos/issues/11)
* [Datos, bien, pero, ¿y APIs?](https://github.com/codeforspain/datos/issues/15)


## Categorías
- [Regiones administrativas] (#regiones-administrativas)
  * [Comunidades Autonomas](#comunidades-autonomas)
  * [Provincias](#provincias)
  * Diputaciones
  * [Municipios](#municipios)
  * Barrios
  * [Códigos Postales] (#codigos-postales)
  * Comarcas
  * [Regiones censales] (#regiones-censales)
  * [Calles](#calles)

- [Geografía] (#geografia)
  * Cabos
  * Golfos
  * Montañas
  * Picos
  * Parques Naturales
  * Rios
  * [Playas] (#playas)

- [Transporte](#transporte)
  * Autobus
    - Estaciones
    - Líneas
    - Horarios
  * [Tren] (#tren)
    - Estaciones
    - Líneas
    - Horarios
  * Metro
    - Estaciones
    - Líneas
    - Horarios
  * Paradas de Taxi
  * [Estaciones de bici pública] (#estaciones-de-bici-pública)
    - Valencia
  * Carriles bici
  * Aparcamientos públicos (por zonas)
  * Aparacamientos privados

- [Lugares](#lugares)
  * Acuarios 
  * [Aeropuertos] (#aeropuertos)
  * Bancos
  * [Bibliotecas públicas] (#bibliotecas-publicas)
  * Cajeros automáticos
  * Campings
  * Castillos
  * Catedrales
  * Colegios 
  * Comisarías
  * Embajadas
  * Estaciones de Bomberos
  * Estaciones Ski
  * [Estadios] (#estadios)
  * Estancos
  * [Farmacias y Botiquines] (#farmacias-botiquines)
  * Galerías Arte
  * Gimnasios
  * [Gasolineras] (#gasolineras) 
  * Hospitales
  * Museos
  * [Oficinas de Correos] (#oficinas-de-correos)
  * Parkings públicos
  * Pistas padel
  * Pistas tenis
  * Puertos
  * Universidades
  * Zoo

- [Otros](#otros)

## Regiones administrativas

  Esta gema de Ruby tiene información sobre España https://github.com/hexorx/countries

  * ###**Comunidades Autonomas**

    _URL_: http://www.ine.es/daco/daco42/codmun/cod_ccaa.htm

    _Origen_: Instituto Nacional Estadística

    _Última actualización_: 1 Enero 2011
    
    _Formato_: HTML
    
    _Licencia_: [Condiciones generales INE](http://www.ine.es/ss/Satellite?L=0&c=Page&cid=1254735849170&p=1254735849170&pagename=Ayuda%2FINELayout#)

   _Otros enlaces de interés_:
   - Gema de Ruby [INE Places](https://github.com/populatetools/ine-places) para trabajar con autonomías, provincias y municipios.

  * ###**Provincias**

    _URL_: http://www.ine.es/daco/daco42/codmun/cod_provincia.htm

    _Origen_: Instituto Nacional Estadística

    _Última actualización_: 1 Enero 2011
    
    _Formato_: Excel
    
    _Licencia_: [Condiciones generales INE](http://www.ine.es/ss/Satellite?L=0&c=Page&cid=1254735849170&p=1254735849170&pagename=Ayuda%2FINELayout#)

   _Otros enlaces de interés_:
   - Gema de Ruby [INE Places](https://github.com/populatetools/ine-places) para trabajar con autonomías, provincias y municipios.

  * ###**Diputaciones**

  * ###**Municipios**

    1. _URL_: http://www.ine.es/daco/daco42/codmun/codmun16/16codmunmapa.htm

        _Origen_: Instituto Nacional Estadística

        _Última actualización_: 1 Enero 2016
    
        _Formato_: Excel
    
        _Licencia_: [Condiciones generales INE](http://www.ine.es/ss/Satellite?L=0&c=Page&cid=1254735849170&p=1254735849170&pagename=Ayuda%2FINELayout#)

    2. _URL_: http://ovc.catastro.meh.es/ovcservweb/OVCSWLocalizacionRC/OVCCallejeroCodigos.asmx?op=ConsultaMunicipioCodigos

        _Origen_: Direccion General del Catastro
  
        _Formato_: XML Soap    

   _Otros enlaces de interés_:
   - Gema de Ruby [INE Places](https://github.com/populatetools/ine-places) para trabajar con autonomías, provincias y municipios.
   - [Scripts para descargar los datos en formato JSON](https://github.com/inigoflores/spanish-administrative-data)


  * ###**Barrios**

  * ###**Codigos Postales**

    1. _URL_: https://dl.dropboxusercontent.com/u/1743/Open%20Data/CodigosPostales.csv

       _Descripción_: Listado de todos los códigos postales, con sus coordenadas centrales, ciudad, provincia y comunidad.

       _Origen_: Correos

    2. _URL_: [Geometrías de los códigos postales en España en un único Shapefile] (https://dl.dropboxusercontent.com/u/1442140/codigos-postales-ES.zip) o bien [la fuente original por provincias] (http://www.cartociudad.es/portal/web/guest/que-es-cartociudad)
       
       _Origen_: [CartoCiudad] (http://www.cartociudad.es/portal/web/guest/) | [Centro Nacional de Información Geográfica] (http://centrodedescargas.cnig.es/CentroDescargas/buscadorCatalogo.do?codFamilia=02122)

       _Actualización_: Noviembre 2015 

       _Formato_: EPSG:4258 - ETRS89

       _Licencia_: [Open Geospatial Consortium] (http://www.opengeospatial.org/)

       _Nota_: La unión de los shapefiles de cada una de las provincias es de elaboración propia y es el primer archivo enlazado.

  * ###**Comarcas**

  * ###**Regiones censales**

    1. _URL_: [Instituto Nacional de Estadistica] (http://www.ine.es/censos2011_datos/cen11_datos_resultados_seccen.htm) Geometrias censales y multitud de datos censales.
      
       _Actualización_: 2011

       _Formato_: EPSG:3042 - ETRS89 / ETRS-TM30

       _Licencia_: 

       _Notas_: Cuidado con el encoding del shapefile, usar windows-1252, las tildes y ñ de otra manera no salen bien.

    2. _URL_: https://team.cartodb.com/u/andrew/tables/spain_census2011/public
  
       _Actualización_: 2011
    

  * ###**Tipos de Vía**

    1. _URL_: [INE: Fichero con el tipo de vías](http://www.ine.es/ss/Satellite?blobcol=urldata&blobheader=text%2Fplain&blobheadername1=Content-Disposition&blobheadervalue1=attachment%3B+filename%3Dtipovias.txt&blobkey=urldata&blobtable=MungoBlobs&blobwhere=603%2F266%2Ftipovias.txt&ssbinary=true) (.txt)

        _Origen_: INE
   
        _Formato_: Texto de ancho fijo

    
    2. _URL_: [Servicios Web del Catastro: Anexo I - Tipos de Vía](http://www.catastro.meh.es/ws/webservices_catastro.pdf) (.pdf)

        _Origen_: Catastro
   
        _Formato_: PDF

        _Notas_: Es preferible extraer los datos del [Formulario de consulta de datos catastrales](https://www1.sedecatastro.gob.es/OVCFrames.aspx?TIPO=CONSULTA).


    3. _URL_: [AEAT: Tabla de Tipos de Vía](http://www.agenciatributaria.es/AEAT.internet/Inicio/Ayuda/Tablas_auxiliares_de_domicilios__provincias__municipios____/Tabla_de_Tipos_de_Vias/Tabla_de_Tipos_de_Vias.shtml) - ([fichero .zip](http://www.agenciatributaria.es/static_files/AEAT/DIT/Contenidos_Publicos/CAT/AYUWEB/Biblioteca_Virtual/Tablas_domicilios_censos_y_actividades_economicas/Tabla_de_Tipos_de_Vias/Tabla_Tipos_de_Vias.zip))

        _Origen_: Agencia Tributaria
   
        _Formato_: Texto de ancho fijo

        _Notas_: Tipos de via usados por el catastro (CL, AV, CJ, etc.) y su correspondencia con los usados por la AEAT (CALLE, AVDA, CJTO).


## Geografia

  * ###**Playas**

    _URL_: http://www.magrama.gob.es/es/cartografia-y-sig/ide/descargas/costas-medio-marino/guia-playas-descargas.aspx

    _Origen_: Ministerio de Agricultura, Alimentación y Medio Ambiente

    _Última actualización_: Febrero 2016
    
    _Formato_: Cartografía digital ETRS89 (SHP, LYR, KMZ), datos (MDB) y documentación adjunta (PDF)
    
    _Licencia_: Esta información se puede usar de modo libre y gratuito siempre que se mencione al Ministerio de Agricultura, Alimentación y Medio Ambiente (MAGRAMA) como autor y propietario de la información de la siguiente manera: Fuente: Ministerio de Agricultura, Alimentación y Medio Ambiente.
    
    _Otros enlaces de interés_: 
      + [Sistema de Información de la Guía de Playas] (http://www.magrama.gob.es/es/costas/servicios/guia-playas/default.aspx)
      + [Visor Guía de Playas] (http://sig.magrama.es/guia-playas/)
      + [IDE-Catálogo de metadatos] (http://www.magrama.gob.es/ide/metadatos/index.html?srv=metadata.show&uuid=d8db2101-16ba-4d75-8935-f511d15982a8)
      + [Información del servicio (PDF)] (http://sig.magrama.es/Docs/PDFServiciosProd1/GuiaPlayas.pdf)
      + [Leyenda de la ficha de playa (PDF)] (http://sig.magrama.es/docs/Costas/InformacionBordeLitoral/Playas/Leyenda.pdf)

## Transporte

  * ###**Autobús**

    * **EMT Madrid** 
      * Está todo aquí: http://opendata.emtmadrid.es/
      * [Datos estáticos: GTFS, incidencias, calendario, paradas, líneas] (http://opendata.emtmadrid.es/Datos-estaticos)
      * [Datos en tiempo real de paso por parada] (https://openbus.emtmadrid.es:9443/emt-proxy-server/last/geo/GetArriveStop.php)

    * **TMB Barcelona (bus y metro)** 
      * [Datos estáticos en GTFS] (http://www.tmb.cat/es/dades-en-format-gtfs)
         * [Paradas de metro den CSV](https://dl.dropboxusercontent.com/u/1743/Open%20Data/MetroBarcelona.csv)
      * [Datos en tiempo real] (http://www.tmb.cat/es/dades-en-temps-real)

    * **Autobuses interurbanos de Cataluña**
      * [Datos estáticos de paradas, líneas y horarios en RTP] (http://dadesobertes.gencat.cat/es/cercador/detall-cataleg/?id=7372): utilizan una nomenclatura interna que no se corresponde con la realidad, pero al menos existen. 

  * ###**Tren**

    - Proyecto de Javier G. Sogo: http://jgsogo.es/renfe-project.html

    - Positren: http://positren.nebulacodex.com/?pos=39.297362,-3.700473,7

  * ###**Estaciones de bici pública**
      * **Citybik** es un proyecto español que agrupa información de todos los sistemas de bici pública del mundo. En España están todas menos Bicimad (Madrid). La API devuelve ubicación de estaciones y disponibilidad. http://api.citybik.es/v2/ 

      * **Valencia**
          + [Ubicación Estaciones] (http://www.valenbisi.es/service/carto)
          + [Detalle Estación] (http://www.valenbisi.es/service/stationdetails/valence/15
   
 

  * ###**Aparcamientos públicos (por zonas)**
    - [Lista de Zonas de Murcia](https://docs.google.com/spreadsheets/d/1tdlmli43oq1bFBf8n41XfdUouquXRA7RQKkQIF4CJ3c/edit?usp=sharing)

## Direcciones
  * [Open Addresses] (https://openaddresses.io/): La coleción libre y gratis de direcciones (datos tratados).

       _Catastro y direcciones_: [(blog post)] (http://blog-idee.blogspot.com.es/2014/03/actualizacion-de-los-datos-de-descarga.html)

       _Licencia_: http://www.catastro.minhap.es/ayuda/legislacion/ovc/resoluciondgc20110323_tfs.pdf

## Lugares

  * ###**Aeropuertos** 
  
    _URL_: https://dl.dropboxusercontent.com/u/1442140/aeropuertos_ES.csv

    _Origen_: [Wikipedia] (https://es.wikipedia.org/wiki/Aeropuertos_de_Espa%C3%B1a)

    _Actualización_: Abril 2016

    _Formato_: WG S84 

    _Licencia_:

  * ###**Bibliotecas publicas** 

    _Datos de bibliotecas públicas exportables a formato excel_. 

    _URL_: [Directorio de bibliotecas] (http://directoriobibliotecas.mcu.es/portada.html).

    _Origen_: Ministerio de Educación, Cultura y Deporte

    _Actualización_: ??

    _Licencia_: ??

   - Galicia

     _URL_:[Datos Xunta de Galicia] (http://abertos.xunta.gal/catalogo/cultura-ocio-deporte/-/dataset/0230/rede-bibliotecas-galicia)
     
     _Origen_: [Consellería de Cultura, Educación e Ordenación Universitaria] (http://www.edu.xunta.es/portal/)


     _Formato_: CSV,KML

     _Licencia_: [Creative Commons Recoñecemento 3.0 ] (http://creativecommons.org/licenses/by/3.0/es/deed.gl)


  * ###**Gasolineras**
    
    _Estaciones de servicio, postes marítimos para embarcaciones y actualización de precios diarios_.

    _URL_: [Geopartal Gasolineras] (http://geoportalgasolineras.es/descargas.do?tipoBusqueda=0) o [Minetur] (https://sede.minetur.gob.es/es-ES/datosabiertos/catalogo/precios-carburantes)

    _Origen_: Ministerio de Industria, Energía y Turismo

    _Actualización_: Diaria

    _Formato_: WGS 84

    _Licencia_: https://sede.minetur.gob.es/es-ES/Paginas/aviso.aspx#Reutilizacion

  * ###**Estadios** 
  
    _URL_: https://dl.dropboxusercontent.com/u/1442140/estadios_futbol_ES.csv

    _Origen_: [Wikipedia] (https://es.wikipedia.org/wiki/Anexo:Estadios_de_f%C3%BAtbol_de_Espa%C3%B1a)

    _Actualización_: Abril 2016

    _Formato_: WG S84 

    _Licencia_:

  * ###**Farmacias y Botiquines** 
    - Farmacias de guardia: formulario con información geoposicionada
        _URL_: [Link](http://www.cofm.es/es/farmacias/farmacias-de-guardia/)

    - Euskadi
      
      _URL_: [Farmacias] (http://www.geo.euskadi.net/cartografia/DatosDescarga/Salud/Farmacias_y_Botiquines/Farmacias.zip) y [Botiquines] (http://www.geo.euskadi.net/cartografia/DatosDescarga/Salud/Farmacias_y_Botiquines/Botiquines.zip)

      _Origen_: [geoEuskadi] (http://www.geo.euskadi.eus/s69-15375/es/)

      _Actualización_: 21 de Marzo 2016

      _Formato_: ETRS89 / ETRS-TM30  

      _Licencia_:  [Creative Commons Reconocimiento 3.0] (http://creativecommons.org/licenses/by/3.0/)

  * ###**Oficinas de correos**
    - Madrid

      _URL_: [Oficinas] (http://www.madrid.org/cs/Satellite?blobcol=urldata&blobheader=application%2Fpdf&blobheadername1=Content-disposition&blobheadername2=cadena&blobheadervalue1=filename%3DOficinas+de+correo+20-01-15.pdf&blobheadervalue2=language%3Des%26site%3DPortalCiudadano&blobkey=id&blobtable=MungoBlobs&blobwhere=1352864188744&ssbinary=true)

      _Origen_: [madrid.org] (http://www.madrid.org)

      _Actualización_: ??

      _Formato_: PDF

      _Licencia_:  ??

## Otros

  * ##**RAE**

  https://github.com/raul/rae-downloader para descargar las palabras, hecho por @raul
  https://github.com/javierhonduco/nebrija para acceder a la rae, hecho por @javierhonduco

  * ##**Diseño**

  Diseñar en svg las banderas de ayuntamientos, municipios
  
   Wikipedia puede ayudar un poco en este proceso, ya que existe una página dedicada a Banderas de España, Comunidades, Provincias y Municipios: 

  [1] - https://es.wikipedia.org/wiki/Anexo:Banderas_de_Espa%C3%B1a

  [2] - https://es.wikipedia.org/wiki/Anexo:Municipios_de_Espa%C3%B1a
  
   * ##**Listados de fuentes**

   306 fuentes nacionales y centenares fuentes resto del mundo https://docs.google.com/spreadsheets/d/160LcfM37rqds6RHlX3nMDMaDokL1d6jQfjyB3VgB1x4/edit#gid=633707916