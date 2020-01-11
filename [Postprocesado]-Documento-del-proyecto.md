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