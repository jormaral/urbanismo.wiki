# Formato de Intercambio de Planeamiento - FIP

Una de las claves del Modelo de Datos de Urbanismo en Red está en el Formato FIP, cuyas siglas corresponden a “Fichero de Intercambio de Planeamiento”. Este fichero es el encargado de trasladar la información urbanística de la Entidad Local al Equipo de Sistematización y viceversa, de ahí su coletilla “de intercambio”.

<!--more-->La <a title="DSPU" href="https://forja.cenatic.es/plugins/mediawiki/wiki/urbanismo/index.php/DSPU" target="_blank">Directiva de Sistematización del Planeamiento Urbanístico</a>, además de establecer el modelo informático del sistema de información, el <strong><a title="Registro de Planeamiento Municipal" href="https://forja.cenatic.es/plugins/mediawiki/wiki/urbanismo/index.php/RPM" target="_blank">Registro de Planeamiento Municipal (RPM)</a></strong>, plantea una estructura de datos informática basada en estándares de interoperabilidad, Open Geospatial Consortium (OGC), y el formato encapsulado en que se almacena la información, el <strong><a title="FIP" href="https://forja.cenatic.es/plugins/mediawiki/wiki/urbanismo/index.php/FIP" target="_blank">Fichero de Intercambio de Planeamiento (FIP)</a></strong>.

Cada FIP estará compuesto principalmente por un archivo de tipo <a title="xml" href="http://es.wikipedia.org/wiki/Extensible_Markup_Language" target="_blank">XML</a> (siglas en inglés de eXtensible Markup Language), cuya estructura dependerá de si se trata del FIP que entrega la Entidad Local al equipo de Sistematización (FIP1, obtenido tras el encargo del plan a través del Entorno del Productor de la Consola), o si es el que entrega el Equipo de Sistematización a la Entidad Local (FIP2, obtenido con el Editor FIP tras las sistematización del plan).

La estructura del FIP1 es la siguiente:

- Diccionario: Contiene todas las tablas de códigos numéricos internos utilizados por la Consola de Planeamiento. El equipo de sistematización tiene que usar esos mismos códigos para garantizar la coherencia de las nuevas sistematizaciones.

- Catálogo Sistematizado: Es el marco de referencia para las equivalencias del Planeamiento. Generalmente será la Norma Técnica Regional de representación del Planeamiento Urbanístico. En aquellas comunidades que no dispongan de esta Norma, se utilizará la Directiva de Sistematización del Planeamiento Urbanístico.

- Planeamiento Vigente: El último refundido que se haya consolidado en el Registro de Planeamiento de Urbanismo en Red. Será necesario para sistematizar planes que realicen cambios sobre otros anteriores, puesto que permitirá definir las operaciones.

- Planeamiento Encargado: Se incluirán los datos de identificación que deberá llevar el FIP2 que se genere con el Editor FIP, incluyendo el código de identificación que requerirá la Consola para su validación.

Por su parte, el FIP2 solamente estará compuesto por el trámite del plan sistematizado, no llevando ya en su interior la información del Diccionario, del Catálogo Sistematizado ni del Planeamiento Vigente. La estructura del trámite del FIP2 define la codificación de cada elemento que lo compone: <a title="determinaciones" href="https://forja.cenatic.es/plugins/mediawiki/wiki/urbanismo/index.php/Determinaciones" target="_blank">determinaciones</a>, <a title="Entidades" href="https://forja.cenatic.es/plugins/mediawiki/wiki/urbanismo/index.php/Entidades" target="_blank">entidades</a>, valores (o condiciones urbanísticas), operaciones, adscripciones, unidades y documentos.

El archivo XML del FIP2, se comprime en formato ZIP junto con los documentos organizados en la estructura de carpetas definidas por el Programa UeR, y ese archivo comprimido es el que el Equipo de Sistematización entrega a la Entidad Local para cada Plan encargado.

Una vez que hemos visto porqué hay dos tipos de archivo FIP, y para qué se utiliza cada uno, en posteriores publicaciones analizaremos el flujo de trabajo de Urbanismo en Red, igualmente importante para conocer los entresijos del Proyecto.