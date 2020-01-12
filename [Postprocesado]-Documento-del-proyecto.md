# Resumen ejecutivo
Nuestro módulo es el de postprocesado, perteneciente al proyecto Decide Palkia. Postprocesado se encarga de asignar los escaños pertenecientes a cada partido dependiendo del número de votos de cada uno de ellos. Para esta asignación se han diseñado dos algoritmos principales, uno basado en la Ley D´hont y otro en la Ley Simple. A además, se ha añadido la opción de paridad, lo que hace que la asignación esté equilibrada entre hombres y mujeres, contribuyendo a una mayor igualdad en la representación de cada partido.
El algoritmo de la Ley D´hont divide a través de distintos divisores los totales de los votos obtenidos por los distintos partidos, produciéndose secuencias de cocientes decrecientes para cada partido y asignándose los escaños a los promedios más altos. La Ley Simple divide entre un mismo divisor los votos de los diferentes partidos, siendo el reparto proporcional equitativo entre todos. En general, no es posible alcanzar la proporcionalidad exacta, ya que no es posible asignar un número decimal de escaños. Este problema lo hemos solucionado asignando el resto de escaños a la mayor parte decimal restante de forma decreciente.

En resumen, al modulo de postprocesado le llega el número de votos por partido, el número total de escaños para la asignación y el algoritmo que se debe utilizar para esta. Los diferentes algoritmos que están disponibles son Ley de Dhont, Simple y estos con la opción de paridad en cada uno de ellos.

### INDICADORES DEL PROYECTO
Miembros del equipo | Commits| LoC | Test | Issues | Incremento
------------ | -------------|-------------|-------------|-------------|-------------|
Domínguez Monreal, Andrea | 15	| 375	| 7	| 8	| Ley Simple
Navarro Cruz, Raúl | 11	| 384	| 12	| 5	| Ley D´hont
Reneses Garrido, Pablo | 4	| 400	| 8	| 9	| Ley Simple
Rojas Granado, José Manuel |  42	| 637	| 6	| 6	| Ley Paridad
Souto Villegas, José Antonio  | 17	| 610	| 6	| 6	| Ley D´hont
Ugarte Ruiz ,Alejandro | 21	| 726	| 6	| 4	| Ley Paridad


Respecto a los commits cabe aclarar que tuvimos al principio del inicio del proyecto problemas con la creación de ramas. Estos problemas afectaron a Pablo Reneses y Andrea Domínguez, debido a que al realizar en ellas los commits correspondientes no se refleja en la rama principal de postpocesado el trabajo realizado en ellas, ya que se tuvo que crear una rama nueva que cumpliera los requisitos del proyecto y a la cual se subió el código realizado en un solo commit.

El resto de commits se han calculado a partir de la rama principal de postprocesado, la cual se ha mezclado con las diferentes ramas de trabajo que creamos para el desarrollo del proyecto. 
Este es el enlace a todos los commits realizados en esta rama principal: postprocesado-principal
https://github.com/Decide-Palkia/decide/commits/postproc-principal

Las lineas de código están calculadas por cada miembro del equipo contabilizando las aportaciones a los algoritmos y los test del modulo de postprocesado. Respecto a las horas dedicadas a la realización del proyecto hemos decidido no contabilizarlas debido a que consideramos que todos los integrantes del equipo hemos aportado equitativamente horas y trabajo al proyecto y serian suficientes según lo requerido en las guías aportadas en la asignatura.

A continuación se facilitan los enlaces a las issues correspondientes a cada miembro del equipo de trabajo:
 ·Domínguez Monreal, Andrea: https://github.com/Decide-Palkia/decide/issues?utf8=%E2%9C%93&q=+author%3Aandddommon+

·Reneses Garrido, Pablo: https://github.com/Decide-Palkia/decide/issues?q=author%3APabloreneses98

·Ugarte Ruiz, Alejandro: https://github.com/Decide-Palkia/decide/issues?q=author%3Aalexaur97

·Souto Villegas, José Antonio : https://github.com/Decide-Palkia/decide/issues?q=author%3Ajossouvil

·Navarro Cruz, Raúl : https://github.com/Decide-Palkia/decide/issues?q=author%3Araunavcru

·Rojas Granado, José Manuel : https://github.com/Decide-Palkia/decide/issues?q=author%3Arojas77

### INTEGRACIÓN CON OTROS EQUIPOS

La integración con otros grupos no se ha podido llevar a cabo debido a que el modulo que hace de intermediario con los demás grupos no se lo ha asignado ningún grupo. Nuestra rama está mezclada con la rama común de Decide y el modulo de Votación tiene en cuenta los parámetros que utilizamos para realizar el postprocesado y los parámetros que le pasamos una vez finalizado el proceso. Por lo que no podemos probarlo integrado en el proyecto de Decide Palkia pero está acorde con el resto de módulos. 


# Descripción del sistema

El sistema Decide es un sistema de voto que implementa un sistema básico de votación electrónica, lo cual resulta aporta muchas ventajas: es más barato realizar votaciones, es más accesible para personas con movilidad reducida, puede ser usado simultáneamente por votantes en diferentes zonas del mundo, etc. Está basado en Agora-Voting, que es un software de votación segura online.

