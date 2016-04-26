**Responsable**: @esebastian

- Todas las contiendas electorales
- Por pais, comunidad y ciudades
- Incluir número de votos registrados, en blanco, no válidos, nulos

@martgnz
> Este es bastante trabajo. La idea sería bajar los datos en bruto de [InfoElectoral](http://www.infoelectoral.interior.es/min/) y procesarlos, pero están desactualizados, creo. En EEUU existe un proyecto llamado [OpenElections](https://github.com/openelections) que se dedica precisamente a esto.

Metodología y fuentes de los datos de InfoElectoral:
http://www.infoelectoral.interior.es/min/ayuda.html

@capCoursera

> Para un proyecto personal me entretuve en hacer un código en R para procesar los ficheros del Ministerio del Interior (enlace de @martgnz). Esos ficheros ya contienen TODOS los datos de la elección a nivel de mesa (sólo a partir de cierto momento). Está en https://github.com/capCoursera/elecResultSpain (rama develop).
> De mis observaciones sobre el tema (y limitando el alcance a España): los datos de Interior son exhaustivos pero sólo se publican para descargar cuando son del todo oficiales en el BOE + un plazo indeterminado. El formato es muy ochentero (fixed length records) pero está documentado y ha sido consistente a lo largo del tiempo. Ejemplo: las municipales de 2015 las pude descargar el 24-1-2016 pero en Navidades no estaban. Las autonómicas van a ser toda una aventura.
> Count me in.


@matias
> @eduardo @capCoursera @esebastian: puedo empezar extrayendo los resultados electorales de http://www.infoelectoral.interior.es/min/ , partiendo de la lógica del repo de @capCoursera. Eso sí pasándola a Python, ya que puedo leer R pero hasta allí llego.

> Habría que evaluar si hacerlo así duplica inutilmente el esfuerzo y si @capCoursera prefiere que  se lo deje a él o a otro Rero. Espero opiniones