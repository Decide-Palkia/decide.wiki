# Documento del proyecto
Este es el documento del proyecto desarrollado por el equipo de Cabina de Decide-Palkia

## Resumen ejecutivo

Resumen ejecutivo

En un inicio, nuestro equipo iba a encargarse de lo relacionado con el módulo Censo de Decide, pero observames que exitían módulos huérfanos y adoptamos también parte del módulo de Auth.

Tras decidir que incrementos funcionales abordaríamos, empezmos a repartir tareas, asignando de forma modular las distintas opciones disponibles, es decir, quien se encarga de los test, quien se encarga de la comunicación, etc.

Tras la duración del proyecto, el módulo Censo se ha visto modificado gratamente modificado respecto a su versión original: están disponibles diferentes formatos para exportar los datos de Censo, se puede acceder a las nuevas páginas de censo desarrolladas para aumentar la comodidad del administrador, tanto a la hora de inserar datos, como a la hora de navegar por el sistema.

Los distintos formatos disponibles actualmente son: .xlsx (excel), .csv y .pdf. Además, existe la posibilidad de volcar datos de un censo existente a otra votación, lo cual puede facilitar bastante la tarea de crear censos y gestionarlos si el administrador sabe aprovechar esta nueva característica, lo que puede aumentar el rendimiento del mismo de forma exponencial.

Añadir además, el uso de metodologías ágiles por parte del equipo y la incorporación de una estrategia de ramas derivada de GitFlow que ha dado estupendos resultados.

Respecto a la integración con otros módulos, hemos tratado de integrarnos con los módulos Votación y Cabina con resultados positivos, figurando entre estas integraciones el modelo de datos de los perfiles o la navegabilidad de la página.

### Indicadores del proyecto
(debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces)

| Miembro del equipo | Horas | Commits | LoC | Issues | Incremento |
|---|---|---|---|---|---|
| Batista Núñez, Francisco | 68| 45| 200| 6| Capacidad para exportar censos en formato xlsx y navegabilidad del módulo censo en la web | Capacidad para exportar censos en formato xlsx y navegabilidad del módulo censo en la web |
| Ferrete Molle, José Antonio | 70| 13| 314| 15| Creación de vista para listado de censos, listado de censos, diseño vistas módulo censo, integración de diseño con el resto de módulos.| Descripción breve |
| González Gutiérrez, Jose Manuel | 65 | 11 | 370 | 7 | Creación de vista y listados. Creación de la función de eliminar | Descripción breve |
| Maestre Rodríguez, Jose Manuel | 50 | 5 | 125 | 6 | Creación de funcionalidad de exportar datos del censo a formatos CSV y PDF | Descripción breve |
| Martínez Rojas, Antonio | 61 | 3 | 250 | 1 | Creación de la función añadir y clonar censos | Descripción breve |
| TOTAL | 314 | 77 | 1259 | 28 |  | Descripción breve |

**Observaciones**: Algunos de los commits realizados por los integrantes del equipo no se han quedado reflejados en el repositorio debido a mala gestión de las ramas en momentos puntuales. Esto hizo que hubiera que revertir cambios y borrar ramas, teniendo que subir los cambios en un commit muchas veces realizados por otro miembro del equipo.

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:

* Nombre-del-equipo: breve descripción de la integración
* Nombre-del-equipo: breve descripción de la integración
* Nombre-del-equipo: breve descripción de la integración

### Descripción del sistema
Decide es un sistema de voto electrónico que implementa un sistema básico de votación, lo que aporta muchas ventajas, como la reducción de costes, mayor accesibilidad para personas con movilidad reducida, o la posibilidad de ser usado por votantes de forma concurrente y desde cualquier parte del mundo en el que se disponga de conexión a internet. 

El sistema Decide está basado en Agora-Voting, un software de votación segura online, y a su vez está compuesto de varios módulos independientes que están conectados mediante API requests. Los módulos son los siguientes: módulo base, módulo autenticación, módulo censo, módulo votación, módulo cabina, módulo mixnet,  módulo postprocesado, y módulo visualización. Nuestro equipo se encarga del módulo censo, por lo que hablaremos de este módulo con más detalle. No obstante, haremos una ligera descripción del resto de módulos para entender mejor cómo funciona el sistema en su totalidad.

El módulo base: simplemente actúa como una librería de Python, la cual aporta funcionalidades generales y comunes para el resto del sistema.

El módulo de autenticación: permite identificar a cada votante mediante un sistema de usuario-contraseña, aumentando, de este modo, la seguridad de Decide.

