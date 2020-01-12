# Documento del proyecto
Este es el documento del proyecto desarrollado por el equipo de Cabina de Decide-Palkia

## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información:

### Indicadores del proyecto
(debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces)

| Miembro del equipo | Horas | Commits | LoC | Issues | Incremento |
|---|---|---|---|---|---|
| Apellidos, nombre | HH | XX | YY | ZZ | II | Descripción breve |
| Apellidos, nombre | HH | XX | YY | ZZ | II | Descripción breve |
| Apellidos, nombre | HH | XX | YY | ZZ | II | Descripción breve |
| Apellidos, nombre | HH | XX | YY | ZZ | II | Descripción breve |
| Apellidos, nombre | HH | XX | YY | ZZ | II | Descripción breve |
| Apellidos, nombre | HH | XX | YY | ZZ | II | Descripción breve |
| TOTAL | tHH | tXX | tYY | tZZ | tII | Descripción breve |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:

* Nombre-del-equipo: breve descripción de la integración
* Nombre-del-equipo: breve descripción de la integración
* Nombre-del-equipo: breve descripción de la integración

### Descripción del sistema (1.500 palabras aproximadamente)
se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción.

### Entorno de desarrollo (800 palabras aproximadamente)
Cada integrante del grupo tiene una forma de trabajar distinta, lo cual hace difícil consensuar un entorno de desarrollo que satisfagan las peticiones de todos los integrantes. Es por esto por lo que cada integrante posee un entorno de trabajo distinto. A continuación, se listan las distintas configuraciones del entorno de trabajo que han habido en el equipo:
* Máquina virtual Ubuntu 18.04 con Visual Studio Code 2019. Entorno virtual con Python 3.6, Docker 19.03
* Máquina virtual Ubuntu 18.04 con PyCharm Community Edition 2019. Entorno virtual con Python 3.6, Docker 19.03
* Máquina virtual Ubuntu 19.10 con Visual Studio Code 2019, Python 3.8, Docker 19.03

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
#### Gestión interna
Se simula un repositorio dentro del repositorio de la organización: la rama “census-feature” será, de forma interna, la conocida rama “develop” habitual en los repositorios git que siguen la metodología GitFlow. De esta forma, toda la funcionalidad que se implemente en esa rama debe de cumplir con los requisitos típicos de una rama “develop” convencional (el código debe de ser funcional, versión estable…).
Por otro lado, Para cada incremento que se vaya a realizar, se creará una rama “census-nombreFuncionalidad”, donde “nombreFuncionalidad” será el nombre de la funcionalidad que se vaya a realizar (lo suficientemente descriptivo, pero sin alargar en exceso el nombre de dicha rama). Estas ramas, cada vez que posean la funcionalidad terminada y correctamente probada, se incorporarán a la rama “census-feature” mediante la acción “merge”.

Cada funcionalidad, bug o tarea a desarrollar en el proyecto será correctamente descrita en una issue. Poseerá mínimo el label “census”, y otras (si procede), como puede ser “bug”. Las issues podrán ser autoasignadas o no, y deberán de ser cerradas una vez que se haya subido el commit al repositorio que de fin al desarrollo de lo descrito en dicha issue. Las issues que describan un bug, deberán poseer una descripción tanto del error, como de la forma de replicarlo, y un screenshoot si procede.

Finalmente, los commits deberán de respetar las buenas prácticas de la asignatura: Deberán de tener un título y una descripción concisa y adecuada. Para normalizar el mensaje de los commits, se desarrollará un archivo “.gitmessage” al que se incorporará una estructura predefinida para la correcta realización de los commits al repositorio. Una buena práctica que se podrá emplear es la asociación de un commit a la issue que de respaldo (usando #XX, donde XX es el id de la issue). Los commits han de realizarse cuando el desarrollador haya hecho un avance considerable en la funcionalidad que esté desarrollando, por lo que hay que evitar hacer commits de forma continua, o en caso contrario, un solo commit cuando la funcionalidad esté totalmente terminada (en caso de que conlleve una gran cantidad de horas de trabajo).

Un ejemplo de lo anteriormente descrito, puede ser la funcionalidad descrita en la issue [127](https://github.com/Decide-Palkia/decide/issues/127), la cual se solventa en la rama [census-pdf](https://github.com/Decide-Palkia/decide/tree/census-pdf) mediante el commit [f542b0e](https://github.com/Decide-Palkia/decide/commit/f542b0e9a3042a6cd4676957d71755231e48215d). Como se puede observar, la funcionalidad no presenta dificultades ni exceso de horas de trabajo en su desarrollo, por lo cual se resuelve en un commit, el cual es asociado con la issue en su título. Posteriormente, cuando la funcionalidad ha sido ya desarrollada y correctamente situada en el repositorio, se realiza un merge a la rama "census-feature", en la cual está la última versión estable del proyecto en desarrollo.

#### Gestión externa
La gestión del código de cara a la integración con el resto de módulos, es responsabilidad del coordinador del equipo de desarrollo. Su función en cuanto a la gestión del código, será la de establecer un canal de comunicación con el resto de equipos, y cuando se citen todos los equipos para integrar sus funcionalidades, es el encargado de realizar la acción de "merge" de la rama "census-feature" (donde estará presente la versión del proyecto incrementado más estable) en la rama "develop". También resuelverá aquellos conflictos que surjan durante la integración.

Si surgen fallos de código durante la integración, o él mismo detecta necesidades para llevar a cabo dicha acción, deberá levantar issues solicitando dichas necesidades correctamente descritas.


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