Diario del equipo de Censo. Se recopilará el seguimiento de las reuniones que realizará el equipo.

# Decide-Palkia-Censo

* grupo 2
* ID de opera: 160
* Curso escolar: 2019/2020
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3

## Miembros del grupo (en orden alfabético según apellido):
* Batista Núñez, Francisco
* Ferrete Molle, José Antonio
* González Gutiérrez, Jose Manuel
* Maestre, Jose Manuel
* Martínez Rojas, Antonio

# Resumen de total de reuniones empleadas en el equipo
* Total de reuniones: 4
* Total de reuniones presenciales: 1
* Total de reuniones virtuales: 3
* Total de tiempo empleado en reuniones presenciales: 1h
* Total de tiempo empleado en reuniones virtuales: 3h y 25 min

# Actas de acuerdos de las reuniones en las que se tomaron decisiones importantes
## ACTA 2019-01

* Asistentes: 
  * José Manuel González Gutiérrez
  * Antonio Martínez Rojas
  * José Antonio Ferrete Molle
  * Francisco Batista Núñez
  * José Manuel Maestre Rodríguez

* Puntos del día:  
  * Entorno de desarrollo que se va a usar a lo largo de la ejecución del proyecto.
  * Cómo se va a trabajar de forma grupal.
  * Cómo nos vamos a comunicar de forma interna.

* Discusión:  
  Cada integrante del grupo tiene una forma de trabajar distinta, lo cual hace difícil consensuar un entorno de desarrollo que satisfagan las peticiones de todos los integrantes. Se proponen multitud de entornos, configuraciones y combinaciones de ellos.

  De forma grupal, se propone de forma consensuada el siguiente esquema de trabajo:
  * En primer lugar, se lleva a cabo el desarrollo de la funcionalidad, arreglo o mejora en el código.
  * Tras finalizar lo anterior, se probará de forma local la funcionalidad, y en caso de éxito, se realizará un despliegue aislado en docker para comprobar que efectivamente, la funcionalidad ha sido desarrollada de una forma desacoplada al equipo local del desarrollador
Finalmente, se proponen varios canales (telegram, whatsapp, slack) y tipos de reunión (presencial, via skype/discord/teamviewer/jitsi), y se exponen pros y contras de cada uno de ellos, con el fin de llevar a cabo la comunicación interna del equipo.

* Conclusiones

  * Cada integrante del equipo trabajará con el IDE que más cómodo le resulte, con el fin de evitar curvas de aprendizajes, o tiempos de adaptación al mismo.
  * Derivado de lo anterior, para determinar que el código no tiene dependencias directas con el entorno de desarrollo de cada integrante, se llevara el esquema de trabajo descrito anteriormente, para asegurar que el proyecto, dotado de una configuración global, puede funcionar independientemente de la máquina donde se ejecute y la configuración de la misma.
  * Se concluye con que el canal de comunicación será Telegram, mediante un grupo en el que estarán presentes los 5 integrantes del equipo. También se decide que el canal para las reuniones no presenciales será Jitsi. Finalmene, las reuniones presenciales se realizarán en la Escuela Técnica Superior de Ingeniería Informática.

## ACTA 2019-02
* Asistentes: 
  * José Manuel González Gutiérrez
  * Antonio Martínez Rojas
  * José Antonio Ferrete Molle
  * Francisco Batista Núñez
  * José Manuel Maestre Rodríguez

* Puntos del día:  
  * Integración con los demás equipos: Quien se encarga de coordinar nuestro equipo con el resto de equipos de la organización Decide-Palkia  

* Discusión:  
Debido a que nuestro equipo pretende integrarse con el resto de equipos, se necesita la figura de un coordinador, el cual será el encargado de comunicar nuestro equipo con el resto de equipos de la organización. Este será encargado de realizar las incorporaciones de las funcionalidades desarrolladas por nuestro equipo al resto, es decir, será el encargado de incorporar nuestras funcionalidades a la rama “develop” del repositorio de la organización, donde se encontrará una versión estable del proyecto Decide con las funcionalidades que hagan otros equipos de trabajo.   

