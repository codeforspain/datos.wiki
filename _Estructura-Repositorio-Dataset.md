Vamos a tener un repositorio dentro de la organización codeforspain para cada dataset. Si no tenéis permiso, avisad a @fesja y os da permiso para crear el repo. De cara a homogeneizar la estructura del repo, vamos a definirlo aquí. Esta estructura está sacada de https://github.com/datasets

**Nombre del repo**: `ds-codigos-postales`. 

Así sabremos que todos los repos que comienzan por `ds-` son datasets.

* `archive/` – Directorio para guardar archivos fuente que se necesiten guardar en el repo
* `data/`
  * `codigos-postales.csv`
  * `codigos-postales.json`
  * `codigos-postales.geojson` ¿o `codigos-postales-geo.json`? 
* `scripts/`
  * `process.{py/rb/php/*}` – Script para recrear los datos
  * `README.md` – Documentar los requisitos y las instrucciones para ejecutar el script
* `datapackage.json` – [Un ejemplo](https://github.com/datasets/commodity-prices/blob/master/datapackage.json)
* `Makefile` – Si se necesita
* `README.md` – Documentar qué datos se incluyen en este repositorio incluyendo ejemplos para que no haga falta abrir el CSV, incluir la licencia, enlace a la fuente