El módulo del censo: es en el que se registra la lista de los votantes que están autorizados para participar en una votación. Está fuertemente relacionado con el módulo de autenticación, y almacena la información de los participantes que ya han votado para evitar así que puedan volver a votar en favor de sus intereses. De este módulo hablaremos con más detalle más tarde.

El módulo de cabina se encarga de presentar una interfaz en la que el usuario puede definir su votación, eligiendo la opción que desee votar y el tipo de votación que quiera utilizar (usando la Ley de D´Hondt, la ley de la mayoría simple, etc).

El módulo de votación: se encarga de procesar la información que el usuario ha introducido en el módulo de cabina para, posteriormente, enviarla al módulo de mixnet (una red de ordenadores que generan una clave compartida que cifra los votos) y, una vez cifrada toda la información, enviársela al módulo de postprocesado.

El módulo de visualización: es un frontend en el que se muestran los resultados finales de la votación.

El módulo de postprocesado: como hemos dicho anteriormente, este módulo está conectado con el módulo de votación, del que recibe los datos, y a quien envía los datos una vez han sido tratados. Este módulo se encarga de procesar los datos, y se encarga de “hacer las cuentas” para después pasarle el resultado a visualización. Este módulo también se encarga de aplicar reglas a los resultados, como por ejemplo, reglas de paridad, ley d’Hont, etc.


Ahora hablemos un poco más de nuestro módulo, censo. En el modelo de datos cada censo guarda la información sobre la votación a la que se aplica, así como al usuario al que se está añadiendo a dicho censo. Esto es, con dos atributos “voting_id” y “voter_id”. Sin embargo, no se guardan más detalles sobre el usuario o la votación, lo cual dificulta su visualización durante la gestión de esta entidad, así como la detección de algún que otro error.


Hasta ahora, la gestión y administración de los datos correspondientes a este módulo se realizaba única y exclusivamente a través del panel de administración de Django, siendo imposible visualizar los datos de una forma clara y ordenada, y aún peor, siendo imposible también hacer cambios desde la web de la plataforma.  


Nos dimos cuenta de que sería muy útil disponer de una herramienta de exportación de los datos de censos guardados en el sistema, debido a la gran cantidad de censos que se guardan para cada votación. En este ámbito existen varias opciones en cuanto a exportación de datos, o más bien distintos formatos de exportación. Entre todos ellos nos decidimos por tres: pdf, csv y xlsx. Con esta funcionalidad los administradores lo tendrían muy fácil para descargar, archivar, imprimir, e incluso procesar todos estos datos, con tan solo hacer click en un botón.


Es por esto por lo que nuestro equipo decidió hacer algunos cambios para solventar algunos de estos inconvenientes, y así hacer del módulo censo un módulo más funcional y atractivo. Para ello realizamos los siguientes cambios.


En primer lugar, decidimos hacer una vista de censo dentro de la aplicación, donde los administradores pudieran ver de una forma limpia y organizada los censos del sistema. En una primera versión, la vista contenía una tabla en la que se listaban los censos del sistema, mostrando tanto el id y nombre de la votación en cuestión como el id y nombre del usuario afectado. Esto ya era un paso más cerca de lo que queríamos conseguir en cuanto a visualización del contenido. En las sucesivas versiones, añadimos más información a la tabla de contenido, mostrando no solo id y nombre, sino los datos del perfil de cada usuario registrado en el sistema. Entre esos datos se encuentran: localidad, nombre, apellidos, y sexo. Además añadimos una funcionalidad de “sorting” en la tabla, mediante la cual, al pinchar sobre el nombre de una de las votaciones de la tabla, redirige al usuario a la misma vista pero con solo los censos correspondientes a la votación seleccionada anteriormente. De esta forma los administradores (usuarios al fin y al cabo) pueden ver de forma más clara y ordenada sólo la información que necesitan.

Cabe destacar que, para acceder a las vistas del módulo censo, el usuario debe estar autenticado y ser administrador. De no ser así, el acceso estaría restringido para dicho usuario.

Posteriormente empezamos a trabajar en la funcionalidad de exportación de los datos. Para ello se añadieron dos botones a la vista, “exportar csv” y “exportar xlsx”, y más adelante se añadió “exportar pdf”.