* Conclusiones:  
Se decide que Francisco será el coordinador del equipo. Este tendrá que desempeñar las tareas anteriormente mencionadas, y también aquellas que surjan de forma conjunta entre equipos. 

## ACTA 2019-03
* Asistentes: 
  * José Manuel González Gutiérrez
  * Antonio Martínez Rojas
  * José Antonio Ferrete Molle
  * Francisco Batista Núñez
  * José Manuel Maestre Rodríguez

* Puntos del día: 
  * Repositorio de GIT: Cómo va a trabajar nuestro equipo en el repositorio de GitHub de la organización de Decide-Palkia.
  * Trabajo en paralelo: Estructura de commits, issues…

* Discusión:  
La gestión del código es algo primordial a la hora de desarrollar la funcionalidad del proyecto Decide. Es por ello que se debe decidir la estrategia de ramificación que vamos a seguir de forma interna. También se deben de establecer pautas y estructuras para las issues y commits, para así poder organizar el trabajo de la forma más correcta posible.  

* Conclusiones:  
  Se va a simular un repositorio dentro del repositorio de la organización: la rama “census-feature” será, de forma interna, la conocida rama “develop” habitual. De esta forma, toda la funcionalidad que se implemente en esa rama debe de cumplir con los requisitos típicos de una rama “develop” convencional (el código debe de ser funcional, versión considerablemente estable…). Por otro lado, Para cada incremento que se vaya a realizar, se creará una rama “census-nombreFuncionalidad”, donde “nombreFuncionalidad” será el nombre de la funcionalidad que se vaya a realizar. Estas ramas, cada vez que posean la funcionalidad terminada y probada, se incorporarán a la rama “census-feature” mediante un “git merge”.

  Cada funcionalidad, bug o tarea a desarrollar en el proyecto será correctamente descrita en una issue. Poseerá mínimo el label “census”, y otras (si procede), como puede ser “bug”. Las issues podrán ser autoasignadas o no, y deberán de ser cerradas una vez que se haya subido el commit al repositorio que de fin al desarrollo de lo descrito en dicha issue. Las issues que describan un bug, deberán poseer una descripción tanto del error, como de la forma de replicarlo, y un screenshoot si procede.  

  Finalmente, los commits deberán de respetar las buenas prácticas de la asignatura: Deberán de tener un título y una descripción concisa y adecuada. Para normalizar el mensaje de los commits, se desarrollará un archivo “.gitmessage” al que se incorporará una estructura predefinida para la correcta realización de los commits al repositorio. 

## ACTA 2019-04
* Asistentes: 
  * José Manuel González Gutiérrez
  * Antonio Martínez Rojas
  * José Antonio Ferrete Molle
  * Francisco Batista Núñez
  * José Manuel Maestre Rodríguez

* Puntos del día: 
  * Seguimiento del proyecto: Cuál es la situación actual del desarrollo de las funcionalidades, y como vamos a dar fin a las tareas restantes.

* Discusión:  
  El desarrollo de las funcionalidades del proyecto está viéndose retrasado, ya que los integrantes del equipo han atravesado una época de varias entregas, exámenes, etc. Ciertas funcionalidades, como la de exportar los datos del censo a formato CSV, están terminadas, pero aún quedan bastantes funcionalidades y tareas por llevar a cabo.   

  Se plantea la problemática existente en cuanto a la integración con los demás equipos, ya que tanto los integrantes de nuestro equipo como los de los demás, carecen de experiencia previa (por norma general) en una integración conjunta con un número tan grande de personas/equipos, lo cual ha sido otra de las principales causas del retraso en el desarrollo de las funcionalidades.  

  Debido a que se acerca el período de vacaciones de Navidad, se deben de acordar ciertos asuntos para poder cumplir con el objetivo del proyecto.  

* Conclusiones:  
  De cara a las vacaciones de navidad, donde las fechas y el desplazamiento de los integrantes es complicado, se acuerda realizar un reporte diario individual (leve) del avance de cada integrante en el desarrollo de sus tareas, para así mantener una visión clara del estado actual del desarrollo. Este reporte se realizará mediante Telegram.   

  Se acuerda también un reparto de tareas, volcadas en issues en el repositorio de GitHub de la organización Decide-Palkia. 

