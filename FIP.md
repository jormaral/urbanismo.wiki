El resultado final de la [[sistematización]] de planeamiento, se debe editar en un '''Fichero de Intercambio de Planeamiento (FIP)'''. Dicho fichero digital (fichero comprimido en formato “[http://es.wikipedia.org/wiki/Formato_de_compresi%C3%B3n_ZIP .zip]”), expresará en lenguaje [http://es.wikipedia.org/wiki/Extensible_Markup_Language XML], el contenido normativo y documental de cada figura de planeamiento, así como las operaciones que deben aplicarse para la obtención del planeamiento refundido vigente, también denominado “refundido de planeamiento”. La estructura del FIP define la codificación de cada elemento que lo compone ([[determinaciones]] y [[entidades]]). 

Dicho “refundido de planeamiento” es una representación digital de lo que debería conformar un Texto Refundido del Planeamiento Urbanístico de una Entidad Local, pero no es un trámite real, sino una forma de visualizar el planeamiento vigente.

Por tanto, la sistematización de cada figura de planeamiento finalizará con la generación de un FIP, fichero comprimido que contendrá las determinaciones, entidades, valores (o [[condiciones urbanísticas]]), [[operaciones]], [[adscripciones]] y [[unidades]] que defina la normativa de cada plan. Habrá un FIP por cada figura de planeamiento sistematizada y un FIP refundido tras la ejecución del [[proceso de refundido]] de los planes vigentes.

En el caso de que cualquier plan “incorpore” las entidades o determinaciones de otro anterior, deberán generarse los planes precedentes de dichos planes anteriores (y sus FIP correspondientes) para poder reproducir la jerarquía de planes vigentes y no vigentes, aun cuando dichos planes precedentes sólo contengan su entidad de ámbito. Por ejemplo, si queremos incorporar un plan parcial anterior al plan general vigente, deberemos también generar el FIP del plan general antiguo, que será el precedente de este plan parcial a incorporar, aunque
el FIP del plan general antiguo solo contendrá la entidad ámbito.

La codificación del nombre de cada FIP, será la siguiente:

'''Código INE del Municipio_ [[código del trámite]] del Plan asignado por la [[Consola del Planeamiento]].zip.'''

El fichero comprimido “.zip”, contendrá el archivo “fip.xml” y una estructura de carpetas con los documentos asociados.