Más adelante nos dimos cuenta de que también hacía falta una forma de crear y borrar censos de forma sencilla y desde la propia web, no solo visualizarla. Con esta idea en mente desarrollamos una nueva vista, en la que el usuario administrador puede crear censos para cada votación, y añadir a los usuarios a dichos censos, haciendo uso de una simple interfaz, consistente en dos select boxes, uno para votaciones, y otro para usuarios, y dos botones de añadir, para guardar la nueva entrada. Por otra parte, la eliminación de un censo podría llevarse a cabo pinchando sobre un censo de la tabla de visualización, y seguidamente pinchando en la opción de borrar. Cabe destacar que para esta operación no se requerirá de confirmación, por lo que el usuario debe ser consciente de la situación y tener cuidado.

Para la implementación de las exportaciones, creamos funciones utilizando herramientas ya existentes y conocidas usadas para la exportación de datos en Python, especificando el formato del contenido una vez exportado en cada caso. Con esta funcionalidad completada, los administradores pueden extraer los datos de la aplicación de una forma sencilla y rápida para su tratamiento posterior en situaciones de diferente índole, desde informes hasta procesado en la herramienta Excel.

Por último, decidimos que, aún siendo una sección de la plataforma reservada exclusivamente para administradores, las vistas del módulo censo deberían integrarse o mimetizarse con el resto de la aplicación, por lo que aplicamos algunos cambios en el diseño de las plantillas (templates de Django) para que concordasen con el resto de módulos utilizados por los usuarios normales, añadiendo las funcionalidades desarrolladas por el resto de módulos también a nuestras vistas, y con ello quedando totalmente integrada con el resto de la aplicación.

Así pues, los cambios realizados por el equipo Decide-Palkia-Censo son los siguientes:


1.	Añadida vista para la gestión de los censos, listar y eliminar.

2.	Añadida vista para la creación de censos.

3.	Añadidas funcionalidades de crear, listar, ordenar y eliminar censos.

4.	Añadida funcionalidad para clonar censos de una votación a otra.

5.	Añadida funcionalidad de exportación de los censos en formato pdf.

6.	Añadida funcionalidad de exportación de los censos en formato xlsx.

7.	Añadida funcionalidad de exportación de los censos en formato csv.

## Visión global del proceso de desarrollo

Nuestro equipo se ha encargado del incremento del modulo llamado “Census” aunque posteriormente ha realizado incrementos en “autentificación”. Tras una primera reunión del grupo y ver que no teníamos gran capacidad de maniobra, se decidió llevar a cabo una interfaz para el control de los censos. Además, nos centraríamos en integrarnos con otros equipos para llevar a cabo sus solicitudes a Censo o a autentificación si se necesitara más información sobre los usuarios.   

   Algunas tareas o funcionalidades llevadas a cabo por cada miembro del equipo:  

* José Manuel González Gutierrez: Realización de la vista de tabla de censo web tomando información del subsistema votación y el subsistema autentificación, la función de eliminar un censo y añadir información adicional a los usuarios.  

* Francisco Batista Núñez: Encargado de las pruebas, ha llevado a cabo funcionalidades de exportación de los datos tomando información del subsistema votación y el subsistema autentificación. Además, se ha encargado de los merges y la comunicación con otros subsistemas.  

* José Manuel Maestre Rodríguez: Se ha encargado de funcionalidades de exportación de datos tomando información del subsistema votación y el subsistema autentificación, así como de Travis CI.  

* Antonio Martínez Rojas: Se ha encargado de implementar la funcionalidad para añadir usuarios al censo de una votación tomando información del subsistema votación y el subsistema autentificación, así como clonar los censos de una votación a otra para no tener que añadir los usuarios manualmente.  

* José Antonio Ferrete Molle: Encargado de documentación y ha implementado los estilos y mantenidos para que tuvieran concordancia con los otros subsistemas, encargado de hacer el subsistema accesible desde el resto de los subsistemas.

### Procesos para el desarrollo del trabajo  

  Cada tarea o problema por subsanar se hacía mediante una incidencia en la plataforma GitHub. Esto se reflejaba en el tablero específico para censo. Normalmente era asignado a la persona responsable de la funcionalidad o mas cercana a ella por similitud a sus funcionalidades pasadas para aprovechar el conocimiento que tenia adquirido de estas. En caso de que la carga fuera excesiva para una sola persona o esta ya tuviera demasiada caraga de trabajo se le asignaba a la siguiente más cercana siguiendo este criterio.  

  El proceso para desarrollar el trabajo a sido simple. En la organización Decide-Palkia se ha generado una rama “census-feature” la cual equivale a la rama “develop” del equipo si nos guiamos por Git Flow. De esta rama cada integrante creaba otra subrama con el nombre de la funcionalidad o cambio a realizar. Ahí se trabajaba en la funcionalidad, cuando esta era terminada la rama se mergeaba con census-feature. Cuando el incremento fuera importante o hubiera dependencias entre subsistemas las subramas de cada subsistema eran integradas con la rama principal. Todos los integrantes han ido realizando sus funcionalidades en paralelo. Debido a que las funcionalidades eran bastante disjuntas esto no han tenido problemas de cohesión y dependencias.  

  Antes de hacer un commit al servidor remoto el sistema debía haber probado la funcionalidad y comprobar que corrían todos los test. En el caso de lanzar un push al remoto y Travis fallar, el integrante debería reparar su código o subsanar el error.   


