# Procesos para la verificación de funcionamiento del Visor de Urbanismo en Red (II)

Enlazando con la publicación anterior, os ofrecemos nuevas pautas de comprobación para verificar el correcto funcionamiento de las Herramientas de Urbanismo en Red.

<!--more-->Continuando con el visor de planeamiento, otra de las comprobaciones más normales a realizar, es la solicitud de una Ficha Urbanística en un punto cualquiera del término municipal. Si al hacerlo muestra el error “No se han localizado datos para el punto indicado”, es necesario asegurarse de que la solicitud se ha realizado dentro del ámbito del término municipal, y si es así habría que verificar la conexión a la bbdd, que podría estar caída.

Si no se abre ninguna ventana, se podría verificar que el navegador no esté bloqueando ventanas emergentes (pop-up’s) en cuyo caso bastará con ajustar esta configuración en el navegador y volver a solicitar la ficha urbanística.

En el caso de que sí se abra una ventana pero no se genera la ficha correctamente, puede deberse a varios motivos. La primera de ellas no depende de la configuración de Urbanismo en red, y es que el servicio Web desde el que se genera la imagen del plano no está activo en ese momento. La ficha urbanística incorpora una ventana grafica en la que se indica el punto sobre el que se ha pinchado para la consulta. Esta ventana gráfica se genera a partir de un Servicio Web al que se conecta para obtener la cartografía (PNOA o Catastro, por ejemplo). Por tanto si estos servicios externos no estuviesen operativos por cualquier razón afectaría al comportamiento de la ficha al igual que afectaría al comportamiento de la capa base del Visor.

El resto de problemas que pueden hacer que la ficha urbanística no se genere correctamente al solicitarla, son de configuración de la ficha, por lo que no deberían suceder  en entidades en las que se haya realizado una implantación correcta y no se haya modificado posteriormente.

La ficha urbanística es un informe realizado con el programa <a title="Wikipedia" href="http://es.wikipedia.org/wiki/JasperReports" target="_blank">Jasper Reports</a>, en el que se preconfigura una plantilla que incluye una serie de campos que acceden a los datos del <a href="https://forja.cenatic.es/plugins/mediawiki/wiki/urbanismo/index.php/Registro_de_Planeamiento" target="_blank">Registro de Planeamiento</a>. Por tanto, a la hora de implantar el visor hay que configurar las rutas de destino de los datos en el alojamiento definitivo del sistema. Si estas rutas no se configuran correctamente la ficha no funcionará.

En la misma línea, las fichas urbanísticas incorporan dos logotipos, uno a cada lado de la cabecera, que deberán estar almacenados en el sistema con el nombre correcto que se le ha dado en la configuración de la ficha. Si estos archivos no se encuentran en su localización o no se denominan exactamente igual, dará un error que impedirá que la ficha se muestre correctamente.

Por último, conviene también comprobar que el motor de búsqueda funciona correctamente en sus tres modalidades, búsqueda por catastro, búsqueda por callejero de Google, y búsqueda por planes o entidades.

Por tanto, a modo de resumen de las dos últimas publicaciones, las comprobaciones que se pueden realizar sobre el Visor urbanístico para determinar que el sistema funciona correctamente son las siguientes:
<ol>
	<li>Abrir el Visor y verificar que se carga correctamente capa base y permite la navegación.</li>
	<li>Cargar alguna capa de planeamiento y comprobar que se pinta correctamente sobre la capa base.</li>
	<li>Realizar una consulta puntual y verificar que se abren correctamente los árboles de las tres consultas: “entidades”, “registro” y los “planos”</li>
	<li>Comprobar que funciona la descarga de documentos desde el árbol de “registro”.</li>
	<li>Comprobar la carga de algún plano georreferenciado como capa del visor urbanístico.</li>
	<li>Solicitar la ficha urbanística en un punto</li>
	<li>Comprobar que el motor de búsquedas funciona correctamente</li>
</ol>
No obstante recordaros que en caso de tener dudas o cuestiones, disponéis de la <a title="Comunidad de Urbanismo en Red" href="https://forja.cenatic.es/projects/urbanismo/" target="_blank">Comunidad de Urbanismo en Red</a> a través de sus <a title="Foros de la Comunidad de UeR" href="https://forja.cenatic.es/forum/?group_id=181" target="_blank">foros</a> o el correo electrónico de soporte (soporteurbanismoenred@red.es), donde podéis dirigir vuestras dudas para obtener soporte de otros usuarios de la misma.