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