### Proceso para abordar futuros posibles cambios  

  Cualquier cambio que se debiera realizar se abordaría de la siguiente manera.  

  En primer lugar, se abrirá una incidencia en la plataforma GitHub. Esta será asignada a la persona adecuada como hemos indicado en el apartado anterior.  

  El desarrollo se llevaría a cabo como se ha indicado. Tras terminar Francisco (Encargado de los merges) se encargaría de integrar estos cambios con la rama principal.  

  A partir de ahí, teniendo en máster ya toda la nueva funcionalidad, este volvería a ser desplegado en Heroku  


### Entorno de desarrollo
Cada integrante del grupo tiene una forma de trabajar distinta, lo cual hace difícil consensuar un entorno de desarrollo que satisfagan las peticiones de todos los integrantes. Es por esto por lo que cada integrante posee un entorno de trabajo distinto. A continuación, se listan las distintas configuraciones del entorno de trabajo que han habido en el equipo:

| Sistema operativo | IDE | Entorno Virtual | Python | Docker | Git | Navegador |
|---|---|---|---|---|---|---|
| Máquina virtual Ubuntu 18.04 | Visual Studio Code 2019 | Sí | 3.6 | 19.03 | CLI | Google Chrome |
| Máquina virtual Ubuntu 18.04 | PyCharm Community Edition 2019 | Sí | 3.6 | 19.03 | CLI | Mozilla Firefox |
| Máquina virtual Ubuntu 19.10 | Visual Studio Code 2019 | No | 3.8 | 19.03 | CLI | Google Chrome |

Para comenzar a trabajar con el sistema, en primer lugar se debe clonar el repositorio mediante el uso del comando "git clone [URL del repositorio]".

En caso de trabajar con un entorno virtual, es necesario crearlo y después, activarlo (cada vez que se comience a interacturar con el ejecutable de python "manage.py" del proyecto). Para ello, una vez instalada la funcionalidad "venv":
* python3 -m venv <myenvname> (para crear el virtual environment).
* source <myenvname> (para activar el virtual environment, en la carpeta "bin" del mismo).
* deactivate (para desactivar el entorno virtual que se encuentre activo).

Una vez hecho esto, se ha de instalar los requisitos del proyecto. Esto se hace mediante la orden "pip install -r requirements.txt" en la raíz del proyecto.

Acto seguido, se ha de crear y configurar la base de datos local. Mediante los comandos:
* sudo su - postgres 
* psql-c "create user decide with password 'decide'"
* psql-c "create database decide owner decide"

A continuación, es necesario congigurar un archivo local_settings.py en el proyecto, en el cual se establecen las configuraciones necesarias para que el proyecto se despliegue.

Seguidamente, se ha de ejecutar la orgen "python manage.py migrate", para aplicar el modelo de datos, y la orden "python manage.py createsuperuser" para la creación del superusuario.

Finalmente, ejecutar la orden "python manage.py runserver" para desplegar la aplicación.

En cuanto a las pruebas, el equipo de desarrollo decide ejecutarlas en docker, para así replicar un entorno aislado y real, de tal forma que una funcionalidad es válida cuando pasa los tests en un entorno desacoplado como este.

Para ejecutar las pruebas:
* cd docker
* docker-compose up –d
* docker exec -ti decide_web./manage.py test

(La anterior información ha sido extraída del PDF de la práctica 2 de la asignatura Evolución y Gestión de la Configuración, relacionada con el despliegue del proyecto Decide: https://1984.lsi.us.es/wiki-egc/images/egc/7/7b/02-Decide-Install_1920.pdf)

# Gestión de incidencias

## Incidencias internas

En cuanto a la forma de gestionar las incidencias, en el caso de que el problema sea por algún fallo de un miembro de nuestro propio equipo de desarrollo, se creará una Issue donde se adjuntará el miembro o los miembros relacionados con ese error para que pueda tener constancia del fallo cometido.
El proceso será el siguiente:

1. Un miembro del equipo descubre un fallo en la aplicación, dicho fallo es de nuestro propio módulo. Lo que tendrá que hacer será:

2. Ir al repositorio en GitHub.

3. Crear una Issue de la siguiente forma: Un título descriptivo seguido de una descripción suficientemente elaborada, utilizando capturas de pantalla, indicaciones sobre el entorno (SO, Navegador…). Además, se añadirán etiquetas para clasificar de un vistazo la issue según de lo que se trate.

4. La creación de la issue será notificada en el grupo de Telegram del equipo.

5. Un integrante del grupo accederá al panel del proyecto y se asignará la issue.

6. Una vez solucionado, se avisará al resto de miembros del equipo de desarrollo para que comprobemos si realmente el problema ha sido resuelto.

7. Por último, si el problema ha sido solucionado con éxito, se cerrará la Issue, escribiendo al final un comentario que describa la solución realizada.

Ejemplo de incidencia (issue) : https://github.com/Decide-Palkia/decide/issues/66)

En esta Issue, se informa de un bug encontrado al hacer uso de la aplicación, se aportan capturas de pantalla e información sobre las condiciones del error.

Un miembro del equipo crea la Issue en el repositorio “Decide/Palkia” y asigna a ella los miembros relacionados con esa parte del código. Estos miembros son avisados vía Telegram por el grupo que usamos para comunicarnos. En este momento la Issue está abierta y los miembros asignados a esta tarea empiezan a trabajar en las modificaciones necesarias para el correcto funcionamiento.

Una vez el problema ha sido solucionado, se avisa a los otros miembros del grupo para que comprueben la solución. En este caso, se recrean las condiciones del error.
## Incidencias externas

Por otro lado, en nuestro grupo de trabajo hemos decidido, que al tener un mismo repositorio “Decide/Palkia” podemos crear Issues y adjuntar a los miembros del grupo con los que tenemos conflictos para que así vean el problema entre ambos subsistemas para poder solucionarlos.
El proceso será:
1. Un miembro del equipo descubre un fallo en la aplicación, dicho fallo no es de nuestro módulo. Lo que tendrá que hacer será:

2. Ir a GitHub, concretamente al repositorio “Decide/Palkia”

3. Crear una Issue de la siguiente forma: Un título descriptivo seguido de una descripción suficientemente elaborada, utilizando capturas de pantalla, indicaciones sobre el entorno (SO, Navegador…). Además, se añadirán etiquetas para clasificar de un vistazo la issue según de lo que se trate.

4. El equipo asignado será avisado por el grupo de WhatsApp del repositorio de “Decide/Palkia” y verá la Issue, en este momento realizará los cambios oportunos para solucionar el problema.

5. Una vez solucionado, se avisará al resto de miembros del equipo de desarrollo para que comprobemos si realmente el problema ha sido resuelto.

6. Por último, si el problema ha sido solucionado con éxito, se cerrará la Issue, escribiendo al final un comentario que describa la solución realizada.



### Gestión del código fuente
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
El desarrollo del presente módulo ha servido al equipo para tener una visión realista de lo que significa trabajar en el desarrollo de un proyecto, ya que se han tenido que definir multitud de reglas y normas para la interacción con el repositorio, tener reuniones formales, planear actuaciones y saber enfrentar situaciones de conflicto, saber gestionar las tareas y como llevarlas a cabo...

Gracias al desarrollo de este proyecto, el equipo ha ganado experiencia en el desarrollo de un proyecto en una organización considerablemente grande, así como habilidades a nivel técnico, como puede ser el uso del framework Django, la herramienta de control de versiones Git, etcétera.

El desarrollo del módulo de censo ha derivado en un incremento considerable, pero a continuación se listan un conjunto de mejoras que podrían realizarse como trabajo futuro:

* Refactorización del código. Sería ideal refactorizar el código, puesto que la nomenclatura de los métodos no es la adecuada, ni de las variables. También la estructura en métodos directos, que podrían estar ubicados en clases en lugar de como se plantean actualmente en el código.
* Creación de un "despachador" que unifique la exportación a distintos formatos, ya que actualmente, esta funcionalidad se lleva a cabo en 3 funciones distintas, en lugar de sacar "factor común".
* Añadir un formulario de selección que permita qué datos exportar desde el censo.
* Incluir un buscador para agilizar el proceso de buscar un censo concreto o un conjunto de censos.