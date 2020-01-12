# Documento del proyecto
Este es el documento del proyecto desarrollado por el equipo de Votación de Decide-Palkia

## Resumen ejecutivo
Debido a los cambios que se enumerarán más adelante, el módulo de 'votación' queda modificado y muy diferenciado respecto a su posterior funcionamiento. 

Anteriormente, la votación se hacía referida a una o más preguntas, dando las respectivas opciones. Ahora, la votación será para elegir al presidente del gobierno, así como los diputados de dicho gobierno.

Cada partido que quiera presentarse a la votación deberá presentar un fichero CSV, con los integrantes del futurible gobierno, así como un candidato a presidente. Este fichero deberá pasar un sistema de validación automático al ser importado en el sistema, enumerando los errores que presente y siendo posible descargar un PDF con todos los errores de cada fichero, diferenciando al fichero al que pertenecen.

También es posible elegir una url personalizada para la votación que se está creando, es decir, en lugar de acceder mediante el enlace proporcionado por el sistema, si el encargado de la Junta Electoral Central introduce una url personalizada, se podrá acceder a esta votación mediante el siguiente enlace: `http://serverurl/voting/show/<urlPresonalizada>`.

Si el encargado de crear la votación introduce una fecha de inicio y otra de fin, la votación se iniciará y finalizará automáticamente, evitando así posibles errores humanos.

Estas votaciones podrán ser visualizadas mediante un listado nuevo, pudiendo realizar las acciones individuales de cada votación desde ahí, como son las CRUD generales, así como una selección múltiple para poder eliminar varias votaciones a la vez.

Debido a la necesidad de integrarse con varios módulos, se ha generado una función para poder solicitar una votación mediante su id, para así obtener el objeto JSON y realizar las funciones que cada módulo considere oportuno.

Además de estas percepciones técnicas, en este proyecto se ha tratado se seguir un flujo de trabajo ágil, incorporando GitFlow para la gestión de las ramas de trabajo.

Conjunto a esto, para aprovechar las funcionalidades que aportan GitHub, además de alojamiento del repositorio, usamos las issues para reflejar las mejoras del proyecto y las necesidades de otros módulos de nuestro desarrollo.

### Indicadores del proyecto