El sistema Decide está compuesto de varios módulos independientes que están conectados mediante API requests. Dichos módulos son: el módulo base, el módulo de autenticación, el módulo del censo, el módulo de votación, el módulo de cabina, el módulo mixnet, el módulo de postprocesado, y el módulo de visualización de datos. Nuestro equipo es el encargado del módulo de postprocesado de datos, por lo que hablaremos de este módulo más detalladamente. No obstante, haremos una ligera descripción del resto de módulos para entender mejor cómo funciona el sistema en su totalidad.
El módulo base simplemente actúa como una librería de Python, la cual aporta funcionalidades generales y comunes para el resto del sistema.

El módulo de autenticación permite identificar a cada votante mediante un sistema de usuario-contraseña, aumentando, de este modo, la seguridad de Decide.

El módulo del Censo es en el que se registra la lista de los votantes que están autorizados para participar en una votación. Está fuertemente relacionado con el módulo de autenticación, y almacena la información de los participantes que ya han votado para evitar así que puedan volver a votar en favor de sus intereses.
El módulo de cabina se encarga de presentar una interfaz en la que el usuario puede definir su votación, eligiendo la opción que desee votar y el tipo de votación que quiera utilizar (usando la Ley de D´Hondt, la ley de la mayoría simple, etc).

El módulo de votación se encarga de procesar la información que el usuario ha introducido en el módulo de cabina para, posteriormente, enviarla al módulo de mixnet (una red de ordenadores que generan una clave compartida que cifra los votos) y, una vez cifrada toda la información, enviársela al módulo de postprocesado.
El módulo de visualización es un frontend en el que se muestran los resultados finales de la votación.

Ahora hablaremos del módulo de postprocesado. Como hemos dicho anteriormente, esta módulo está conectado con el módulo de votación, del que recibe los datos, y a quien envía los datos una vez han sido tratados. 
Los datos se presentan al módulo de postprocesado en un formato JSON, compuesto por las claves ‘type’, que indica el tipo de votación que el usuario eligió previamente, ‘seats’, que indica el número de escaños que se repartirán una vez finalice el acto de votación, y ‘options’, que es una lista compuesta por todos los partidos que han participado en la votación, junto con más información relevante. Cada elemento en la lista ‘options’ se compone de 4 atributos: ‘option’, que es el nombre propio del partido; ‘number’, que actúa como identificador de ese partido; ‘votes’, que indica el número de votos que ha recibido el partido; y ‘candidatos’, que es una lista de los candidatos del partido entre los que se realizará la posterior asignación de escaños. Cada candidato se compone de dos atributos: ‘sexo’, para indicar si el candidato es un hombre o una mujer (lo cual será relevante si queremos realizar un reparto de escaños con paridad), e ‘id’, para identificar a un candidato concreto.

Tras recibir los datos, estos son procesados para realizar el reparto de escaños a cada partido según los votos de estos. Pueden ser procesados mediante la Ley de D’hondt o la ley de la mayoría simple, con elección de realizarse cumpliendo o no la Ley de Paridad. Independientemente del modelo de votación que se escoja, el módulo de postprocesado utiliza el JSON descrito anteriormente y añade un campo nuevo a cada ‘option’ de la lista ‘options’. Este nuevo campo se llama ‘postproc’, y su valor se corresponde con el número de escaños que ha sido asignado al partido correspondiente. Dicho valor cambiará dependiendo del modo de votación que se haya elegido.  Si, además, escogemos la opción de cumplir la paridad, se añadiría otro campo en la lista de options del JSON. Este es el campo ‘paridad’, que se compone de una lista de candidatos ordenados de forma en que la paridad se cumple y que, por supuesto, tiene un tamaño similar al del valor del campo ‘postproc’. En otras palabras, si el campo ‘postproc’ tiene el valor 6, el campo ‘paridad’ deberá tener un total de seis candidatos, alternando entre mujeres y hombres. 
Por tanto, existirán dos maneras de devolver los datos al módulo de votación: 

1. Un JSON con los mismos campos que tenía el JSON de entrada más el campo ‘postproc’ en cada elemento de la lista ‘options’.

2. Un JSON con los mismos campos que tenía el JSON de entrada más el campo ‘postproc’ y el campo ‘paridad’ en cada elemento de la lista ‘options’.

Ya hemos hablado del funcionamiento básico del módulo postproc: recibe los datos en formato JSON, trata esos datos, modifica el fragmento JSON y envía este al módulo de votación. Hablaremos ahora más profundamente de los componentes de este módulo que permiten dicho procesamiento de la información.
Como ya explicábamos anteriormente, el módulo de postprocesado realiza la asignación de escaños a cada partido en función de los votos que reciben estos. Si nos metemos un poco en el contexto de la programación orientada a objetos y el patrón Modelo-Vista-Controlador (Models-Templates-Views en el caso de Django), este es un módulo carente de modelos y vistas (o templates), ya que lo que hace únicamente es procesar datos y reenviarlos. Por tanto,  solo está compuesto por controladores (o views). 

