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

