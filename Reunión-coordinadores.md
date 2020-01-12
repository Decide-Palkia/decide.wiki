En esta página se muestran las actas de las reuiniones entre los coordinadores de los grupos.

**Participantes:**
* Batista Nuñez, Francisco
* Cárdenas Luque, Antonio
* Gil Baeza, David
* Rojas, Jose Manuel

***
# Reuniones

## Acta 10/10/2019 - Constitución del equipo Palkia
**Asistentes:** _Coordinadores_
**Tema:** Consititución

_Conclusiones:_ Se deja constancia de la actividad de cada grupo hasta el momento y de los aumentos funcionales propuestos para implementar por cada uno en el futuro.

## Acta 30/10/2019 - Requisitos del proyecto
**Asistentes:** _Coordinadores_
**Tema:** Requisitos del proyecto

_Conclusiones:_ 
   * Se exponen las distintas opciones para el proyecto y se decide el tipo de votación a implementar.
   * Se contempla que módulos huerfanos van a acoger el resto de módulos y el sistema principal de comunicación entre los coordinadores, quedando elegido "grupo de WhatsApp".

## Acta 30/10/2019 - Gestión de incidencias
**Asistentes:** _Integrantes de todos los equipos_
**Tema:** Gestion de incidencias

_Conclusiones:_ 

  Para la gestión de incidencias hemos decidido que vamos a usar la 
plataforma Github, ya que es donde tenemos nuestro repositorio 
compartido. Vamos a hacer uso de la funcionalidad issues que nos ofrece 
la plataforma. 
* Cuando ocurre una incidencia está será plasmada en forma de issue 
etiquetando al equipo responsable del módulo o bien responsable de 
subsanarla, además se incluirá una etiqueta con el tipo de issue (bug, 
documentación, etc.) y se asignará al responsable o responsables que 
tienen que hacerse cargo de ella. 
* La issue tendrá que tener un título descriptivo además de tener una 
descripción que indique el por qué del incidente y si fuera posible una 
posible solución. 
* Cuando el responsable haya solucionado el incidente deberá cerrar la 
issue dejando un breve comentario de lo que ha hecho.

## Acta 08/11/2019 - Gestión de código
**Asistentes:** _Coordinadores_
**Tema:** Gestión de código

_Conclusiones:_ 
Tras deliberarlo entre todos se ha concluido: 
1. La gestión del código se llevará a cabo en único repositorio de Git (a  
excepción del bot de telegram de cabina). 
2. El coordinador de cada grupo será owner del repositorio. 
3. La configuración de las ramas será mediante una aproximación a  
GitFlow en la que en general habrá: 
   * Una rama master donde se subirán las versiones finales 
   * Una rama develop donde se iran subiendo los incrementos de  
cada modulo  
   * Una rama <<modulo>>-principal por cada modulo que será el  
nexo entre las ramas comunes a Decide-Palkia y las ramas de  
cada módulo 
   * Cada módulo a partir de su rama principal podrá establecer la  
configuración

## Acta 20/11/2019 - Métricas
**Asistentes:** _Todos los integrantes de los equipos_
**Tema:** Métricas a tener en cuenta durante el desarrollo

_Conclusiones:_ 
 * Métrica: Porcentaje de código muerto -> Acción: Retirar el código muerto 
 * Métrica: Porcentaje de código duplicado -> Acción: Retirar el código 
duplicado 
 * Métrica: Fallos de identación -> Acción: Indentar bien 
 * Métrica: porcentaje de código testeado -> Acción: Hacer pruebas 
unitarias 
 * Métrica: Complejidad ciclomática -> Acción: Mantener la complejidad 
ciclomática

## Acta 22/11/2019 - Travis
**Asistentes:** _Coordinadores_
**Tema:** Configuración de Travis

_Conclusiones:_ 
 * Finalmente se ha logrado el objetivo de la reunión de configurar el Travis  
y el Codacy en la rama master y se ha llegado al acuerdo de preguntar el  
lunes 25/11/2019 acerca de cómo debemos afrontar el umbral de los  
resultados del Codacy. Es decir si un build debe fallar si no se cumplen  
los requisitos mínimos que marcamos o simplemente debemos de  
controlarlo nosotros manualmente. 
* (Añadido): Tras la consulta antes mencionada de Lunes 25 se ha llegado a  
la conclusión de que el umbral se controla manualmente
 
## Acta 18/12/2019 - Avances de los módulos
**Asistentes:** _Coordinadores_
**Tema:** Avance de los módulos

_Conclusiones:_ 
   * Existen todavía algunas dificultades para empezar a desarrollar los incrementos en algunos equipos, en parte por todavía estar familiarizándonos con la tecnología y la propia aplicación ‘Decide’. Algunos incrementos han comenzado, pero no todos los miembros de los diferentes equipos están ya trabajando en su correspondiente tarea. No existe todavía ningún incremento totalmente funcional. 
 
   * Se concluye con que hay que empezar acelerar el ritmos desde ese punto y terminar los incrementos con un semana antes de la fecha de entrega para disponer de ese colchón por si surgieran problemas con la integración de los diferentes módulos.

## Acta 10/01/2020 - Seguimiento e Integración
**Asistentes:** _Coordinadores_
**Tema:** Seguimiento e Integración

_Conclusiones:_ 
   * Durante la reunión se comenta el estado de las diferentes integraciones: 
      * Censo, Cabina y Votación quedan integradas entre sí. 
      * Postprocesado no puede integrarse por no existir equipo de Mixnet. 
 
   * Comenzamos con la integración de los tres primeros módulos mencionados, integración que resulta satisfactoria. Además se determinan los pasos a seguir en los días previos a la entrega y se establece como se va a realizar la documentación común. Por otro lado, el despliegue de Decide con las integraciones de los diferentes equipos se realizará el 12 de enero en una reunión telemática.