Podemos encontrar una serie de controladores que realizan una función específica dentro del módulo de postprocesado. Cada uno de ellos se encarga de procesar un determinado método de votación, y todos ellos son invocados desde un controlador general (llamado post) que se encarga de procesar todas las requests que se dirijan al módulo de postprocesado. En dicho controlador se comprueba el método de votación asociado al parámetro ‘type’ del JSON, así como el número de escaños disponibles (campo ‘seats’), y, tras ello, encontramos un grupo de sentencias de control que dependen del tipo de votación. Si el campo ‘type’ tiene el valor ‘SIMPLESP’, se invocará al controlador “simple”, que ejecuta la asignación de escaños siguiendo la ley de la mayoría simple, y más tarde se devolverá una respuesta HTTP con los datos procesados y modificados (para, posteriormente, ser devueltos al módulo de votación). Si el campo ‘type’ tiene el valor ‘DHONDTSP’, el controlador post actuará del mismo modo que antes, con la diferencia de que en vez de invocar al controlador de la ley de la mayoría simple, invocará al controlador ‘dhondt’ de la ley de D’Hondt. 

Hasta ahora hemos hablado de tres controladores: post(), simple() y dhondt(). Debemos hablar también de otros métodos auxiliares que son necesarios para el correcto funcionamiento del módulo. El primero de ellos es el método check_json(), que a su vez, invoca al método porcentajes_mujeres_hombres(). Estos dos métodos actúan conjuntamente para realizar una comprobación de que los datos de entrada son compatibles con la ley de la paridad, y que existe una relación 40-60 como máximo entre el total de hombres y el total de mujeres. Los siguientes métodos auxiliares son los métodos paridad() y sin_paridad(), que se encargan de hacer una asignación de escaños a los candidatos de los partidos siguiendo o no respectivamente la ley de la paridad. El método paridad() reparte los escaños entre los candidatos según su orden en la lista y alternando entre hombres y mujeres. El método sin_paridad(), en cambio, hace lo propio, pero sin alternar entre hombres y mujeres. Simplemente respeta el orden de la lista.

Sabiendo esto, podemos seguir hablando del controlador post. Previamente, hemos hablado de los casos condicionales en los que ‘type’ tenga los valores ‘DHONDTSP’ o ‘SIMPLESP’. Como ya mencionamos, en esos casos se invocaría a los métodos dhont() y simple() respectivamente. Pues bien, como ‘DHONDTSP’ y ‘SIMPLESP’ son condiciones en las que se ha elegido que no se aplique la paridad, tras la invocación de los respectivos métodos se procedería a pasarle los datos al método auxiliar sin_paridad().

Hablemos ahora de los casos condicionales ‘DHONDTP’ y ‘SIMPLEP’. En estos casos sí se ha seleccionado que se cumpla la ley de paridad, por lo que en dichas sentencias condicionales se ejecuta antes que nada el método check_json(), para así controlar con seguridad que los datos de entrada son compatibles con dicha ley de asignación de escaños. En caso de que check_json() devuelva True, se procederá a ejecutar el método dhondt() o simple() (según la manera de votación que se haya establecido), y se pasarán los datos procesados al método paridad(). Si el método check_json() fallase, se devolvería el siguiente mensaje de error: 'la diferencia del número de hombres y mujeres es de más de un 60% - 40%'.

Cambios que se han desarrollado para el proyecto:

1. Aplicar paridad a los resultados: como ya hemos mencionado, el módulo dispone de un controlador que aplica la ley de la paridad.

2. Aplicar la ley d’Hondt. 

3. Soportar diferentes tipos de votación: el módulo de postprocesado dispone de las opciones de votación según la ley D’Hondt (con o sin paridad) y según la ley de la mayoría simple (con o sin paridad).

# Visión global del proceso de desarrollo

Para hacernos una idea de como es nuestro proceso de desarrollo vamos a poner como ejemplo como se ha desarrollado la nueva funcionalidad de la votación con la ley d'hondt. Esta funcionalidad consiste en que la asignación de escaños de las distintas votaciones se hagan por medio de la ley d'hondt, para saber más de ella consultar aquí: [d'hondt](https://es.wikipedia.org/wiki/Sistema_D'Hondt)

Para el proceso de desarrollo hemos utilizado herramientas de gestión de equipo como Trello y Github para definir las tareas que debemos hacer y asignarlas a los distintos miembros del equipo. Definir las tareas y asignarlas a los miembros del equipo es lo primero que se hace, siendo los miembros del equipo los que se ponen de acuerdo a la hora de asignarselas. En la implementación de la ley d'hondt definimos las tareas en Trello de:

* Implementación algoritmo de la ley d'hondt.

* Test de la ley d'hondt.

