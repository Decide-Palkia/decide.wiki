Diario del equipo de Cabina. Se recopilará el seguimiento de las reuniones que realizará el equipo.

# Decide-Palkia-Cabina

* grupo 2
* ID de opera: 160
* Curso escolar: 2019/2020
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3

## Miembros del grupo (en orden alfabético según apellido):
* Anglada Reina, Andrea
* Arenas Zayas, María del Carmen
* Gaitán Barrientos, Francisco
* Gil Baeza, David
* Gonzalez Conde, Julián
* López Vazquez, Vicente

# Resumen de total de reuniones empleadas en el equipo
* Total de reuniones: 5
* Total de reuniones presenciales: 4
* Total de reuniones virtuales: 1
* Total de tiempo empleado en reuniones presenciales: 8
* Total de tiempo empleado en reuniones virtuales: 2

# Actas de acuerdos de las reuniones en las que se tomaron decisiones importantes
## ACTA 2019-01 (16/10/2019)

* Asistentes: Todos los miembros del equipo
* Acuerdos tomados:
  * Acuerdo 2019-01-01: Bot para votar en Telegram como incremento. 
  * Acuerdo 2019-01-02: Cada miembro del grupo puede configurar su entorno de desarrollo como más prefiera. 
* Otros: Se resuelven dudas y problemas con las configuraciones de los entornos en los diferentes equipos

## ACTA 2019-02 (13-11-2019) 

* Asistentes: Todos los miembros del equipo. 
* Acuerdos tomados: 
  * Acuerdo 2019-01-01: Se establece la gestión del código fuente que realizaremos de manera interna.  
* Otros: Se hace lluvia de ideas sobre otros incrementos a realizar y se comenta la posibilidad de hacer incrementos en módulos huérfanos. Además se realiza seguimiento sobre el estado de la configuración del equipo por parte de cada miembro. 

## ACTA 2019-03 (04-12-2019) 

* Asistentes: Todos los miembros del equipo. 
* Acuerdos tomados: 
  * Acuerdo 2019-03-01: Se establece que el bot se realiza entre David y Fran. 
  * Acuerdo 2019-03-02: Se definen nuevos incrementos: 
    * Índice, nueva cabina de votación, nuevo login y registro por Andrea y María del Carmen, lo que precisa tocar también el módulo de autenticación. 
    * Nueva visualización de los datos por Vicente, lo que precisa tocar el módulo de visualización. 


## ACTA 2020-01 (03-01-2020) 

* Asistentes: Todos los miembros del equipo. 
* Acuerdos tomados: 
  * Acuerdo 2020-01-01: Se toma la decisión de no esperar a que el módulo de votación implemente el incremento necesario para la integración para seguir desarrollando. En la rama booth-principal seguiremos desarrollando los incrementos para Decide original, y crearemos una rama booth-integration en la cual adaptaremos los cambios a la integración si finalmente nos es posible por tiempo. En el bot se hará exactamente lo mismo, en develop se encontrará el bot que funcionará con Decide original y en develop-integration el bot funcional de la integración, versión que finalmente pasará a la rama master. 
* Otros: Comentamos nuestros avances en los incrementos y nos ayudamos en las respectivas dificultades. 


## ACTA 2020-02 (08-01-2020) 

* Asistentes: Todos los miembros del equipo. 
* Acuerdos tomados: 
  * Acuerdo 2020-02-01: Realizaremos 4 despliegues automáticos en Heroku mediante Travis. 
    * Respositorio decide-telegram-bot: Ramas develop (sin integración), y develop-integration y master (con integración). 
    * Respositorio decide: Ramas booth-principal (sin integración), y booth-integration y master (con integración). 

* Otros: Comentamos nuestros avances en los incrementos y nos ayudamos en las respectivas dificultades. 