| Miembro del equipo | Horas | Commits | Tests | LoC | Issues | Incremento |
|---|---|---|---|---|---|---|
| Campaña Álvarez, David | 80 | 38 | 6 | 1708 | [7](https://github.com/Decide-Palkia/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+assignee%3Adavcamalv) |  1. Show voting  2. Copy Voting  3. Validación csv  4. Formulario Votación 5.Creacion CSV|
| Cárdenas Luque, Antonio | 80 | 29 | 6 | 1654 | [8](https://github.com/Decide-Palkia/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+assignee%3Aantcarluq) | 1. Lista Votaciones 2. CSS votaciones 3. Mejora CSS show 4. Descarga PDF 5. Coordinación y comunicación entre equipos |
| Delgado Luna, Ángel | 70 | 47 | 6 | 627 | [9](https://github.com/Decide-Palkia/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+assignee%3Aangel96+) | 1. Modelo Candidato 2. Modelo Candidatura 3. Url Custom 4. Show voting 5. Modulo planificador |
| Lorenzo Pérez, Juan María | 70 | 21 | 6 | 1032 | [6](https://github.com/Decide-Palkia/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+assignee%3Ajualorper) | 1. Markdown  2. Css formulario votacion  3. Validacion CSV |
| Pérez Gutiérrez, Manuel Cecilio | 65 | 27 | 6 | 1453 | [8](https://github.com/Decide-Palkia/decide/issues?utf8=%E2%9C%93&q=is%3Aissue+assignee%3Amanelcecs+) | 1. Formulario Votación  2.Modelo Votación |
| TOTAL | 365 | 94 | 30 | 6474 | 38 | 14 |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:

* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

***
### Evidencias commits y lineas de código
_En número de commits difiere con los estipulados ya que GitHub Insights no tiene encuenta los merge entre ramas_


![Commits y LoC DavCamAlv](https://i.imgur.com/XlcwKbo.jpg)
![Commits y LoC AntCarLuq](https://i.imgur.com/hWvgiQg.jpg)
![Commits y LoC AncDelLun](https://i.imgur.com/ByZ157k.jpg)
![Commits y LoC JuaLorPer](https://i.imgur.com/6NzrPMU.jpg)
![Commist y LoC ManPerGut](https://i.imgur.com/qT0Lvho.jpg)


***

### Integración con otros equipos

* Cabina: la necesidad de generar una nueva interfáz de la cabina debido al cambio del modelo de la votación y el añadido de las candidaturas y candidatos.

* Censo: El sistema está integrado con Censo pese a que no ha sido necesario ningún acuerdo entre equipos. Cabe señalar que hemos estado integrado a nivel de comunicación. 

* Postprocesado: Debido a que el modulo de Votacion y PostProcesado está unido mediante la Mixnet, y este es un modulo huerfano, el flujo de integración no tiene repercusión. Sin embargo a nivel de comunicación, de acuerdos y de modelos si ha habido integración.

### Descripción del sistema
Dento del diseño que tenía Decide, en concreto, el subsitema de 'votación', tenemos la necesidad de realizar las siguientes modificaciones:
(Notese que las issues tienen otras relacionadas que aumentan la funcionalidad, pero aquí quedan estipuladas las generales)
* [Diseño de Interfaz amigable - Formulario Votaciones](https://github.com/Decide-Palkia/decide/issues/39)
* [Diseño Interfaz amigable - Lista de votaciones](https://github.com/Decide-Palkia/decide/issues/48)
* [Customización de URL para Votacion](https://github.com/Decide-Palkia/decide/issues/80)
* [Copiar votación](https://github.com/Decide-Palkia/decide/issues/63)
* [Creación lista de candidatos](https://github.com/Decide-Palkia/decide/issues/61)
* [Inicialización automatica de la votación](https://github.com/Decide-Palkia/decide/issues/79)
* [Nuevo modelos - Candidato y Candidatura](https://github.com/Decide-Palkia/decide/issues/37)
* [Validacion fichero CSV](https://github.com/Decide-Palkia/decide/issues/162)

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

***

### Visión global del proceso de desarrollo
En primer lugar, se construyó una máquina virtual para tener todos lo miembros del equipo una misma configuración, el contenido de esta máquina se explicará en el siguiente punto.

A continuación, determinamos que, para que el trabajo interno así como las futuras integraciones con otros módulos fuesen más ágiles, se propuso el uso de GitFlow, ayudados de la herramienta GitKraken, para así tener un mayor control del estado de las ramas de desarrollo.
Esto fue propuesto al resto de equipos y se aceptó, dando asi al nacimiento de un equipo de trabajo en GitHub, donde se aloja nuestro repositorio principal y del cual, nace una rama por cada módulo a desarrollar.

Posteriormente, dentro de la rama de trabajo de nuestro módulo, se prepararon diferentes ramas de 'features', las cuales fueron establecidas desde el análisis de los requisitos y la eliminación de dependecias entre sí. Dando lugar al conjunto de requisitos reflejados anteriormente, así como los requisitos que nacen de los principales.

A partir de aquí, los requisitos quedaron asignados y priorizados y comenzó el desarrollo. 

### Entorno de desarrollo

El desarrollo descrito a lo largo de esta wiki y visible mediante la metodología de ramas citada, se ha compuesto fundamentalmente por el uso de una máquina virtual.

Esta se caracteriza por tener un Ubuntu 18.04 (Mínimo recursos) instalado junto con los siguientes programas para realizar el desarrollo:

- Visual Studio Code (IDE) 1.40.2
- DBeaver (Gestor de Base de datos) 6.3.0
- Docker Community Edition (Entorno - PreProducción) 
- PostgreSQL 10.10



***
### Gestión de incidencias
En este punto, se describe el proceso de gestión de incidencias, la creación, la asignación y el cierre.

### Incidencias Internas
Deberá contener un título descriptivo, así como un mensaje en el cual se detalle el error encontrado y si procede, los pasoso a seguir para replicarlo junto a capturas para indicar el problema. Además, se enlaza al requisito al cual debe hacer referencia.

Deberán añadirse las etiquetas `voting` y otra indicando el estado de criticidad del problema.
El creador de la issue deberá comunicar la creación de errores al grupo común para gestionar quien debe asignarsela.

Una vez asignada, la issue es analizada y pasa a ser aceptada o rechazada.
Si se acepta, el desarrollador realiza el análisis necesario para restaurar la funcionalidad y tras conseguirlo, comunicará el cierre de la misma.

Ejemplo de issue interna: [Bug en la validación](https://github.com/Decide-Palkia/decide/issues/60)

### Incidencias Externas
Deberá contener un título descriptivo, así como un mensaje en el cual se detalle el error encontrado y si procede, los pasoso a seguir para replicarlo junto a capturas para indicar el problema. Además, se enlaza al requisito al cual debe hacer referencia.

Deberán añadirse las etiquetas `voting` y otra indicando el estado de criticidad del problema y el módulo al que pertenece.
El creador de la issue deberá comunicar la creación de errores al coordinador de grupos para que este comunique al grupo referenciado dicha issue quedando la gestión en manos del grupo objetivo.

Como ejemplo de issue creada hacia nosostros por otro grupo: [None al recuperar candidaturas](https://github.com/Decide-Palkia/decide/issues/103)
***
### Gestión del código fuente
Anteriormente, ya se ha hecho referencia a la gestión del código fuente, el uso del tandem GitHub y GitKraken para la gestión del repositorio. Debido a la pluralidad de los equipos y a la multitud de desarrolladores, el uso de de GitFlow junto con estas herramientas, da la versatilidad necesaria para la integración entre todos los equipos.

Para la gestión de los commits, se ha seguido el siguiente esquema:

`<type>(<scope>): <subject>`

**type**
* feat (new feature)
* fix (bug fix)
* docs (changes to documentation)
* style (formatting, missing semi colons, etc; no code change)
* refactor (refactoring production code)
* test (adding missing tests, refactoring tests; no production code change)
* chore (updating grunt tasks etc; no production code change)

**scope**
* init
* runner
* watcher
* config
* web-server
* proxy
* etc.

_Tras cada commit, es necesario lanzar las pruebas antes de realizar el push al repositorio, para así verificar que el desarrollo realizado no ha sido corrompido_

Por último, la base de datos ha sido gestionada mediante la herramiente DBiever, que proporciona una interfaz gráfica de la base de datos de PostgresSQL

### Gestión de la construcción e integración continua (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Proceso de integración continua que usa
* Herramientas que está usando para dar soporte a ese proceso
* Cuáles son los (al menos) 5 indicadores de calidad de los builds que ha utilizado para guiar su proceso. De detalles sobre este aspecto.
***
### Gestión de liberaciones, despliegue y entregas (1.500 palabras aproximadamente)
Para este proyecto se ha elegido la licencia se software libre con copyleft, ya que, valorando el entorno en el que se desarrolla este proyecto, vemos que apostando por esta licencia favorecemos el intercambio de proyectos y conocimientos entre desarrolladores. En concreto, la licencia usada es: **GNU Affero General Public License v3.0**

### Proceso de despliegue

1. Todo incremento valido, se remitira a la rama voting-principal.
2. Esta, una vez realizada la subida, pedirá a travis realizar las gestiones de integración y entrega continua. Analizando que la aplicación cumpla con los requisitos minimos para evitar el maximo numero de errores posible.
3. Una vez aceptado, travis gestionará el despliegue y llamará a heroku para generar la aplicación. Previamente, teniendo en cuenta, la inicialización previa de la aplicación web.

### Proceso de entregas

El proceso de entrega seguirá los siguientes pasos:

1.  Cumplimentar formulario PDF para la defensa o presentación del producto final.
2.  Cumplimentar formulario online con los diferentes items necesarios para probar el producto.
3.  Todos los incrementos se encontrarán disponibles en la rama <master>
3.  Despliegue en la plataforma Heroku
4.  Generación de la documentación correspondiente mediante redacción de diferentes wikis para reflejar el trabajo del equipo de desarrollo junto con su diario de equipo.

***
### Ejercicio de propuesta de cambio
El esquema a seguir para realizar un cambio en el proyecto es el siguiente:
1. Crear la issue y asignarla a un miembro del equipo.
2. Actualizar el repositorio.
3. Generar la nueva rama _feature_ para el cambio.
4. Generar el entorno virtual e instalar los requisitos.
5. Lanzar las pruebas.
6. Hacer los cambios oportunos.
7. Hacer los test necesarios y relanzar las pruebas.
8. Hacer commit de los cambios.
9. Hacer pull de los cambios.
10. Merge de las ramas.
11. Cerrar la issue del cambio.


**Añadir en la lista de votaciones un saludo al administrador**
1. Se crea la incidencia en github y se asigna. (Suponemos que es la número 999)
En este caso sería: 
	- Título: Saludo al administrador
	- Descripicón: Añadir un saludo al administrador (Hola admin) en la vista de listar las votaciones.
	- Labels: frontend, voting, enhancement
	- Asignado: 
2. Actualizar nuestra rama develop (voting-develop): 

   2.1. `git checkout voting-develop`

   2.2. `git pull`
3. Crear a partir de develop actualizad, una rama feature con un nombre descriptivo (voting-feature/saludo-admin): git checkout -b voting-feature/saludo-admin
4. En un entorno virtual, instalar el requirements.txt por si hubiera paquetes nuevos: `source bin/activate, pip install -r requirements.txt`
5. Lanzar las pruebas para asegurarnos que el sistema es estable: `./manage.py test voting`
6. Hacer el cambio con visual studio: `voting -> templates -> votings.html -> <p> Hola admin </p>`. Para ver los resultados: `./manage.py runserver`
7. Relanzar las pruebas, para verificar la integridad del sistema: `./manage.py test voting`
8. Commitear el cambio a la rama: 

   8.1. `git add .`

   8.2. `git commit -m "feat(admin): Saludo al administrador" -m "En la vista de listar las votaciones, se ha añadido un saludo al administrador (como se pide en la issue #999)"` 
9. Subimos los cambios a la rama: `git push`
10. Hacemos merge de la rama voting-feature/saludo-admin en voting-develop: 

   10.1. `git checkout develop`

   10.2. `git merge voting-feature/saludo-admin`
11. Cerrar la issue en github

### Conclusiones y trabajo futuro

**Conclusiones**
* Conocer el framework es un paso importante en el desarrollo de este proyecto, por lo cuál, es necesario más implicación por parte de los alumnos para aprender los conocimientos necesarios para el exito del proyecto.
* El proceso de comunicación entre los módulos es vital así como el análisis de los requisitos a abordar en el estadio temprano del proyecto.
* Una gestión ágil del repositorio es bueno para facilitar la integración futura entre módulos.

**Trabajo Futuro**