Estas no son las únicas tareas definidas para esta implementación, pero sí las principales. Las otras tareas son correciones de bugs, e integraciones con los otros algoritmos, como por ejemplo: [issue](https://github.com/Decide-Palkia/decide/issues/92)

Una vez hecho esto hay que codificar las tareas. Para ello hemos usado el editor Visual Studio Code y todas las herramientas descritas en el apartado [entorno de desarrollo](https://github.com/Decide-Palkia/decide/wiki/%5BPostprocesado%5D-Documento-del-proyecto#entorno-de-desarrollo). Como se puede observar en las tareas definidas hay dos tareas diferentes para hacer la implementación y los test, en este caso concreto las tareas han sido desarrolladas por mimbreros del equipo distintos, por lo que el que hace los test depende de que el primero termine su código y lo suba al repositorio compartido, que por cierto es el encargado de la implementación del algoritmo el que crea la nueva rama de trabajo [postproc-feature/dhondt](https://github.com/Decide-Palkia/decide/tree/postproc-feature/dhondt). En esta rama trabajarán conjuntamente los dos miembros del equipo, ayudandose mutuamente ya que su trabajo está íntimamente relacionado. Cabe destacar que si más adelante surgen problemas relacionados con esta funcionalidad pueden resolverse en esta rama o en la principal, y quien resuelva estos problemas puede ser otro miembro del equipo que no tuviera relación previa con esta funcionalidad.

Cuando uno de los miembros ha terminado una jornada de trabajo hace un commit a su rama de trabajo, en este caso postproc-feature/dhondt. Este commit se realiza siempre que no se causen problemas a otros miembros del equipo, como por ejemplo que con el código nuevo dejen de funcionar otras funcionalidades o que no se pueda ejecutar el proyecto, o situaciones parecidas. Y así commit tras commit se realiza la tarea.

Una vez están realizadas las tareas se cierran las issues o se mueven las tarjetas de Trello a la columna de hecho. Después, se mergea a o desarrollado a la rama postproc-principal, solucionando los conflictos. Por último se hace la integración con otras funcionalidades si fuera preciso.

En este caso era necesario integrar el algoritmo d'hondt con la ley de paridad y con la asignación de escaños sin paridad. La primera integración fue llevada acabo en la rama [postproc-feature/paridad](https://github.com/Decide-Palkia/decide/tree/postproc-feature/paridad), ya que necesitabamos el algoritmo d'hondt para testear la ley de paridad. Y en cuanto a la otra fue hecha en la rama [postproc-principal](https://github.com/Decide-Palkia/decide/tree/postproc-principal).

Una vez hecho esto ya tenemos completada nuestra nueva funcionalidad de la ley d'hondt.



# Gestión del código fuente

## Herramientas utilizadas

[Git](https://git-scm.com/)

[Visual Studio Code](https://code.visualstudio.com/)

[Github](https://github.com/)

## Organización del repositorio
Para la gestión del código del proyecto Decide-Palkia hemos decidido hacerlo de la siguiente manera:

Habrá dos ramas principales las cuales serán gestionadas y compartidas por todos los grupos del proyecto y esas son Master y Develop. En estas ramas solo podrán hacer cambios los que tengan autorización. 

A partir de la rama Develop se harán tantas ramas como módulos se desarrollen. En estas ramas solo podrán hacer cambios los integrantes del grupo que desarrolle ese módulo. Para subir cambios a cualquiera de estas ramas se deberá enviar una pull request que deberá revisar y aceptar o rechazar un miembro que no pertenezca al equipo que ha enviado la pull request. Esta persona será bien uno de los coordinadores del proyecto o bien un delegado de este.

Y por último, a partir de las ramas de los módulos, los grupos que sean responsables de estos podrán crear tantas ramas como crean oportunas, siendo ellos los responsables de la gestión de esas ramas.
Las ramas derivadas de los módulos seguirán la nomenclatura <NombreDelMódulo> - <principal/feature/”otro”>/<NombreDeLaSubrama>. 

Al final las ramas quedarían tal que así:
[organización del repositorio](https://docs.google.com/drawings/d/1Ixmay6LJSOawRqTiiGliJKoVETX3Khze0lSmJJnJt2w/edit?usp=sharing)

El proceso descrito hasta ahora es común para todos los equipos de Decide-Palkia, ahora solo queda la gestión interna de la rama de postprocesado y de sus subramas por parte de nuestro grupo.

Por nuestra parte la forma de proceder será crear una rama por cada funcionalidad nueva que se quiera añadir, incluyendo esta los test. Todos los integrantes del grupo tendrán acceso a todas las ramas creadas para contribuir de la forma que se estime oportuna.

Solo se harán merges a la rama principal cuando se hagan al menos los test unitarios y se pasen satisfactoriamente.

## Commits
Para los commits será necesario poner en el título en qué ha cosistido el commit, además de una descripción de lo que se ha hecho si se considera necesario.

Se tendrá en cuenta la siguiente excepción en los commits dirigidos a corregir pequeños errores tales como: errores de identación, renombramiento de variables, funciones, etc. y cualquier cambio que los desarrolladores consideren de poca importancia. En estos commits bastará con que se ponga un título indicativo de que se ha hecho en el commit y sin descripción.

Se pueden apreciar estas restricciones en los siguientes commits:

[commit 1](https://github.com/Decide-Palkia/decide/commit/801bacaa3125b52672bd258f0d1c1139a6096b55)

[commit 2](https://github.com/Decide-Palkia/decide/commit/39f27c1a580f01658858892485093c6bbc7459e2)

[commit 3](https://github.com/Decide-Palkia/decide/commit/8a9cef65f87e0cd2151bfb79e3956dea6cbad9ab)

En cuanto a la frecuencia de los commits podemos decir que se sigue el patron de que al hacer algo se sube al repositirio, teniendo muchos commits por persona y día.

## Integración de cambios
La integración de los cambios pasa por ir mergeando y probando las nuevas funcionalidades a nuestra rama principal e ir pasando todos los test ya hechos y si lo requiere implementar algunos test para ver el funcionamiento de los cambios trabajando juntos.

Una vez la rama principal es estable se mergea de la rama nuestra rama principal hacia develop y se pasan todos los test de todos los módulos. Si se requiere la implementación de nuevos test para ver como trabajan los módulos en su conjunto se implementarán.

# Entorno de desarrollo

## Herramientas utilizadas

[Visual Studio Code](https://code.visualstudio.com/)

[VirtualBox](https://www.virtualbox.org/)

## Descripción del entorno de desarrollo

Para el entorno de desarrollo nuestro equipo ha utilizado maquinas virtuales con la última versión de Ubuntu 18.04 LTS gracias a la herramienta de VirtualBox en su versión 6.1.0. Dentro de estas máquinas virtuales nos encontramos con que tenemos creado un entorno virtual en Python, concretamente la versión 3.6, en los cuales tenemos de manera aislada instalados todos los componentes necesarios para ejecutar el proyecto de decide. Y para escribir el código hemos utilizado el editor Visual Studio Code, el cual nos ofrece muchos plugins para python.

Una vez tenemos este sistema funcionando tenemos que instalar los distintos componentes de decide para poder ejecutarlo y probarlo. La lista de los distintos componentes que debemos instalar están en el archivo requeriments.txt, que se enuentra en la carpeta raíz de nuestro proyecto. En este documento aparecen los siguientes componentes:

* APScheduler==3.5.1
* Django==2.0
* gunicorn
* pycryptodome==3.6.6
* djangorestframework==3.7.7
* django-cors-headers==2.1.0
* requests==2.18.4
* django-filter==1.1.0
* psycopg2==2.8.0
* django-rest-swagger==2.2.0
* coverage==4.5.2
* django-nose==1.4.6
* jsonnet==0.12.1
* django-heroku==0.3.1
* pyexcel-xlsx
* django_excel
* httplib2==0.15.0
* selenium==2.33.0
* Markdown==3.1.1
* reportlab==3.5.32

Para instalarlos primero hay que crear un entorno virtual de python y activarlo. Para ello tendremos que ejecutar el comando:
`python3 -m venv nombre_entorno`

Despues de esto tendremos que dirigirnos al directorio raíz de nuestro proyecto y ejecutar el comando
`pip3 install requeriments.txt`

Una vez tenemos todos los componentes instalados aún es necesario instalar postgresSQL versión 11 y crear el superusuario "decide" y la base de datos "decide". Para ello solo tenemos que seguir los pasos descritos en el siguiente enlace: [instalación de postgresSQL](https://www.hostinger.es/tutoriales/instalar-postgresql-ubuntu/)
Luego creamos el superusuario y la base de datos:

`sudo su - postgres`

`psql -c "create user decide with password 'decide'"`

`psql -c "create database decide owner decide"`

`psql -c "ALTER USER decide CREATEDB"`

Una vez se ha hecho esto hay que moverse al directorio "/decide", a partir del directorio raíz de nuestro proyecto, y ejecutar los comandos:

`python3 ./manage.py migrate `

`python3 ./manage.py createsuperuser`

Cuando ejecutamos esto nos pide usuario y contraseña, el usuario será decide y la contraseña la que nosotros consideremos.
Una vez tenemos esto hecho ya podemos correr el proyecto de decide con el comando:

`python3 ./manage.py runserver`

o bien correr los test con `./manage.py test`

# Gestión de incidencias

## Forma de gestionar incidencias internas

En cuanto a la forma de gestionar las incidencias, en el caso de que el problema sea por algún fallo de un miembro de nuestro propio equipo de desarrollo, se creará una Issue donde se adjuntará el miembro o los miembros relacionados con ese error para que pueda tener constancia del fallo cometido.
El proceso sería el siguiente:

1. Un miembro del equipo descubre un fallo en la aplicación o al pasar los tests de Travis, dicho fallo es de nuestro propio subsistema. Lo que tendrá que hacer será:

2. Ir a GitHub, concretamente al repositorio “Decide/Palkia”.

3. Crear una Issue de la siguiente forma: el título será “Problema PostProcesado” seguido de un comentario significativo para poder identificar rápidamente la Issue a la hora de buscarla en el repositorio.

4. En la descripción de este se explicará el problema encontrado y los errores que salían. Aparte de una posible solución, en el caso de que se nos ocurriese.

5. El miembro o miembros asignados a resolver el error serán avisados por el grupo de WhatsApp, y además verán la Issue para obtener más información acerca del problema, en este momento realizará los cambios oportunos para solucionarlo.

6. Una vez solucionado, se avisará al resto de miembros del equipo de desarrollo para que comprobemos si realmente el problema ha sido resuelto.

7. Por último, si el problema ha sido solucionado con éxito, se cerrará la Issue, escribiendo al final un comentario que describa un poco la solución tomada para arreglar el fallo.

Ahora veremos un ejemplo de una incidencia interna gestionada correctamente: [incidencia 1](https://github.com/Decide-Palkia/decide/issues/78)

En esta Issue, se informa de un error encontrado al analizar los tests de mayoría simple, ya que al realizar una modificación en el algoritmo, los tests que devolvían números decimales difieren en algunos casos con los resultados esperados.

Un miembro del equipo crea la Issue en el repositorio “Decide/Palkia” y asigna a ella los miembros relacionados con esa parte del código ya que ellos habían sido los encargados de realizar dicha implementación. Estos miembros son avisados vía WhatsApp por el grupo que usamos para comunicarnos. En este momento la Issue está abierta y los miembros asignados a esta tarea empiezan a trabajar en las modificaciones necesarias para el correcto funcionamiento.
Una vez el problema ha sido solucionado, se avisa a los otros miembros del grupo para que ellos mismos comprueben si realmente se ha arreglado. En este caso, usamos Travis para comprobar que los tests pasan las pruebas y así asegurar su correcto funcionamiento.

En este commit se soluciona el error: [commit](https://github.com/Decide-Palkia/decide/commit/39f27c1a580f01658858892485093c6bbc7459e2)

Al ver los demás miembros que el problema está realmente solucionado y que los tests pasan las pruebas de Travis sin ningún problema, se podrá cerrar la Issue con un comentario significativo para dejar claro que el fallo ha sido resuelto.

## Forma de gestionar incidencias externas

Por otro lado, en nuestro grupo de trabajo hemos decidido, que al tener un mismo repositorio “Decide/Palkia” podemos crear Issues y adjuntar a los miembros del grupo con los que tenemos conflictos para que así vean el problema entre ambos subsistemas para poder solucionarlos.
El proceso sería el siguiente:
1. Un miembro del equipo descubre un fallo en la aplicación, dicho fallo no es de nuestro subsistema, sino de otro grupo. Lo que tendrá que hacer será:

2. Ir a GitHub, concretamente al repositorio “Decide/Palkia”

3. Crear una Issue de la siguiente forma: el título será “Problema PostProcesado-Cabina” si existiera un problema entre nuestro subsistema y el de cabina, seguido de algún comentario significativo.

4. En la descripción de este se explicará el problema encontrado y los errores que salían. Aparte de una posible solución, en el caso de que se nos ocurriese.

5. El equipo asignado será avisado por el grupo de WhatsApp del repositorio de “Decide/Palkia” y verá la Issue, en este momento realizará los cambios oportunos para solucionar el problema.

6. Una vez solucionado, nos avisarán para que volvamos a comprobar si se ha solucionado o no dicho error.

7. Por último, si el problema ha sido solucionado con éxito, se cerrará la Issue, escribiendo al final un comentario que describa un poco la solución tomada para arreglar el fallo.

Al no existir integración de momento con ningún otro subsistema, no se pueden ver ejemplos de como se desarrollaría el proceso de esta Issue.


PROPUESTA DE CAMBIO
La propuesta del cambio que vamos a explicar es como implementar el algoritmo simple paso a paso.
Comenzamos yendo a nuestro repositorio de Decide/Palkia y cogiendo la URL de este para hacernos un git clone en nuestro ordenador donde queramos, ya sea directamente en el escritorio o en alguna carpeta concreta.
Lo siguiente que debemos hacer ajustar los archivos LocalSettings, Dockerfile y demás archivos que tengamos que poner nuestra información para que no de errores.
Después nos creamos una rama siguiendo el patrón establecido por nuestro equipo de desarrollo, para ello hacemos git branch “nombreRama” y asi la creamos, para cambiarnos a esa rama hacemos git checkout “nombreRama”.
Una vez en la rama, podemos empezar a trabajar, usaremos por ejemplo Visual Studio Code para realizar la implementación de dicho algoritmo. 
Recordemos que el algoritmo simple se basa en dividir entre un mismo divisor los votos de los diferentes partidos, siendo el reparto proporcional equitativo entre todos. En general, no es posible alcanzar la proporcionalidad exacta, ya que no es posible asignar un número decimal de escaños. Este problema lo hemos solucionado asignando el resto de los escaños a la mayor parte decimal restante de forma decreciente.
Una vez tenemos el algoritmo acabado debemos comprobar que funciona correctamente, para ello realizaremos unos tests para poder saber si realmente la implementación del algoritmo ha sido exitosa. 
Importante mencionar que cada cambio que hagamos debemos hacerle un git commit + git push para subirlo a nuestra rama y no perder lo que llevemos hecho.
Por ultimo para comprobar que estos tests pasan las pruebas y el algoritmo funciona debemos probarlo usando el comando “python3 ./manage.py test” y si todo va bien se sube con commit+push. Luego travis también pasará las pruebas automaticamente. Recordar que para poder usar el Travis tenemos que ponerle la clave que sacaremos del mismo repositorio en la aplicación de Codacy.
Si todo funciona y sale bien, podremos hacerle git merge a nuestra rama con la principal para juntarlo con el resto de algoritmos implementados.
PROPUESTA DE CAMBIO
La propuesta del cambio que vamos a explicar es como implementar el algoritmo simple paso a paso.
Comenzamos yendo a nuestro repositorio de Decide/Palkia y cogiendo la URL de este para hacernos un git clone en nuestro ordenador donde queramos, ya sea directamente en el escritorio o en alguna carpeta concreta.
Lo siguiente que debemos hacer ajustar los archivos LocalSettings, Dockerfile y demás archivos que tengamos que poner nuestra información para que no de errores.
Después nos creamos una rama siguiendo el patrón establecido por nuestro equipo de desarrollo, para ello hacemos git branch “nombreRama” y asi la creamos, para cambiarnos a esa rama hacemos git checkout “nombreRama”.
Una vez en la rama, podemos empezar a trabajar, usaremos por ejemplo Visual Studio Code para realizar la implementación de dicho algoritmo. 
Recordemos que el algoritmo simple se basa en dividir entre un mismo divisor los votos de los diferentes partidos, siendo el reparto proporcional equitativo entre todos. En general, no es posible alcanzar la proporcionalidad exacta, ya que no es posible asignar un número decimal de escaños. Este problema lo hemos solucionado asignando el resto de los escaños a la mayor parte decimal restante de forma decreciente.
Una vez tenemos el algoritmo acabado debemos comprobar que funciona correctamente, para ello realizaremos unos tests para poder saber si realmente la implementación del algoritmo ha sido exitosa. 
Importante mencionar que cada cambio que hagamos debemos hacerle un git commit + git push para subirlo a nuestra rama y no perder lo que llevemos hecho.
Por ultimo para comprobar que estos tests pasan las pruebas y el algoritmo funciona debemos probarlo usando el comando “python3 ./manage.py test” y si todo va bien se sube con commit+push. Luego travis también pasará las pruebas automaticamente. Recordar que para poder usar el Travis tenemos que ponerle la clave que sacaremos del mismo repositorio en la aplicación de Codacy.
Si todo funciona y sale bien, podremos hacerle git merge a nuestra rama con la principal para juntarlo con el resto de algoritmos implementados.
PROPUESTA DE CAMBIO
La propuesta del cambio que vamos a explicar es como implementar el algoritmo simple paso a paso.
Comenzamos yendo a nuestro repositorio de Decide/Palkia y cogiendo la URL de este para hacernos un git clone en nuestro ordenador donde queramos, ya sea directamente en el escritorio o en alguna carpeta concreta.
Lo siguiente que debemos hacer ajustar los archivos LocalSettings, Dockerfile y demás archivos que tengamos que poner nuestra información para que no de errores.
Después nos creamos una rama siguiendo el patrón establecido por nuestro equipo de desarrollo, para ello hacemos git branch “nombreRama” y asi la creamos, para cambiarnos a esa rama hacemos git checkout “nombreRama”.
Una vez en la rama, podemos empezar a trabajar, usaremos por ejemplo Visual Studio Code para realizar la implementación de dicho algoritmo. 
Recordemos que el algoritmo simple se basa en dividir entre un mismo divisor los votos de los diferentes partidos, siendo el reparto proporcional equitativo entre todos. En general, no es posible alcanzar la proporcionalidad exacta, ya que no es posible asignar un número decimal de escaños. Este problema lo hemos solucionado asignando el resto de los escaños a la mayor parte decimal restante de forma decreciente.
Una vez tenemos el algoritmo acabado debemos comprobar que funciona correctamente, para ello realizaremos unos tests para poder saber si realmente la implementación del algoritmo ha sido exitosa. 
Importante mencionar que cada cambio que hagamos debemos hacerle un git commit + git push para subirlo a nuestra rama y no perder lo que llevemos hecho.
Por ultimo para comprobar que estos tests pasan las pruebas y el algoritmo funciona debemos probarlo usando el comando “python3 ./manage.py test” y si todo va bien se sube con commit+push. Luego travis también pasará las pruebas automaticamente. Recordar que para poder usar el Travis tenemos que ponerle la clave que sacaremos del mismo repositorio en la aplicación de Codacy.
Si todo funciona y sale bien, podremos hacerle git merge a nuestra rama con la principal para juntarlo con el resto de algoritmos implementados.
PROPUESTA DE CAMBIO
La propuesta del cambio que vamos a explicar es como implementar el algoritmo simple paso a paso.
Comenzamos yendo a nuestro repositorio de Decide/Palkia y cogiendo la URL de este para hacernos un git clone en nuestro ordenador donde queramos, ya sea directamente en el escritorio o en alguna carpeta concreta.
Lo siguiente que debemos hacer ajustar los archivos LocalSettings, Dockerfile y demás archivos que tengamos que poner nuestra información para que no de errores.
Después nos creamos una rama siguiendo el patrón establecido por nuestro equipo de desarrollo, para ello hacemos git branch “nombreRama” y asi la creamos, para cambiarnos a esa rama hacemos git checkout “nombreRama”.
Una vez en la rama, podemos empezar a trabajar, usaremos por ejemplo Visual Studio Code para realizar la implementación de dicho algoritmo. 
Recordemos que el algoritmo simple se basa en dividir entre un mismo divisor los votos de los diferentes partidos, siendo el reparto proporcional equitativo entre todos. En general, no es posible alcanzar la proporcionalidad exacta, ya que no es posible asignar un número decimal de escaños. Este problema lo hemos solucionado asignando el resto de los escaños a la mayor parte decimal restante de forma decreciente.
Una vez tenemos el algoritmo acabado debemos comprobar que funciona correctamente, para ello realizaremos unos tests para poder saber si realmente la implementación del algoritmo ha sido exitosa. 
Importante mencionar que cada cambio que hagamos debemos hacerle un git commit + git push para subirlo a nuestra rama y no perder lo que llevemos hecho.
Por ultimo para comprobar que estos tests pasan las pruebas y el algoritmo funciona debemos probarlo usando el comando “python3 ./manage.py test” y si todo va bien se sube con commit+push. Luego travis también pasará las pruebas automaticamente. Recordar que para poder usar el Travis tenemos que ponerle la clave que sacaremos del mismo repositorio en la aplicación de Codacy.
Si todo funciona y sale bien, podremos hacerle git merge a nuestra rama con la principal para juntarlo con el resto de algoritmos implementados.

# Propuesta de cambio
La propuesta del cambio que vamos a explicar es como implementar el algoritmo simple paso a paso.

Comenzamos yendo a nuestro repositorio de Decide/Palkia y cogiendo la URL de este para hacernos un git clone en nuestro ordenador donde queramos, ya sea directamente en el escritorio o en alguna carpeta concreta.

Lo siguiente que debemos hacer ajustar los archivos LocalSettings, Dockerfile y demás archivos que tengamos que poner nuestra información para que no de errores.

Después nos creamos una rama siguiendo el patrón establecido por nuestro equipo de desarrollo, para ello hacemos git branch “nombreRama” y asi la creamos, para cambiarnos a esa rama hacemos git checkout “nombreRama”.
Una vez en la rama, podemos empezar a trabajar, usaremos por ejemplo Visual Studio Code para realizar la implementación de dicho algoritmo. 

Recordemos que el algoritmo simple se basa en dividir entre un mismo divisor los votos de los diferentes partidos, siendo el reparto proporcional equitativo entre todos. En general, no es posible alcanzar la proporcionalidad exacta, ya que no es posible asignar un número decimal de escaños. Este problema lo hemos solucionado asignando el resto de los escaños a la mayor parte decimal restante de forma decreciente.

Una vez tenemos el algoritmo acabado debemos comprobar que funciona correctamente, para ello realizaremos unos tests para poder saber si realmente la implementación del algoritmo ha sido exitosa. 

Importante mencionar que cada cambio que hagamos debemos hacerle un git commit + git push para subirlo a nuestra rama y no perder lo que llevemos hecho.

Por ultimo para comprobar que estos tests pasan las pruebas y el algoritmo funciona debemos probarlo usando el comando “python3 ./manage.py test” y si todo va bien se sube con commit+push. Luego travis también pasará las pruebas automaticamente. Recordar que para poder usar el Travis tenemos que ponerle la clave que sacaremos del mismo repositorio en la aplicación de Codacy.

Si todo funciona y sale bien, podremos hacerle git merge a nuestra rama con la principal para juntarlo con el resto de algoritmos implementados.

# Conclusiones y trabajo futuro

En este proyecto, tras haber completado la entrega a tiempo, se pueden obtener bastantes conclusiones a nivel de equipo y a nivel de proyecto.

## Empecemos por las de nivel de equipo:

Como conclusiones posibles a nivel de equipo podemos destacar el buen ambiente que ha existido entre los miembros del grupo, aunque al principio no nos conocíamos muy bien todos los integrantes el trato entre nosotros ha sido excepcional y no ha surgido ningún tipo de problema. También es importante nombrar la ayuda entre los miembros, si alguno tenía algún tipo de problema siempre podía preguntar por el grupo o en persona que alguien le iba a intentar ayudar como pudiese. 
Por otro lado, en un principio existieron problemas de organización, ya que no sabíamos muy bien por dónde empezar ni cómo hacerlo, esto produjo un retraso en el comienzo del desarrollo del proyecto. 

En el momento de empezar a trabajar, se asignaron tareas tanto de documentación como de implementación a los miembros del grupo, para ello usamos Trello, y así tener un pequeño control de como avanzaba el proyecto, algo que nos ayudó para que cada miembro tuviese claro que tenía que hacer en todo momento. Podemos catalogar esto como un aspecto positivo.
Como conclusión final el equipo ha trabajado correctamente y ha abordado el proyecto de la forma más completa posible.

## Ahora hablaremos sobre las conclusiones a nivel de proyecto:

A nivel de proyecto podemos destacar que se entrega el proyecto acabado funcionando correctamente y se puede desplegar en Heroku sin ningún problema.

Por otro lado, es importante destacar la falta de integración con otros subsistemas debido a la falta del subsistema de “Mixnet”, el cual no lo cogió nadie, que es el que llamaría al nuestro para poder realizar el post procesado de los votos.
La conclusión general es que el proyecto tiene un buen acabado ya que todas las implementaciones funcionan correctamente y tienen bastantes tests de pruebas, lo que hace que el trabajo haya sido completo, pero nos mal sabor de boca el no haber podido integrarnos con otros grupos de Decide/Palkia.

## MEJORAS

Por último, tenemos un apartado de mejoras para futuros proyectos, tratando de las cosas que no han ido tan bien y que deberían mejorarse en futuros trabajos/entregas.

Como mejora principal podemos destacar la mala organización al principio del proyecto para realizar las primeras tareas, no debería pasar algo así ya que produce un retraso considerable a la hora de llevar a cabo la implementación ya que nos vemos más justos de tiempo para la entrega final.

Además, es importante recordar el mal nombramiento de ramas en algunos casos a la hora de crearlas, ya que había miembros que no tenían claro el patrón que había que seguir. Esto produjo cierto descontrol ya que no se sabía a ciencia cierta de donde había salido esa rama ni para que servía concretamente.

Por último, comentar la falta de integración con otros subsistemas debido la falta del subsistema “Mixnet”, que no fue asignado a ningún grupo de “Decide/Palkia”.

