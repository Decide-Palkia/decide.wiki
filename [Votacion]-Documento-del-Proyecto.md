# Documento del proyecto
Este es el documento del proyecto desarrollado por el equipo de Votación de Decide-Palkia

## Resumen ejecutivo (800 palabras aproximadamente)
Debido a los cambios que se enumerarán más adelante, el módulo de 'votación' queda modificado y muy diferenciado respecto a su posterior funcionamiento. 

Anteriormente, la votación se hacía referida a una o más preguntas, dando las respectivas opciones. Ahora, la votación será para elegir al presidente del gobierno, así como los diputados de dicho gobierno.

Cada partido que quiera presentarse a la votación deberá presentar un fichero CSV, con los integrantes del futurible gobierno, así como un candidato a presidente. Este fichero deberá pasar un sistema de validación automático al ser importado en el sistema, enumerando los errores que presente y siendo posible descargar un PDF con todos los errores de cada fichero, diferenciando al fichero al que pertenecen.

También es posible elegir una url personalizada para la votación que se está creando, es decir, en lugar de acceder mediante el enlace proporcionado por el sistema, si el encargado de la Junta Electoral Central introduce una url personalizada, se podrá acceder a esta votación mediante el siguiente enlace: `http://serverurl/voting/show/<urlPresonalizada>`.

Si el encargado de crear la votación introduce una fecha de inicio y otra de fin, la votación se iniciará y finalizará automáticamente, evitando así posibles errores humanos.

Estas votaciones podrán ser visualizadas mediante un listado nuevo, pudiendo realizar las acciones individuales de cada votación desde ahí, como son las CRUD generales, así como una selección múltiple para poder eliminar varias votaciones a la vez.

Debido a la necesidad de integrarse con varios módulos, se ha generado una función para poder solicitar una votación mediante su id, para así obtener el objeto JSON y realizar las funciones que cada módulo considere oportuno.


Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información:

### Indicadores del proyecto
(debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces)

| Miembro del equipo | Horas | Commits | LoC | Issues | Incremento |
|---|---|---|---|---|---|
| Campaña Álvarez, David | HH | XX | YY | [7](https://github.com/Decide-Palkia/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+assignee%3Adavcamalv) | II | * Show voting  * Copy Voting  * Validación csv  * Formulario Votación |
| Cárdenas Luque, Antonio | HH | XX | YY | [8](https://github.com/Decide-Palkia/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+assignee%3Aantcarluq) | II | Descripción breve |
| Delgado Luna, Ángel | HH | XX | YY | [9](https://github.com/Decide-Palkia/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+assignee%3Aangel96+) | II | Descripción breve |
| Lorenzo Pérez, Juan María | HH | XX | YY | [6](https://github.com/Decide-Palkia/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+assignee%3Ajualorper) | II | Descripción breve |
| Pérez Gutiérrez, Manuel Cecilio | HH | XX | YY | [8](https://github.com/Decide-Palkia/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+assignee%3Amanelcecs+) | II | Descripción breve |
| TOTAL | tHH | tXX | tYY | 38 | tII | Descripción breve |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:

* Cabina: la necesidad de generar una nueva interfáz de la cabina debido al cambio del modelo de la votación y el añaddido de las candidaturas y candidatos.
* Nombre-del-equipo: breve descripción de la integración
* Nombre-del-equipo: breve descripción de la integración

### Descripción del sistema (1.500 palabras aproximadamente)
Dento del diseño que tenía Decide, en concreto, el subsitema de 'votación', tenemos la necesidad de realizar las siguientes modificaciones:
* mod1
* mod2
* mod3

Debido a esto, los modelos que incorpora el módulo 'votación' reciben las siguientes modificaciones:
* Question: es eliminado.
* QuestionOption: es eliminado.
* Candidate: representaciónde los candidadatos de un partido para las elecciones; se añade con los siguientes campos:
   * name: nombre completo del candidato.
   * type: tipo del candidato, entre _PRESIDENTE_ o _CANDIDATO_.
   * born_area: ciudad de nacimiento.
   * current_area: ciudad a la que representa.
   * primaries: valor si ha pasado o no las primarias del partido. Solo si es _PRESIDENTE_ será necesario.
   * sex: sexo biológico del candidato, entre _HOMBRE_ o _MUJER_.
   * candidatesGroup: pártido al que pertenece el candidato.
* CandidatesGroup: representación del partido político; se añadde con los siguientes campos:
   * name: nombre del partido
* Voting: representación de una votación; se modifican los siguientes campos:
   * Question: se elimina la relación.
   * candidatures: se añade la colección de candidaturas que se presentan a dicha votación.
   * start_date_selected: fecha por la cuál la votación empezará automáticamente.
   * end_date_selected: fecha en la que la votación finalizará automáticamente.


### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción.

### Entorno de desarrollo (800 palabras aproximadamente)
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí.

### Gestión de incidencias (1.500 palabras aproximadamente)
se describirá el proceso de gestión de incidencias que ha seguido en el proyecto. También deberá enlazar partes de su proyectos donde se evidencie que ha seguido ese proceso.

La gestión de incidencias debería contener explícitamente dos apartados. Uno de cómo se han gestionado la incidencias internas y otro el cómo se han gestionado y se ofrece protocolo para gestionar las incidencias externas tanto las recibidas como las que se reporten a otros subsistemas. Las internas son aquellas incidencias relacionadas con el propio equipo, las externas son aquellas que se gestionan con el resto de equipos del proyecto.

Cuando una incidencia esté relacionada con un commit, señalar el commit dentro de la propia incidencia y viceversa.

Céntrese en los aspectos particulares de su proyecto en concreto:

* Guía de cómo y cuándo crear incidencias: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* Plantilla(s) que ha usado para la gestión de incidencias
* Elementos de las incidencias: prioridad, estado, tipo, roles
* En este apartado sería ideal que pudiera tener un ejemplo de una incidencia que haya gestionado y que haya dado lugar a un proceso de depuración y cómo, usando el proceso definido, pudo solventarla.

### Gestión del código fuente (1.500 palabras aproximadamente)
se explicarán los procesos, técnicas y herramientas para la gestión del código del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Guía de cómo y cuándo hacer commits: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* Usage model del repositorio: ¿cómo se gestiona el repositorio tanto del proyecto general como de su subproyecto?


### Gestión de la construcción e integración continua (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Proceso de integración continua que usa
* Herramientas que está usando para dar soporte a ese proceso
* Cuáles son los (al menos) 5 indicadores de calidad de los builds que ha utilizado para guiar su proceso. De detalles sobre este aspecto.

### Gestión de liberaciones, despliegue y entregas (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto
* Proceso definido para el despliegue
* Proceso definido para las entregas
* Política de nombrado e identificación de los entregables

### Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

### Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega