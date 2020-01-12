# Documento del proyecto
Este es el documento del proyecto desarrollado por el equipo de Cabina de Decide-Palkia

## Índice

Dada la extensión del documento, se proporciona a continuación una lista de enlaces a cada uno de los apartados de los que está conformado para facilitar su legibilidad.

* [Resumen ejecutivo](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#resumen-ejecutivo)
* [Descripción del sistema](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#descripci%C3%B3n-del-sistema)
* [Visión global del proceso de desarrollo](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#visi%C3%B3n-global-del-proceso-de-desarrollo)
* [Entorno de desarrollo](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#entorno-de-desarrollo)
* [Gestión de incidencias](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#gesti%C3%B3n-de-incidencias)
* [Gestión del código fuente](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#gesti%C3%B3n-del-c%C3%B3digo-fuente)
* [Gestión de la construcción e integración continua](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#gesti%C3%B3n-de-la-construcci%C3%B3n-e-integraci%C3%B3n-continua)
* [Gestión de liberaciones, despliegues y entregas](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#gesti%C3%B3n-de-liberaciones-despliegue-y-entregas)
*  [Ejercicio de propuesta de cambio](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#ejercicio-de-propuesta-de-cambio)
*  [Conclusiones y trabajo futuro](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#conclusiones-y-trabajo-futuro)


***

## Resumen ejecutivo
En un principio, nuestro iba a encargarse de todo lo relacionado con el modulo de Decide, Cabina, pero al ver que no encontrábamos ideas para realizar y entre las que teníamos no había trabajo para todos los integrantes del grupo, decidimos realizar otras tareas y trabajos en Decide, sin descuidar nuestro módulo de Cabina. 

Dos de nuestros compañeros, David y Francisco, se encargaron de la parte realmente de Cabina, realizando un bot en Telegram para realizar las votaciones en el móvil. 

Por otra parte, Andrea y María del Carmen, se dedicaron a “darle” a Decide un aspecto más intuitivo y fácil para los usuarios, dotándola de una página de index donde los usuarios puedan registrarse o loguearse. Una vez ya dentro podrán realizar las votaciones que quieran o puedan realizar.  

Todo esto llevo a que otro compañero, Julián, se encargará a internacionalización de la página, pudiendo pasar de español a inglés, si así lo precisa el usuario. 

Por último, Vicente, se encargó de un módulo “huérfano” de Decide, Visualización. Así que realizo una página, donde al pulsar los botones que allí se pueden ver, muestra dos gráficos donde se pueden ver los votos de cada opción y sus porcentajes. 

Gracias a todo esto, Decide ha pasado de una página donde para pasar de un módulo a otro se poner directamente la url del módulo específico, junto a una id o a través del menú de administrador que te ofrecía, a otra donde cualquier usuario podría entrar y realizar diferentes operaciones, sin tener que conocer urls ni ids de los diferentes objetos o incluso poder realizar dichas operaciones en tu dispositivo móvil si tienes la aplicación de Telegram, facilitando su uso en otros entornos menos conocedores del mundo de la informática en general. 


Después de este resumen mas general, se mostrará a continuación una tabla donde se mostrarán los Indicadores del proyecto, que no es mas que una tabla donde se guardan constancia del número de horas trabajadas en el proyecto o el número de commits o líneas de código realizadas en el proyecto: 

### Indicadores del proyecto
(debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces)

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
|---|---|---|---|---|---|---|
| Anglada Reina, Andrea | 62 | 20 | 226 | 0 | 13 | 1. Refactorización de la cabina, 2. Proceso guiado de votación, 3. Cabina con opciones múltiples |
| Arenas Zayas, María del Carmen | 69 | 35 | 615 | 5 | 5 | 1.-Elaboración del login/registro/logout/profile (lógica), 2.- Maquetación de las vistas login/registro/logout/profile/index (usabiliad de la página y unificación del estilo). |
| Gaitán Barrientos, Francisco | 45 | 9 | 270 | 7 | 4 | 1.Habilitar la visualización de opciones en el chat del bot en Telegram, 2.Envío del voto encriptado desde el bot de Telegram |
| Gil Baeza, David | 80 | 41| 589 | 8 | 15 | 1. Base del Bot de junto a la implementación del login a través de él 2. Integración de la nueva votación con el Bot |
| González Code, Julián | 35 | 15 | 584 | 0| 5 | 1. Internacionalización de decide 2.Unificación del idioma usado en decide |
| López Vázquez, Vicente | 32 | 5 | 206 | 3 | 5 | 1. Elaboración de gráficos para mostrar los resultados de las votaciones |
| TOTAL | tHH | tXX | tYY | tZZ | tII | Descripción breve |

* David Gil: He medido las líneas de código usando el comando de git: "git log --author="<author>" --oneline --shortstat", sumando todas las inserciones realizadas por mí en los commits en las ramas master de los dos repositorios. Esto suma 689, que eliminado 100 líneas por dejar un margen, serían 589.

*Vicente López Vázquez: Las líneas de código referentes a generar colores aleatorios, excepto la de color_por_opcion están sacadas de: https://desarrolloweb.com/articulos/2005.php

### Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:

* Decide-Palkia-Votación: Como algunos de nuestros compañeros han estado realizando diferentes vistas para decide, nos hemos integrado con votación en la medida de que cuando un usuario tiene votaciones asignadas y activas, se le pueda mostrar una lista de todas ellas, donde se muestran diferentes datos de la votación, y también dando la opción de poder votar, donde se han añadido todos los campos nuevos creado por ellos. 
También esta integrado el Bot con este módulo, pues desde el Bot se puede votar y contempla los nuevos cambios que han implementado. 
* Decide-Palkia-Censo: Como he comentado en el punto anterior, una de nuestras compañeras realizo el login, por tanto, se implementaron todos los nuevos campos en dicho formulario para que censo pueda recoger dichos datos de manera correcta y pueda asignarle las votaciones que dichos usuarios puedan realizar y por tanto que se muestren en la lista de votaciones.


Todas las integraciones que se han llevado a cabo por nuestra parte, como añadir nuevos campos en los formularios y en el Bot y se han explicado en los párrafos de arriba, se han realizado en la rama de la organización “booth-integration” y en la rama "develop-integration" en el caso del Bot, en su propio repositorio. Las ramas de las integraciones finalmente se han mergeado en "master" en ambos casos. 

Todos los cambios hechos para integrar, ya sean de nuestro módulo o de algún otro, estarán mergeados en la rama develop y por último, con todo hecho y testeado, en la rama master de la organización.  

***

[**Volver al índice**](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#documento-del-proyecto)

***


## Descripción del sistema

La aplicación de Decide originalmente contaba con una funcionalidad básica de votación mediante un formulario de opción única. El equipo ha querido modificar varios módulos de los que se componía la aplicación para mejorarla, además del asignado inicialmente:

* Cabina
* Visualización
* Autenticación

A su vez, los miembros del equipo se han dividido en dos proyectos. Por una parte, se han realizado mejoras funcionales y no funcionales sobre la aplicación web de Decide, creando una página web más accesible y con una mejor estética. Por otra parte, se ha desarrollado un bot para la plataforma de Telegram, la cual tiene soporte móvil lo cual permite que la aplicación sea más accesible.

### Requisitos planteados

Durante las primeras reuniones con los demás módulos del proyecto principal, se llegó a una serie de acuerdos con respecto a la integración entre los diferentes módulos. Dado que se decidió que se iba a emplear una integración completa del proyecto, se tomaron en cuenta los cambios que iban a realizar otros equipos y como repercutiría en nuestro desarrollo de la aplicación, tomando estos cambios como un requisito más a satisfacer si se quería realizar dicha integración.

1. Se desea implementar una interfaz más intuitiva y accesible mediante el uso de plantillas de páginas web convencionales.
1. Crear un mejorado sistema de autenticación y edición para los usuarios, con el que puedan registrarse y entrar en la página de manera sencilla, además de tener acceso a su perfil para poder modificarlo.
1. El proceso de votación debe estar guiado para el usuario desde el momento que muestre la iniciativa de querer realizar una votación. Debe ser rápido, caro y sencillo para el usuario final.
1. Se quiere ofrecer una completa internacionalización a la página, para que pueda usarse por usuarios con cualquier lengua. En principio los idiomas principales serán español e inglés, pero debe poderse extender a otras lenguas.
1. La cabina de votación deberá estar adaptado a las votaciones para el congreso y la presidencia tal y como se ha decidido en las reuniones de integración.
1. Se debe poder votar mediante otras vías, no ser accesible únicamente a través del ordenador.
1. La visualización de resultados debe ser amigable, haciendo uso de elementos gráficos.

### Funcionalidades de la solución planteada

Dados los requisitos planteados anteriormente, se presentan a continuación esquemáticamente las funcionalidades de la solución propuesta por el equipo de desarrollo, así como la arquitectura y los componentes de dicha solución.

1. Nuevo sistema de **autenticación y registro**. Los usuarios tendrán que proporcionar adicionalmente sexo, edad y localidad al realizar su registro en la página. Esto ha sido añadido para que se puedan tener estadísticas más variadas a la hora de mostrar los resultados de las votaciones. Además de la refactorización de los métodos de login, logout y registro, se ha añadido la posibilidad de acceder a un perfil personal en el cual el usuario puede consultar y modificar sus datos. La funcionalidad al completo ha sido desarrollada utilizado el framework de Django. Se ha utilizado el patrón MVC para el desarrollo de esta funcionalidad haciendo uso de clases de Django como la clase Forms para la creación y manipulación de formularios. También se han añadido comprobaciones adicionales a estos métodos de cara al servidor.

2. **Proceso guiado de votación**. Las votaciones originalmente no contaban con un proceso guiado en el proyecto principal, ya que había que acceder a ellas a través de URL, para lo cual necesitábamos conocer a priori el identificador de la votación. Utilizando también el framework de Django se ha seguido empleando el patrón MVC para crear esta nueva funcionalidad, la cual consiste en enlazar un botón en la página principal con una lista de votaciones que son propias del usuario. Utilizando los objetos de Django, se hacen las comprobaciones oportunas a las votaciones que se muestran e esta página (si son accesibles para el usuario logado, si el momento actual está comprendido entre las fechas de inicio y finalización de la votación, entre otras). Una vez recuperadas todas las votaciones, estas se muestran al usuario, el cual puede decidir qué votación quiere y mediante un solo click, puede acceder a la votación elegida.

3. **Nueva cabina** de votación con opciones múltiples. Dado a que el grupo ha decidido integrarse con los demás módulos de la página, era primordial crear un tipo de votación múltiple ya que las votaciones para el congreso y la presidencia lo exigen. La cabina de votación ha sido totalmente refactorizada y adaptada al patrón MVC para seguir la homogeneidad de patrón en el propio equipo de desarrollo. La cabina original, ha sido trasladada a este patrón, añadiendo nuevas comprobaciones que en la anterior, hecha en Javascript, no se hacían. Todo esto ha sido refactorizado sin afectar a la comunicación con el modulo de store, el cual está encargado de guardar los votos, ya que estos se envían de la
misma manera: una petición POST con los datos en formato JSON. Además, la nueva cabina cuenta con opciones múltiples ya que nos permite elegir tanto presidente (opción única y de obligatoria selección, con opción a voto nulo) como diputados (opción múltiple, pudiéndose mandar en blanco). Ambas elecciones (tanto la elección del presidente como de los diputados) se mandan a la cabina para su posterior encriptación. El método de la encriptación sigue siendo el mismo, solo que la opción a encriptar pasa por una reestructuración de manera que se separan los ids de los candidatos elegidos por “000”, lo cual se debe tener en cuenta para la posterior desencriptación.

4. **Internacionalización** de la aplicación web. La internacionalización se ha realizado mediante el uso de la librería i18n, la cual se ha integrada en el proyecto Django que ha desarrollado el equipo. Se proporciona en la aplicación, un botón de selección de idioma mediante el cual el usuario tiene la posibilidad de cambiar toda la aplicación al idioma deseado (y disponible). La librería proporciona un sencillo método de traducción con el cual se pueden añadir todos los idiomas que se deseen a la página, modificando el archivo de traducciones  para ello. La librería escogida funciona siempre que en las plantillas html se referencie a las palabras que se deseen traducir mediante la palabra “trans”, lo cal ha hecho que nuestra interfaz sea totalmente traducible.

5. **Visualización gráfica** de los resultados. Esta funcionalidad, a diferencia de las anteriores las cuales necesitaban de un mayor procesado de datos para el servidor, se limita al uso de Javascript y componentes HTML para su implementación. Se han creado varias funciones de recuento de votos por opción, obtención de porcentajes, calculo total de número
de votos, entre otras, para mostrar los resultados de la votación. Además, se han añadido funciones para el estilo y creación de las gráficas para que el resultado sea visual y agradable al usuario. Cabe destacar, que se pensaba ofrecer más opciones tras la integración total de la plataforma al añadir la votación para el congreso y presidencia, pero por la poca participación del equipo encargado del subsistema de postprocesado, no hemos conseguido que la visualización sea acorde al nuevo voto y ha sido mejorada con menos funcionalidades de las que se tenía prevista.

6. Integración de funcionalidad de cabina completa en **bot de Telegram**. El desarrollo del bot de telegram se ha realizado en un proyecto separado, en paralelo a la aplicación principal de Decide. Para esta funcionalidad se han creado dos archivos Python principalmente (además de los tests). El archivo “bot.py” el cual es el que se encarga del funcionamiento del bot. En este archivo encontramos dos tipos de método principalmente. Por una parte, el método encargado de la identificación de comandos que introduce el usuario (“/start”, “/login”, entre otros) y por otra parte tenemos el método encargado de todo texto que el usuario mande que no sea un comando. Este método posee una lógica mucho más compleja ya que debe funcionar como una máquina de estados e identificar, en que estado se encuetra el bot y en función de ello dar un valor al valor introducido. También encontramos el archivo “auxiliar.py” que es el encargado de comunicarse con la base de datos. El bot utiliza una base de datos, también paralela, de sqlite. Esta base de datos guarda información que no interesa a la aplicación principal de Decide (como estados por los que pasa el bot, token del chat de Telegram para la identificación del usuario, entre otras).

### Enumeración de cambios

En la siguiente enumeración, se incluirán específicamente los cambios que ha realizado el equipo de desarrollo para el proyecto, incluyendo cambios funcionales y no funcionales.

1. Creación de plantilla index y menú de navegación utilizando estilos de Bootstrap
2. Refactorización de métodos de autenticación con nuevas comprobaciones
3. Creación de plantillas de login, registro y perfil del usuario
4. Creación de plantillas para lista de votaciones y mejora del estilo de la cabina
5. Añadido proceso guiado de votación más intuitivo para el usuario
6. Refactorización del código de la cabina añadiendo opciones multiples
7. Creación de 0 de bot de Telegram implementando la funcionalidad de la cabina
8. Añadidas gráficas con los resultados de la votación
9. Internacionalización completa de la página y traducción al inglés y español


***

[**Volver al índice**](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#documento-del-proyecto)

***


## Visión global del proceso de desarrollo

Nuestro grupo ha desarrollado incrementos funcionales para el módulo de Cabina. Tras una reunión de primera toma de contacto, se realizó un brainstorming de ideas, de las cuales se consensuaron unas cuantas para los incrementos funcionales, las cuales podemos categorizar en 2 grandes bloques. Por un lado, tenemos las que se desarrollarían dentro de la propia aplicación de decide, y por otro, las que son externas a la aplicación de decide.

Primero, abarcaremos una visión global de los incrementos funcionales desarrollados dentro de la propia aplicación de decide. Aquí podemos encontrar el incremento funcional de Maria del Carmen, Julián, Vicente y Andrea. En general, todos tuvieron que empezar por aprender sobre Django, y a manejarse dentro de la aplicación. Luego más concretamente, cada uno tuvo que abarcar distintos aspectos de su incremento funcional:

- Maria del Carmen: Tuvo que desarrollar una nueva interfaz de registro y login para la aplicación. Comenzó averiguando como tratar las credenciales del usuario, y a partir de ahí amplió el modelo, lo cual sirvió para la integración y seguidamente desarrolló la interfaz de login empleando HTML y CSS. Para lograr un mejor resultado manejando esto último, empleó Boostrap de cara al diseño de la interfaz.

- Vicente: Se ha encargado de hacer una interfaz en la que consultar estadísticas sobre las votaciones. Para ello, además de Django, ha tenido que tratar con Javascript. Empleó Canvas para hacer las gráficas y se encargó de hacer la visualización de estas también.

- Julián: Se encargó de la internacionalización de la Página. Para ello, configuró las librerías de i18n en el proyecto, y se encargó de traducir las vistas del proyecto para su traducción. Además, es escalable, de forma que podrían llegar a configurarse más idiomas en el futuro. Al principio, tuvo que enfrentarse a la configuración que esto llevaba y del idioma, hasta que al final consiguió traducir las páginas HTML.

- Andrea: Se encargó de la parte de visualización de las votaciones disponibles, ya que la aplicación de base no disponía de un listado de ellas, y además se encargó de hacer una cabina de votación, desde la cual, para una votación tu pudieses elegir qué opción querías votar y enviarlo. Durante el proceso, tuvo que enfrentarse a como realizar el envío del voto, así como tratar con la  encriptación de este para su posterior almacenamiento, tratando tanto archivos HTML, como Javascript, y el propio código de decide, así como configurar llamadas a la Decide empleando la librería requests de Python.

Por otro lado, fuera de la propia aplicación de Decide, se procedió a desarrollar un bot en Telegram. La idea del bot era permitir el login a través de este, y que cualquier usuario ya logeado pudiese votar en el sistema. Es por ello que se hizo de forma totalmente independiente a la aplicación de Decide. Además, dado que el bot requeriría guardar la información que manda el usuario, así como distinguir cuando el usuario se estaba logeando, etc….Se incorporó al bot una base de datos aparte en SQLite 3 para poder manejar los datos necesarios en las distintas transacciones. Las llamadas a decide se realizarían mediante llamadas GET y llamadas POST. Los miembros que trabajaron en el bot son David y Francisco. Los distintos aspectos que tuvieron que abarcar durante el incremento funcional de cada uno fueron:

- David: Se encargó del montaje inicial del bot. Para ello, empleó la librería de Python pyTelegramBotApi. Preparó los primeros mensajes, se encargó de montar la base de datos del bot y se encargó de implementar el login con la aplicación de Decide.

- Francisco: Se encargó de implementar la opción a votar a través del bot. A partir del id de la votación, permite obtenerla y que se lleven las opciones a la pantalla y que el usuario decida que votar, y a partir de ahí que se envíe el voto del usuario a Decide.

### Procesos para el desarrollo del trabajo

Debido a que como hemos dicho, los incrementos funcionales estaban separados en 2 categorías bien diferenciadas, el desarrollo de trabajo ha sido distinto entre los integrantes del grupo. Primero de todo, todos emplearon Git
como herramienta de control de versiones y de gestión de código. Se crearían las tareas correspondientes a lo que debían desarrollar siguiendo los patrones acordados, y a partir de ahí cada uno trabajaría sobre una rama propia.

Los que desarrollaron un incremento funcional dentro de la aplicación de Decide, comenzaron a investigar cada uno en su rama su incremento funcional y a trabajar con la aplicación. Se generaron pequeñas dependencias entre ellos, ya que algunos compartían vistas y otros. Se empleó WhatsApp como herramienta de comunicación, y se fueron identificando las distintas dependencias que salían entre los desarrollos llevados en paralelo por Julián, Mari Carmen, Andrea y Vicente. 
Tras desarrollar investigar inicialmente como realizar su funcionalidad e ir resolviendo las distintas dependencias, dejaban su rama con su tarea realizada y procedían a mergearla en la rama booh-principal, la cual servía para luego unir todos los incrementos desarrollados por ellos.

Paralelamente, David y Fran fueron desarrollando en un repositorio aparte, las funcionalidades del bot. El proceso era el mismo: Dejaban una rama sobre la que se procedería a implementar los incrementos, fueron desarrollando las funcionalidades del bot. En este caso concreto, primero fue necesaria la implementación del incremento funcional de David para que Fran pudiese realizar el suyo.

Los miembros realizarían test de sus respectivas funcionalidades, y la aplicación de Decide y el Bot serían configurados y desplegados aparte, de forma que pudiesen realizar la comunicación estando desplegados.

### Proceso para abordar futuros posibles cambios

De cara a abortar posibles cambios, dependería de en qué parte fuese, si en la propia aplicación de Decide o en el bot de Telegram. Dentro de la propia aplicación de Decide, cualquier cambio se abarcaría de forma parecida a como se han descrito los anteriores incrementos funcionales. Se crearía una rama nueva siguiendo la nomenclaura establecida, se investigaría, se llevaría a cabo su producción, y se resolverían posibles dependencias con vistas y código que tuviesen anteriores incrementos funcionales. Donde puede que variase más el proceso, sería en el bot. Imaginemos que queremos implementar el siguiente incremento funcional: Añadir un comando de `/help` que muestre al usuario el funcionamiento de los otros comandos existentes. Pues bien, de cara a poder resolverlo, se llevaría a cabo el siguiente proceso:

- Se crearía la actividad y se asignaría a uno de los miembros que ha trabajado con el Bot.

- Se crearía una nueva rama en la que el asignado deberá desarrollar el nuevo incremento funcional.

- El desarrollador llevaría a cabo su proceso de investigación y de implementación del nuevo incremento funcional en dicha rama.

- Una vez lo tiene implementado, se encargaría de testear dicha funcionalidad en Telegram, empleando datos existentes en la aplicación de decide para provocar la casuística necesaria para el testeo de la nueva funcionalidad. En este ejemplo concreto, el usuario no requeriría de login ni de ningún tipo de información relevante a la votación, y se podría testear simplemente escribiendo /help al bot Decide Palkia en Telegram. Si la funcionalidad esperada está bien implementada, el usuario recibiría una lista con los distintos comandos disponibles en el bot, así como la explicación de para qué sirve cada uno de ellos.

- Por último, sería mergeado el incremento funcional realizado a la rama máster del repositorio del bot.

A partir de ahí, teniendo en máster ya toda la nueva funcionalidad, este volvería
a ser desplegado en Heroku.

Como conclusión, se puede observar que los incrementos funcionales han tenido un proceso de desarrollo muy variado y que cambiaba bastante en función de si pertenecía a la propia aplicación de Decide, o de si pertenecía al bot de Telegram que fue implementado aparte. Mientras que la aplicación de Decide sí permitió un trabajo más paralelo entre los que trabajaron en él, a costa de tener pequeñas dependencias que tenían que ir resolviendo por el camino, el bot al principio, debido a que el resto de incrementos dependían primero de que fuese desarrollado el incremento funcional de login desde el
bot, provocó un trabajo secuencial, pero tuvo la ventaja de que los desarrolladores no sufrieron tantos cambios durante el proceso, debido a que era una funcionalidad desarrollada de forma totalmente independiente.



***

[**Volver al índice**](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#documento-del-proyecto)

***


## Entorno de desarrollo

En el siguiente apartado se procede a detallar el entorno de desarrollo empleado por los miembros del equipo para el desarrollo del proyecto.

En general se ha optado por la utilización de un entorno dentro de una máquina virtual con sistema operativo Ubuntu, como se recomendaba en las clases de prácticas, ya que la mayoría de integrantes tienen como sistema operativo base **Windows 10**.

* ### Anglada Reina, Andrea
| Programa usado | Versión | Porqué se ha empleado | Orden |
|---|---|---|---|
| Virtual Box | 6.0.12 | Herramienta para crear una máquina virtual donde dejar el entorno de desarrollo.  | 1 |
| Ubuntu | 19.04 (64 bits) | Es el sistema operativo que se nos recomendó a todos los alumnos en las clases de prácticas| 2 |
| Firefox Browser | 71.0 (64 bits) | Navegador donde se han llevado a cabo todas las comprobaciones | 2* |
| Visual Studio Code | 1.41.1 (64 bits) | Se ha utilizado como entorno de desarrollo de todas las funcionalidades asignadas  | 3 |
| Github Desktop | 2.2.4 (64 bits) | Interfaz gráfica utilizada para simplificar la gestión del código fuente del repositorio | 4 |
| DataGrip | 2019.3.1 (64 bits) | IDE multiplataforma para bases de datos, empleado para visualizar los datos insertados durante el desarrollo | 5 |

* ### Arenas Zayas, María del Carmen
| Programa usado | Versión | Porqué se ha empleado | Orden |
|---|---|---|---|
| Virtual Box | 6.0.12 | Herramienta para crear una máquina virtual donde dejar el entorno de desarrollo.  | 1 |
| Ubuntu | 19.04 (64 bits) | Es el sistema operativo que se nos recomendó a todos los alumnos en las clases de prácticas| 2 |
| Firefox Browser | 71.0 (64 bits) | Navegador donde se han llevado a cabo todas las comprobaciones | 2* |
| Visual Studio Code | 1.41.1 (64 bits) | Se ha utilizado como entorno de desarrollo de todas las funcionalidades asignadas  | 3 |
| DataGrip | 2019.3.1 (64 bits) | IDE multiplataforma para bases de datos, empleado para visualizar los datos insertados durante el desarrollo | 4 |
| Selenium | 3.16.1 | Se ha usado la extensión de Firefox para la realización de las pruebas de vistas | 5 |

* ### Gaitán Barrientos, Fancisco
| Programa usado | Versión | Porqué se ha empleado | Orden |
|---|---|---|---|
| Virtual Box | 6.0.12 | Herramienta para crear una máquina virtual donde dejar el entorno de desarrollo.  | 1 |
| Ubuntu | 19.04 (64 bits) | Es el sistema operativo que se nos recomendó a todos los alumnos en las clases de prácticas| 2 |
| Visual Studio Code | 1.41.1 (64 bits) | Se ha utilizado como entorno de desarrollo de todas las funcionalidades asignadas  | 3 |
| DB Browser for SQLite | 3.11.2  | Es una herramienta de software libre que permite realizar operaciones y modificar bases de datos en SQLite. Ha sido necesaria para el manejo de la base de datos externa del bot de telegram | 4 |
| Postman | 7.13.0  | Herramienta utilizada para testear lasllamadas get y post realizadas a Decide de unamanera más rápida | 5 |
| Telegram Desktop | 5.13.1 |  Versión de escritorio de la aplicación de Telegram empleada para probar el bot | 6 |

* ### Gil Baeza, David
| Programa usado | Versión | Porqué se ha empleado | Orden |
|---|---|---|---|
| Ubuntu bash | 18.04 | Herramienta descargada desde Microsoft Store usada como máquina virtual para arrancar y ejecutar pruebas en local  | 1 |
| PyCharm Professional | 2019.2.5 | IDE usado para realizar los incrementos por su usabilidad, potencia e integración con git | 2 |
| Google Chrome | 79.0 | Navegador usado para todas las pruebas de usuario realizadas  | 3 |
| Docker Desktop | 2.1.0.4 | Instalado en Windows 10 Pro para algunas pruebas realizadas  | 4 |

* ### Gonzalez Conde, Julián
| Programa usado | Versión | Porqué se ha empleado | Orden |
|---|---|---|---|
| Virtual Box | 6.0.12 | Herramienta para la creación de una máquina virtual con Ubuntu y el entorno de desarrollo.  | 1 |
| Ubuntu | 19.04 (64 bits) | Es el sistema operativo recomendado para todos los alumnos en las clases de prácticas| 2 |
| Google Chrome | 79.0 (64 bits) | Navegador donde se han realizado las pruebas de internacionalización | 3 |
| Visual Studio Code | 1.41.1 (64 bits) | Se ha utilizado como entorno de desarrollo del incremento funcional  | 4 |
| Github Desktop | 2.2.4 (64 bits) | Interfaz gráfica utilizada para simplificar la gestión del código fuente del repositorio | 5 |


* ### López Vázquez, Vicente
| Programa usado | Versión | Porqué se ha empleado | Orden |
|---|---|---|---|
| Virtual Box | 6.0.12 | Herramienta para crear una máquina virtual donde dejar el entorno de desarrollo.  | 1 |
| Ubuntu | 19.04 (64 bits) | Es el sistema operativo que se nos recomendó a todos los alumnos en las clases de prácticas| 2 |
| Firefox Browser | 71.0 (64 bits) | Navegador donde se han llevado a cabo todas las comprobaciones | 2* |
| Visual Studio Code | 1.41.1 (64 bits) | Se ha utilizado como entorno de desarrollo de todas las funcionalidades asignadas  | 3 |
| Google Chrome | 79.0 (64 bits) | Navegador donde se han realizado todos los test | 4 |
| Selenium | 3.16.1 | Se ha usado la extensión de Chrome para la realización de las pruebas de vistas | 5 |

2*: Navegador predeterminado que viene al instalar Ubuntu

***

[**Volver al índice**](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#documento-del-proyecto)

***


## Gestión de incidencias
El procedimiento de actuar en el caso de encontrar errores o incidencias suele variar en el caso de que la incidencia se produzca de forma interna, es decir, en el propio equipo o externa, refiriéndonos a la integración entre subsistemas. Tras la verificación de la incidencia, habría que identificar cual sería el alcance de dicha incidencia, es decir, módulos y personas afectadas por dicha incidencia.

El alcance es necesario determinarlo para restringir dicha incidencia a un solo proyecto o a varios. Si la incidencia afecta a más de un proyecto estaríamos hablando de incidencias externas, y si solo afectan a un subsistema serían incidencias de carácter interno.

La forma de reportar dichas incidencias sería mediante la creación de issues en Github. Detallaremos, a continuación, el proceso de generar incidencias y sus correspondientes issues a continuación dependiendo de si estas son internas o externas, como hemos explicado anteriormente.

### Incidencias externas

Dentro de las incidencias externas se han tratado generalmente dos tipos: Reporte de errores y peticiones de cambios.

* Reporte de errores. Si un integrante encuentra la existencia de un error a la hora de utilizar funcionalidades de otros subsistemas, realiza los pasos que se describen a continuación:
  1. Verifica que realmente el error se produce realizando los pasos con los que ha obtenido el error anteriormente.
  2. Realiza una issue en la que explica deltalladamente el error producido y mostrando los pasos a seguir para realizar el error. Adicionalmente, se recomienda acompañarlo de capturas para que el subequipo afectado tenga mayor facilidad a la hora de reproducirlo.
  3. Se asigna a la issue las etiquetas de "error" y las correspondientes a los dos subequipos afectados.
  4. Se asigna a la issue dos responsables los cuales deberán encargarse de la resolución del error hasta el cierre de la issue. Los responsables pueden cambiar durante el proceso de resolución de la issue cambiando la asignación de la misma.
  5. Se asigna a la issue los dos proyectos vinculados a los subsistemas afectados para que ambos equipos puedan manejar la issue facilmente.

  Una vez generada la issue, se procede a su resolución. Generalmente se realiza mediante comentarios en la misma, donde 
  ambos responsables hacen lo posible por solucionar el error lo más rápido que puedan. Una vez la parte que genera la 
  incidencia consigue solventar el error encontrado, se procede al cierre de la misma. Un ejemplo de incidencia de error 
  es el siguiente generado por el equipo de cabina: https://github.com/Decide-Palkia/decide/issues/103

* Peticiones de cambio. Para la integración de los subsistemas, los equipos han realizado diversas peticiones de cambio con el objetivo de crear una plataforma uniforme. Generalmente la petición de cambio es mucho más ágil que el reporte de errores y tan solo consta de los siguientes pasos:
  1. Identificar elemento de otro módulo o própio que debe ser modificado para conseguir que la página esté integrada en su conjunto.
  2. Crear Una issue en la que se pida el cambio identificado.
  3. Se asigna a la issue las etiquetas de "integration" y las correspondientes a los dos subequipos afectados.
  4. El equipo receptor de la petición debe responder a dicho cambio, pudiendo aceptarlo, rechazarlo o negociarlo mediante comentarios en la propia issue.
  5. Se asigna la issue al emisor de la misma.
  6. Se negocia la petición hasta que la negociación finalice y se cierra la issue.

### Incidencias internas

El proceso de generación de incidencias internas es muy similar al trato de las incidencias externas, ya que en general ha sido el grupo de cabina el que ha definido el formato de creación de incidencias y los demás equipos han decidido adaptar el mismo formato.

El proceso es básicamente el mismo con la diferencia de que a la hora de generar una incidencia del grupo cabina, solo se le asigna este proyecto a la issue. Las incidencias generadas dentro del equipo deben llevar siempre la etiqueta identificativa "booth" y deben estar asignadas al menos a un miembro.
Las issues internas han sido generalmente de dos tipos.

* Reporte de errores
* Asignación de tareas

El proceso de reporte de errores como se comenta, es el mismo que el descrito en el apartado anterior con las diferencias especificadas. En este caso, las issues deben tener la etiqueta "bug" y generalmente también se le asigna una etiqueta referente al alcance del error "High" o "Low". En general los asignados en el reporte de errores son 2 personas, aunque pueden darse caso en el que el error afecte a todos los integrantes del grupo y en este caso la issue se asigne a todos.
A continuación, se muestra un ejemplo de issue interna referente a un reporte de error: https://github.com/Decide-Palkia/decide/issues/161

Para los dos tipos de issues ya mencionados, existirán dos estados, abierta si la incidencia aún no fue resuelta, y cerrada si esta ya fue resuelta. Por ello, cuando la incidencia sea resuelta, esta debe ser cerrada por el miembro del equipo encargado de resolverla como se han indicado en los pasos anteriores que muestran como generar una incidencia.



***

[**Volver al índice**](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#documento-del-proyecto)

***


## Gestión del código fuente

La gestión del código fuente se ha llevado a cabo mediante el software de control de versiones Git. El equipo en general se ha decantado por esta herramienta ya que es la más utilizada actualmente además de ofrecer un sistema de control de versiones distribuido. La elección de un sistema de control de versiones distribuido frente al uso de uno centralizado es principalmente para evitar conflictos a la hora de subir cambios, ya que el subequipo está conformado por 6 miembros y el proyecto en total cuenta con 4 subequipos, lo que da lugar hasta a 24 desarrolladores trabajando en el mismo proyecto. Esta elección, nos proporcionará una forma de trabajar mucho más cómoda a la hora de realizar integraciones con los demás subequipos. También, en el proyecto en general, se ha decidido usar como apoyo la plataforma Github, donde poder conectarse con los demás desarrolladores y mantener el proyecto en común. Gracias también, a varias funcionales que dispone Github, se ha tenido mayor facilidad a la hora de gestionar las tareas y las incidencias, con el uso de su herramienta de “Projects” y su sistema de “Issues”, lo que ha permitido una mejor comunicación tanto interna como externa.

### Herramientas usadas por el equipo

Además del uso del sistema online como conexión y vía de comunicación, algunos de los integrantes del equipo han usado diversas herramientas para la gestión del código fuente principalmente, aunque algunos miembros han realizado esta gestión usando la consola de comandos. Las principales herramientas utilizadas han sido:

* Github Desktop: Se trata de una aplicación de escritorio que sirve como interfaz gráfica para
realizar gestión del código. Es bastante rápida e intuitiva, lo cual facilita la tarea de subir código
al repositorio.
* GitKraken: Al igual que Github Desktop, se trata de otra interfaz gráfica. Esta es mucho más
sofisticada ya que adicionalmente permite tener un mejor control de todas las ramas que
existen en el repositorio.
* Extensión de Pycharm: PyCharm es el IDE el cual posee una extensión que ofrece una interfaz
gráfica, similar a las anteriores, en las que también se puede realizar un ágil control de
versiones sin el uso de comandos.

Se ha elegido usar generalmente una interfaz gráfica ya que esta simplifica mucho el trabajo
de hacer commit o mandar cambios al repositorio, los elementos son más gráficos y
conociendo el uso de comandos Git, estas aplicaciones sirven para simplificar la gestión del
código.


### Formato de los commits

Para realizar commits se estableció una estructura común para todos los miembros del grupo Decide-Palkia. Este consenso se llevo a cabo para que el formato fuera homogéneo en todo el repositorio. Por otra parte, no se indicó el idioma en el que realizarlo, por ello, algunos optaron por hacerlo en inglés mientras se pueden observar otros hechos en español. El formato de los commits estuvo disponible para consultar en cualquier momento en la página principal de la wiki del repositorio que se encuentra a continuación: https://github.com/Decide-Palkia/decide/wiki. El formato sigue el estándar Git Commit Msg y es el siguiente:

`<type>(<scope>): <subject>`

`<body>`

`<footer>`

Donde algunos de los posibles valores de type son:

*  feat: Para indicar funcionalidades
*  fix: Para correcciones
*  docs: Para añadir cambios a la documentación
*  style: Para cambios referentes al css y estilo de la aplicación
*  refactor: Para refactorizaciones de código
*  test: Para subida de nuevos tests
*  chore: Para actualizar tareas pertenecientes al core de la aplicación

Aportar un tipo es obligatorio a la hora de realizar commits. También se puede aportar opcionalmente un scope, el cual puede tomar los siguientes valores:

*  init
*  runner
*  watcher
*  config
*  web-server
*  proxy
*  etc. (no es obligatorio que sea una de las anteriores)

Como se dice, el scope no es obligatorio, al igual que el body o el footer. El subject al igual que el type deben proporcionarse obligatoriamente ya que se ha considerado que son indispensables para la comprensión del commit, por lo siempre han de aportarse. Aún habiendo aplicado reglas muy concretas de realización de commits, algunos no siguen esta estructura, aunque estos pertenezcan a una minoría.

En cuanto a la frecuencia de la realización de commits, no se ha estandarizado nada en el grupo común de la aplicación. En el equipo de desarrollo en particular tampoco se ha seguido ningún estándar pero se determinaron varias pautas dependiendo del contenido del commit:

*  Funcionalidades. Cada miembro del equipo trabajo exclusivamente en sus funcionalidades, las cuales estaban perfectamente definidas como puede verse en el apartado de Issues de Github. Un miembro debía realizar un commit cada vez que obtuviese un incremento funcional de su tarea. Este incremento no debía estar obligatoriamente probado (aunque si se recomendaba) en el caso de que no se suban  los cambios al repositorio remoto. Solo se podían subir cambios en el caso de obtener un incremento funcional testeado.

*  Correcciones. En el caso de la reparación de fallos, el commit con el arreglo nuevamente probado debía realizarse y subirse tan pronto como fuese posible. De manera general, se pedía a los miembros del grupo de cabina que si se reportaba un fallo relacionado con una funcionalidad que el perteneciera, se tardase menos de 24 horas en realizar un commit con la reparación del mismo.

También cabe mencionar, que como medida preventiva para que el repositorio no recibiera demasiados commits innecesarios, se estableció que ningún miembro podría hacer más de 5 commits al día. Este número de commits solo podría ser sobrepasado en el caso de que los commits fuese para realizar corrección de errores

### Gestión del repositorio

El repositorio utilizado para la gestión del código de Decide-Palkia ha sido común para todos los equipos de los subsistemas. Esta decisión se tomo antes del comienzo del desarrollo dado a que todos los equipos tenían pensado realizar una integración del sistema final, por lo que era coherente que todos los miembros tuviesen acceso al repositorio común y saber en que estado se encontraba el avance de todos los equipos.

Debido a que el repositorio del proyecto debía compartirse entre más de 20 desarrolladores, se tomaron varias medidas en su uso para evitar conflictos, además de estableces una pequeña jerarquía.
El repositorio tiene las ramas principales de master y develop que no deben usarse por ningún miembro individualmente. Estas ramas solo han sido utilizadas durante reuniones celebradas por los coordinadores de cada uno de los subgrupos. En estas reuniones, solo alguno de ellos podía realizar operaciones con ellas.

Adicionalmente, el repositorio tendrá varias ramas por cada uno de los grupos que estarían identificadas por el nombre del subsistema. La única condición para poder crear una rama nueva es que esta sea distinguible para los demás subgrupos. Fuera de esta condición, la labor de gestión de ramas queda a cargo de cada subgrupo en particular. Desde el grupo de cabina, se decidió utilizar GitFlow para la gestión de las ramas del repositorio. El uso de GitFlow se ha intentado llevar acabo creando una rama principal acompañada de varias ramas para cada una de las funcionalidades que el grupo tenía que desarrollar. Las ramas del grupo siguen el siguiente patrón en todos los casos: 

`booth-<tipo>/<subtipo>`

Donde tipo se refiere al tipo de contenido que tiene esa rama (pudiendo ser integración, funcionalidad, etc…) y subtipo sirve en general para definir que funcionalidad contiene la rama. Por ejemplo:

`booth-feature/votingbooth`

Viene a referirse a la rama del equipo de cabina que está dedicada a la funcionalidad de la
cabina de votación.
La rama equivalente a master en este caso se ha designado como: **booth-principal**.

A diferencia de la gestión conjunta, los miembros de cabina si pueden utilizar la rama principal de la misma, pero generalmente, cualquier acción sobre esta es revisada por el coordinador del equipo o se realiza con el consentimiento de este.

También cabe destacar el uso de otras funcionalidades de Github disponibles en el repositorio, como el uso de las Issues. Para las tareas y creación de Issues se ha definido que cada uno de los grupos sea propietario de un “Project” el cual tiene que tener un nombre siguiendo el patrón `Decide-Palkia-<Nombre subsistema>`. Una vez creado este grupo, si se quiere generar una Issue, el grupo debe asignársela al Project que lleva su nombre. Esto se realiza para que cada uno de los grupos puedan utilizar las Issues propias de manera sencilla y ordenada.

También, se han creado etiquetas de Github para distinguir cada una de las Issues, así podemos ver etiquetas como “booth” o “voting” asignadas a las Issues de cada grupo.



***

[**Volver al índice**](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#documento-del-proyecto)

***


## Gestión de la construcción e integración continua
En este apartado se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto.

### Gestión de la construcción 
La construcción gradual e iterativa de nuestro proyecto en el repositorio de Decide-Palkia ha sufrido varios cambios a lo largo del desarrollo del proyecto, ya que se considera como una nueva construcción o avance cada vez que se incorpora una nueva funcionalidad a la rama booth-principal o a la rama booth-integration, dependiendo si esa construcción se refleja con o sin integración. Aunque también hay que tener en cuenta que se van dando construcciones parciales en las ramas que después se mergean con las principales.   

La construcción más significativa se da cuando una vez construidas en su totalidad las ramas de booth-principal y booth-integration, con todas las funcionalidades implementadas, se mergea la rama de booth-integration (que es la posee los elementos necesarios para la integración entre los diferentes equipos que componen decide-palkia) en develop y posteriormente en master. 

### Gestión de la integración continua
Con respecto a la integración continua se ha llevado a cabo definiendo un proceso consensuado por parte de los diferentes módulos del proyecto decide. Este proceso consiste en la utilización de Travis CI, que es un servicio de integración continua alojado que se utiliza para construir y probar proyectos de software alojados en GitHub. 

Gracias a la utilización de Travis CI podemos realizar integraciones automáticas del proyecto de forma frecuente para así poder identificar y detectar fallos lo antes posible, así como, se pueden realizar una serie de pasos y comprobar que se pasan todos los test de la aplicación antes de realizar un “build” de una versión del proyecto. 

Cada vez que se realiza un push al repositorio, sea en la rama que sea, Travis CI está configurado automáticamente mediante el archivo travis.yml para instalar los requisitos necesarios especificados en el archivo requirements.txt, crear un usuario y una base de datos en PostgreSQL, realizar las migraciones pertinentes y correr los test de toda la aplicaión. Una vez acabados estos procesos se procede a la realización del “build”, el cual puede ser exitoso o no, para poder ver si el build ha resultado con éxito basta con mirar en el README.md del repositorio si se ha pasado:

Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:
![](https://i.imgur.com/cpjASA9.png)
Si el  "build” resulta no exitoso aun así se podrá realizar el commit, pero no se desplegará en Heroku. 
Tal y como ya se ha podido ver la herramienta empleada para dar soporte a la integración continua del proyecto en Decide-Palkia/decide ha sido Travis CI, ya que ha sido la herramienta impartida en clase y de aconsejada utilización. Además, es la que resultaba más fácil de implementar y seguir por parte de todos los equipos que nos hemos integrado, ya que todos teníamos una guía de su utilización proporcionada por la wiki de la asignatura y seguiríamos las mismas pautas para su configuración de forma que todo el proceso resulta más unificado. 

Por otro lado, para implementar la integración continua con el bot de Telegram, se ha seguido una política similar. El código del bot se ha publicado en un repositorio aparte a la aplicación de Decide, y cada vez que se haga un push a la rama master (con la versión integrada) o a la rama develop (con la versión no integrada), se realiza una nueva build en Travis y se ejecutan los test asociados.  En caso de pasar los tests, el bot será desplegado automáticamente en Heroku. En caso de que falle, no se desplegará. De esta forma, si algún test falla, será el responsable el que se deba encargar de pushear los cambios necesarios para el arreglo y comenzará el proceso de nuevo, de forma que, tras pasar todos los test, el bot ya será desplegado automáticamente. 

Gracias a haber implementado esta estructura podemos ver que si las ramas están en buenas condiciones para integrarse con otras superiores o si en su defecto requieren de alguna mejora. 

### Indicadores de calidad
Durante las primeras sesiones de reunión llevadas a cabo con los distintos subequipos de Decide Palkia, se tomó la decisión de usar varios indicadores de calidad a la hora de realización de un build. A continuación, se especifica cada uno de los indicadores y que mide cada uno de ellos.  

* Que no se encuentre código muerto 
* Que no se encuentre código duplicado: Para evitar generar más código de la cuenta y los archivos queden más ilegibles, de manera que se procuró que no hubiese código duplicado entre los archivos. 
* Que se superen las pruebas unitarias: Varios de los miembros han desarrollado pruebas unitarias para sus incrementos funcionales. Estas han sido realizadas en Python empleando la librería unittest. Se han realizado comprobaciones de los métodos empleados y de la comunicación con base de datos (Tanto en el proyecto Decide como en el bot de Telegram, con pruebas unitarias insertando en sus correspondientes bases de datos). 
* No aumentar la complejidad ciclomática inicial que tenía el proyecto de Decide heredado, ya que esto supondría la realización de un código con un rendimiento más bajo y de difícil comprensión.

***

[**Volver al índice**](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#documento-del-proyecto)

***


## Gestión de liberaciones, despliegue y entregas

En este apartado se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto desarrollado. 

### Gestión de liberaciones

La liberación del software consiste en la distribución de una versión inicial o actualizada de un producto de software, es decir, se trata de las versiones funcionales y acabadas del proyecto que se hacen públicas. 

Se ha decidido realizar la liberación del proyecto ya en fase de producción, para poder ofrecer una visión completa de todos los módulos del proyecto funcionando de forma conjunta y así ofrecer una imagen externa del proyecto controlable y unificada. 

Para poder realizar la liberación de forma adecuada se han seguido una serie de pautas dividiendo el proceso de liberación en tres grandes fases:

* Estudio y análisis previo 
* Selección de la licencia 
* Preparación del código para la distribución 

__Estudio y análisis previo__

En esta fase se procede a analizar y estudiar las características del software en cuestión, teniendo especial cuidado en temas legales como puede ser la autoría. En el caso de nuestro proyecto este tema no representa mayor dilema, puesto que todos los desarrolles somos estudiantes de la asignatura y no hay problemas con los derechos. 

En esta fase también se procede a identificar los distintos componentes presentes en el software y las licencias que se emplean o emplearán de estos para el completo desarrollo del proyecto. En el caso de nuestro proyecto se han empleado licencias de PostgreSQL, Datagrip, VS code, Virtual Box, licencia BSD de Django, Postman, Ubuntu, Chrome y Firefox. 

__Selección de la licencia__

La elección de la licencia para nuestro producto es un tema importante ya que una licencia es el contrato que existe entre aquel que posee los derechos de autoría y la entidad que está adquiréndolo.  

Es necesario antes de poder distribuir el software analizar qué licencia es la más idónea de acuerdo a los intereses finales del sujeto interesado en la liberación para el modelo de negocio a desarrollar, teniendo en cuenta que hay varios tipos de licencias que se pueden ofrecer, en nuestro caso barajamos las siguientes: 

- Licencias de Software Libre con protección Copyleft: Con este tipo de licencia se ofrece al consumidor el código fuente original; y además, se le otorga la facultad de usarlo, modificarlo y distribuirlo (con o sin modificaciones). Al estar protegidas con copylefts los programadores que quieran redistribuir el código deben seguir los lineamientos y restricciones que les hayas impuesto. El hecho de ser libre no implica que sea gratuito; además, tampoco significa que esté exento de regulaciones legales.  

- Licencias GPL (Licencia Pública General Reducida de GNU): Es un ejemplo de software libre con protección copyleft; sin embargo, sus términos le permiten integrarse con módulos de software no libre y también poderse comercializar. Ya que está licencia declara de forma explícita que cualquier obra con licencia GPL puede ser vendida a cualquier precio o distribuida gratuitamente; dando así libertad a las empresas para beneficiarse con el uso de su extenso acervo de librerías; o bien, seguir aportando más software gratuito a la comunidad. 

- Licencia de Software Propietario: Se trata de una clasificación donde el autor del proyecto limita los derechos de copia, modificación y redistribución de su proyecto. Y en caso de que el usuario final desee llevar a cabo cualquiera de estas acciones, requiere del pago de una cierta cantidad al autor/autores para tener derecho a hacerlo. 

- Licencia de Software Comercial: Se le otorga este tipo de licencia a todo aquel software desarrollado con intenciones de ser comercializado. Y bien, podría por esta condición ser fácilmente confundido con el software propietario. Sin embargo, existe software comercial que puede ser libre o propietario, así como existe software que no es libre y tampoco es comercial. 

Después de valorar nuestros intereses y teniendo en cuenta que este software se ha realizado dentro de una asignatura de la universidad y sin ningún tipo de intención lucrativa hemos considerado más conveniente una licencia de software libre con copyleft, la cual se ha definido anteriormente. Al incorporar este tipo de licencia favorecemos a la comunidad de desarrolladores; esto, a través de la retroalimentación y colaboración entre programadores. 

__Preparación del código para la distribución__

Una vez que se ha analizado el software y se ha seleccionado la licencia más adecuada para nuestro proyecto, es necesario realizar los actos preparatorios encaminados a la posterior distribución.  

En nuestro caso la preparación del código consiste en verificar el buen funcionamiento de todas las funcionalidades implementadas, asegurar su comprensión para los futuros programadores que utilicen el software, incluir la autoría y tras la primera liberación incluir en la cabecera de los modificados la modificación realizada, así como su fecha. 

### Gestión de despliegue

En este apartado definiremos el proceso seguido a la hora de realizar un despliegue de nuestro código. 

Ante todo, hay que remarcar que el despliegue se realiza sobre un código ya probado y preferiblemente en el que se encuentren las todas las funcionalidades de todos los miembros del equipo operativas y testeadas.   

El despliegue para producción se ha realizado mediante la plataforma de heroku, tal y como se ha impartido en la asignatura, teniendo antes que pasar una serie de pruebas a través del servicio de integración continua Travis CI.  

En el caso de nuestro proyecto para el módulo de cabina, contamos con dos repositorios, uno para el código de Django, el cual compartimos con los demás módulos de decide para poder integrarnos; y otro para el desarrollo del bot de telegram. El despliegue se ha implementado de forma automática en ambos.  

Cabe destacar que el proyecto ha sido realizado de forma que, en ambos repositorios se han obtenido como producto final dos ramas, una en la que se encuentra el proyecto operativo sin contemplar los aspectos pertinentes a la integración con los otros módulos, y otra en la que si se contemplan dichos requisitos. Dicho esto, para el despliegue sin contemplar integración es necesario hacer push en el repositorio de decide desde la rama booth-principal, en el caso de realizar el despliegue con integración es necesario realizar el push desde la rama booth-integration. En el caso del repositorio del bot al igual que en decide el despliegue se realiza de forma automática al hacer push en la rama develop (sin integración) y en master (con integración). 

### Gestión de entregas

En este apartado definiremos el proceso seguido a la hora de realizar entregables del proyecto. Los entregables requeridos en la asignatura son: el diario del grupo, la documentación y el código. 

 Los entregables mencionados anteriormente serán entregados para su evaluación por parte del profesorado de la asignatura a través del repositorio creado en github para el grupo de Decide-Palkia, y en el apartado de wiki serán incluidos el diario del grupo y la documentación. 

Con respecto a la elaboración del diario del grupo se han ido recopilando las diferentes actas de las reuniones realizadas por el equipo de desarrollo del proyecto a lo largo del proceso de realización del producto. Dichas actas se agregarán en el apartado de la wiki correspondiente siguiendo una política de nombrado con el siguiente esquema: ACTA AÑO-ID (DÍA-MES-AÑO).  

Con respecto a la documentación se ha seguido la directiva de dividir los diferentes apartados que la conforman entre los miembros del equipo para optimizar y agilizar su elaboración, aunque siempre se cuenta con la validación de los otros integrantes del equipo para catalogarla como documentación definitiva. Una vez completada será añadida al apartado de la wiki correspondiente siguiendo la estructura y el nombrado propuesto por la asignatura. 

Finalmente, con respecto a la elaboración del código, se ha seguido una estructura basaba en la división de los incrementos funcionales entre el equipo. Todo el proceso de elaboración del código se puede observar a través de los diferentes commits realizados en los repositorios de git, los cuales siguen la siguiente política de nombrado <type>(<scope>): <subject>. 

Al respeto del contenido de la wiki se establece que cada módulo de decide tendrá un apartado con su respectivo nombre, desde el que se accederá a la documentación y el diario elaborado por cada módulo. El código se encuentra en el repositorio de Decide-Palkia de forma conjunta, aunque cada equipo ha nombrado las ramas con su código propio de forma que lo primero que se ve el nombre del módulo al que pertenece, siguiendo la siguiente nomenclatura: <NombreDelMódulo>-<principal/feature/”otro”>/<NombreDeLaSubrama>. 


***

[**Volver al índice**](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#documento-del-proyecto)

***


## Ejercicio de propuesta de cambio
Como equipo de cabina hemos trabajado en dos proyectos diferentes: 

* Bot para Telegram. 

* Decide. 

Los procedimientos para implementar un cambio son muy similares en ambos proyectos, con ligeras diferencias por contar con un framework más complejo en Decide, como es el caso de Django. En este caso realizaremos un cambio en el Bot e iremos comentando las diferencias más significativas que existen respecto a si estuviéramos implementando un cambio en Decide. Como pasos comunes podríamos mencionar los siguientes, que posteriormente veremos con más detenimiento: 

1. Crear una issue del incremento. 

1. Crear una nueva rama a partir de la rama principal del desarrollo. 

1. Configurar un entorno virtual. 

1. Realizar el incremento. 

1. Diseñar e implementar tests de la nueva funcionalidad. 

1. Probar el incremento. 

1. Integrar la rama con la principal del desarrollo. 

1. Hacer push para correr las pruebas en travis y que se ejecute el despliegue automático en Heroku. 

1. Probar el incremento en producción. 

1. Cerrar la issue. 

### Propuesta: Implementar un `/help` en el bot

Es muy común que un Bot de Telegram implemente un comando de ayuda, el cuál no es más que una guía para el usuario. Actualmente nuestro Bot solo cuenta con los comandos: 

* `/start` para inicarlo 

* `/login` para inicar el proceso de inicio de sesión con Decide 

* `/vote` para iniciar el proceso de votación. 

* Un comando secreto que se puede configurar en el archivo data.json hacer un drop de la base de datos. 

Por ello, vamos a implementar en este ejercicio un `/help`. Este incremento se va a desarrollar únicamente para este ejercicio y lo haremos tomando de base la versión del Bot que tenemos funcional para el Decide original, integrando el cambio en develop, por lo que el comando `/help` solo estará disponible en el Bot básico. 

__1. Crear una issue del incremento__

Como punto de partida creamos una issue indicando el desarrollo a realizar, intentando siempre que la información aportada sea lo más detallada posible. 

![](https://i.imgur.com/dzHTIDH.png)

También es importante el uso de etiquetas para un mejor filtrado de las issues. En este caso hemos usado las etiquetas “booth”, “enhancement” y “test”. 

__2. Crear una nueva rama a partir de la rama principal del desarrollo__

Partiendo de la rama develop actualizada, crearemos una rama “feature/help” en la cual realizaremos el incremento. Lo realizaremos usando PyCharm. Este proceso podríamos hacerlo directamente desde la consola de git realizando “git checkout -b ‘feature/help’” si estamos situados en la rama develop. 

![](https://i.imgur.com/CTgPA4G.png)

Tras dar al botón de “OK” tendremos nueva rama lista para empezar a trabajar en el incremento. Es importante asegurarse de que estamos situados en la rama que acabamos de crear antes de empezar a trabajar. 

__3. Configurar un entorno virtual__

Aquí tenemos que mencionar una clara diferencia respecto al proceso que seguiríamos si estuviéramos realizando un incremento en Decide, ya que para correr Decide trabajaríamos sobre Ubuntu debido a su añadido de contar con PostgresQL, y en particular en mi caso sobre Ubuntu Bash, una versión de la consola de Ubuntu disponible para descargar desde Microsoft Store. 

Para crear el entorno virtual tendríamos que ejecutar `python3 -m venv <nombre>` y `source <nombre>/bin/actívate`. En nuestro caso lo vamos a hacer directamente desde PyCharm añadiéndolo como un nuevo intérprete, el cual se llamará venv. 

![](https://i.imgur.com/DuXlsqb.png)

Una vez creado y seleccionado el nuevo entorno instalaremos las dependencias del requirements.txt con el comando `pip install -r requirements.txt`.

![](https://i.imgur.com/FTn4NHL.png)

Como podemos ver, las dependencias han sido instaladas correctamente, por lo que ya podemos empezar a trabajar. 

__4. Realizar el incremento__

A continuación debemos programar el incremento. Para ello crearemos un nuevo método en el archivo bot.py para definir el nuevo comando. 

![](https://i.imgur.com/KJx3OwZ.png)

Cuando el usuario introduzca `/help` el Bot le contestará con cuatro mensajes: 

¡Aquí tienes la lista de comandos disponibles! 

* `/start`: Inicio del Bot. 
* `/login`: Inicia sesión en Decide con tus credenciales. 
* `/vote`: Emite un voto en Decide. 

En el código se indica que ese método hace referencia al comando `/help` en la cabecera `@bot.message_handler`. 

__5. Diseñar e implementar tests de la nueva funcionalidad__

En este caso es algo complicado diseñar un test unitario, por lo que realizaremos un test de prueba que siempre devolverá “true” simulando un test unitario. 

![](https://i.imgur.com/aXKzAGK.png)

Una vez creado el método `test_15_example` ejecutaremos los tests con el comando `python -m unittest tests.py`, los cuales se ejecutarán de manera satisfactoria.

![](https://i.imgur.com/Tioml8j.png)

Si estuviéramos haciendo un test en Decide debemos asegurarnos de tener las migraciones necesarias en la base de datos con el comando `python3 manage.py migrate` y correr los tests con `python3 manage.py test`. 

__6. Probar el incremento__

Para probar la nueva funcionalidad modificaremos momentáneamente el data.json cambiando el token para conectar con un Bot de prueba. 

![](https://i.imgur.com/Kg41mil.png)

Una vez cambiado el token del data.json arrancaremos el Bot con `python bot.py` y probaremos a ejecutar el comando directamente en Telegram, en el Bot de prueba (`@decide_test_bot`).

![](https://i.imgur.com/nMq599C.png)

Como podemos observar, el incremento funciona como se esperaba. 

__7. Integrar la rama con la principal del desarrollo__

El próximo paso es integrar el desarrollo en develop. Para ello antes tendremos que hacer commit y push en la rama en la que hemos trabajado, pero no antes de restaurar el contenido del data.json que cambiamos en el paso anterior. Una vez hecho esto ejecutaremos `git add bot.py test.py`, `git commit -m ‘feat(help): Implementación del comando help’` (importante seguir el formato de los commits) y `git push origin feature/help`. Una vez hecho esto cambiaremos a la rama develop con `git checkout develop` y ejecutaremos `git merge feature/help`. 

![](https://i.imgur.com/cPT2k65.png)

__8. Hacer push para correr las pruebas en travis y que se ejecute el despliegue automático en Heroku__

Como no ha ocurrido ningún conflicto y el merge ha sido satisfactorio, ejecutaremos `git push origin develop`. 

![](https://i.imgur.com/PCeeNL4.png)

Inmediatamente en travis podemos comprobar como empieza el build, que primero instalará todas las dependencias del requirements.txt y correrá los tests, mandando un informe a codacy sobre el código. 

![](https://i.imgur.com/RRMmxef.png)

Podemos apreciar que las pruebas han sido satisfactorias, lo que provoca el despliegue automático en heroku. 

![](https://i.imgur.com/FYEVA7N.png)

Por último, comprobamos que la construcción ha finalizado y se ha desplegado correctamente la aplicación en heroku. 

![](https://i.imgur.com/Sl3RTPk.png)

__9. Probar el incremento en producción__

Si volvemos al Bot de Telegram, en este caso al de producción (`@decide_palkia_bot`), y ejecutamos el comando `/help` podemos observar que funciona correctamente. 

![](https://i.imgur.com/mKYfrqd.png)

__10. Cerrar la issue__

Puesto que el desarrollo ha finalizado y la issue se ha completado, la cerraremos para indicar al resto del equipo que ya ha sido finalizada la tarea. 

![](https://i.imgur.com/aDI4jqH.png)

### Archivos de configuración importantes

Al hacer el push en la rama develop se han desencadenado varios eventos. Por un lado la construcción en travis con la ejecución de los tests y su posterior construcción en heroku. Para ello el repositorio debe contar con diferentes archivos de configuración. 

__Tavis__

Para la construcción en travis se necesita el archivo `.travis.yml` con el siguiente contenido en este caso. 

![](https://i.imgur.com/ArQELqB.png)

En el bloque `install `se instalan todas las dependencias necesarias, en el `script` se lanzan los tests y el reporte a Codacy, y el bloque `deploy` se encarga de lanzar el despliegue en Heroku según la configuración indicada. 

__Heroku__

Para el despliegue en heroku se necesitan tres archivos: `Procfile`, `runtime.txt` y `requirements.txt`. 

![](https://i.imgur.com/ZOlVxOe.png)

![](https://i.imgur.com/bNEIYoN.png)

![](https://i.imgur.com/Ur3LyRY.png)

Como podemos observar, en el archivo `Procfile `se indica un comando a ejecutar, el cual arrancará el Bot. En el archivo `runtime.txt` se indica el entorno a ejecutar y en el `requirements.txt` las dependencias necesarias. 

__Particularidades con Decide__

El proceso de construcción en travis y heroku es más complejo para Decide. En el caso del fichero de travis habría que instanciar la base de datos de PostgresQL y en el bloque `before_script` renombrar el archivo `local_settings.travis.py` por `local_settings.py`, además de crear la base de datos. 

![](https://i.imgur.com/3ZRRa1H.png)

En cuanto al despliegue en heroku es muy importante que el archivo `settings.py` posea como BASEURL la url de la aplicación en heroku y que no exista ningún archivo `local_settings.py` en el repositorio o la aplicación no funcionará de manera correcta. Por otro lado en el `Procfile `habrá que definir `release` y `web`. 

![](https://i.imgur.com/KUP4fzI.png)

Al hacer un despliegue, cuando se hayan instalado todas las dependencias del `requirements.txt`, para finalizar se ejecutará el `release` y luego el `web`, quedando así la aplicación desplegada en su totalidad y completamente funcional. 


***

[**Volver al índice**](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#documento-del-proyecto)

***


## Conclusiones y trabajo futuro

Para terminar, se llevará a cabo una conclusión final de cómo hemos conseguido como grupo y organización que el trabajo funcionase de manera correcta y organizada, y del trabajo realizado y de todas las horas de investigación que se han empleado en que este proyecto funcione junto con todos nuestros incrementos, a la vez que se mostrarán algunas mejoras que pensamos para los módulos de cabina y visualización. 

Este trabajo ha supuesto una experiencia que, de no cursar esta asignatura, no hubiéramos podido obtener y que será de ayuda para nuestro futuro laboral, ya que nos entregaban un proyecto funcional, pero del cual no conocíamos nada, únicamente para lo que servía, poder votar online. 

Esta premisa nos será bastante familiar cuando nos tengamos que integrar en el equipo de alguna empresa cuando entremos en el mundo laboral, así que, con sus más y sus menos, es algo con lo que no nos sorprenderá tanto ni nos dejará tan perdidos. 

También el hecho de el proyecto fuese ya funcional, y que nuestra labor fuese, “simplemente”, añadirle más funcionalidades e incrementos, no es algo que se vea en los anteriores años pues normalmente lo que hemos hecho en la carrera, o eran proyectos desde cero, o solo entender el funcionamiento de algoritmos aislados o implementar funcionalidades pero que no habían enseñado con anterioridad, lo que ha supuesto bastantes horas de entender el código y buscar ideas o de como implementarlas por Internet, que nos servirá para mejorar aún más nuestra faceta “autodidacta”. 

Además hay que mencionar que en esta asignatura se hacía bastante hincapié, en que todo debería de estar muy bien organizado: crear issues, asignarlas, reportar bugs o errores, realizar commits con un estilo y una platilla predeterminada. Cosa que anteriormente no se nos hacía tanto énfasis en ello. Esto ayuda a que cualquier persona, que por ejmplo: 

* Que quiera ponerse al día con el trabajo de los demás, pueda ver los commits realizados y así saber con exactitud qué es lo que implementa ese commit, debido al patrón que hemos seguido y a la descripción que debíamos realizar. 

* Que quiera conocer cuáles han sido los errores o bugs encontrados en el proyecto y como se han solucionado 

Estos pasos nos sirven para aprender a seguir un patrón y no escribir commits de cualquier cosa ni escribirlos con algo que no tenga nada que ver con lo que se está subiendo, cosa que también se nos exigirá en un futuro. 

Para finalizar, una de las cosas que más nos ayudará es la integración con otro grupo, con el cual no tenemos nada en común, aparte del mismo proyecto. 

Esto hace que nos tengamos que poner de acuerdo con otro equipo y tener que adaptar nuestras ideas a las suyas, realizar reuniones con ellos y así ponernos de acuerdo en los diferentes campos y zonas del código que se pisan o se complementan. 

Esto nos ayuda a ver que no solo podemos seguir las ideas que tenemos inicialmente, sino habrá que modificarlas o desecharlas, por el bien del grupo o de la organización, dándonos a entender que nuestro código debe ser flexible y tolerante a cambios en su diseño y estructura. 


En esta parte del documento nos centraremos en diferentes incrementos o cambios, que los alumnos de años posteriores puedan realizar y creemos que son interesantes: 

* Con respecto al Bot de Telegram que tenemos integrado, se han pensado dos incrementos: 

  * Uno de ellos es implementar un nuevo comando, que, al ejecutarlo, el Bot nos muestre todas las votaciones a las cuales el usuario que esta interaccionando con el Bot, tiene acceso y así poder elegir la votación que el usuario crea oportuna. 

  * El segundo de los incrementos sería añadir un segundo comando nuevo, `/help`, con el que el Bot nos muestre todos los comandos que el usuario puede realizar, facilitando aun mas su uso para cualquier persona mas ajena al tema del uso de Bots. Este ejemplo específico, ha sido explicado mas arriba como uno de las propuestas de cambios. 

* Una vez finalizado con los incrementos con el Bot, ahora se comentará otro incremento que esta relacionado con todo el tema de Login y Register con el que alguno de nuestros compañeros ha estado trabajando. El incremento consiste en que el usuario que lo prefiero, puedo realizar el registro y el login usando su cuenta de Google o Facebook, facilitándole y ahorrándole tiempo a la hora de entrar en la página. 

* Para finalizar, el último incremento que se comentará será al módulo de visualización, ya que, aunque el módulo que tiene asignado el grupo es cabina, uno de nuestros compañeros ha estado trabajando sobre este. El incremento consiste en la introducción de gráficos que mostrasen más datos, debido a que los datos existentes únicamente son del numero de votos. Por ejemplo, que se pueda saber cuál es la opción mas votada por edad o por regiones. También alguna opción que permita, si tienes una cuenta de Facebook o Twitter asociada, poder compartir dicho gráfico en estas redes sociales. 

***

[**Volver al índice**](https://github.com/Decide-Palkia/decide/wiki/%5BCabina%5D-Documento-del-proyecto#documento-del-proyecto)

***
