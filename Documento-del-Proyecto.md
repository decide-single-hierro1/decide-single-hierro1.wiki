# Documento del proyecto.
## Indicadores del proyecto
<table>
  <thead>
    <tr>
      <th>Miembro del equipo</th>
      <th>Horas</th>
      <th>Commits</th>
      <th>LoC</th>
      <th>Test</th>
      <th>Issues</th>
      <th>Incremento</th>
    </tr>
  </thead>
  <tbody>
  <tr>
      <td>CARNERO VERGEL, MANUEL</td>
      <td>40</td>
      <td>11</td>
      <td>224</td>
      <td>4</td>
      <td>11</td>
      <td>Bot Discord, Responsive</td>
    </tr>
 <tr>
      <td>HIDALGO RODRÍGUEZ, JAVIER</td>
      <td>45</td>
      <td>14</td>
      <td>500</td>
      <td>10</td>
      <td>10</td>
      <td>Pintado de Gráficas, Creación Métodos Api, Integración Continua</td>
    </tr>
 <tr>
      <td>JORDANO DE CASTRO, IGNACIO</td>
      <td>46</td>
      <td>32</td>
      <td>605</td>
      <td>9</td>
      <td>5</td>
      <td>Telegram Bot, Docker</td>
    </tr>
 <tr>
      <td>MADROÑAL RODRÍGUEZ, FERNANDO</td>
      <td>41</td>
      <td>18</td>
      <td>272</td>
      <td>9</td>
      <td>14</td>
      <td>Tabla Votaciones, Paginación</td>
    </tr>
 <tr>
      <td>RODRÍGUEZ FLORES, IGNACIO JOSÉ</td>
      <td>46</td>
      <td>14</td>
      <td>520</td>
      <td>10</td>
      <td>9</td>
      <td>Pintado de Gráficas, Creación Métodos Api, Integración Continua</td>
    </tr>
 <tr>
      <td>TOKOS MATAS ALBERTO ANTONIO</td>
      <td>40</td>
      <td>20</td>
      <td>172</td>
      <td>5</td>
      <td>6</td>
      <td>Telegram Bot</td>
    </tr>
  </tbody>
</table>

## Integración con otros equipos
Nuestro equipo no se va a integrar con otros equipos siendo un trabajo único nuestro (single).

# Resumen ejecutivo.
La finalidad de este proyecto es la mejora e incrementación de las funcionalidades de la plataforma de votos electrónica Decide.
Dentro de los distintos módulos que ofrece Decide (autenticación, censo, votación, cabina de votación, almacenamiento de votos, recuento/MixNet, Post-procesado, visualización de resultados), nuestro equipo se ha focalizado en la mejora e inclusión de nuevas funcionalidades del módulo de visualización.

El procedimiento de visualización de los datos de las votaciones consiste en mostrar la información en tiempo real de estas detalladamente incluyendo gráficos. Nos hemos organizado de tal forma en la que proponemos una primera visualización que muestra un listado general de votaciones y varias gráficas con información relevante sobre estas, y otra propuesta en la que se expone, de forma más detallada, la información de una votación en concreto. Teniendo en cuenta estas dos propuestas la estructura a seguir durante el desarrollo del trabajo ha sido la siguiente:

Una página que muestra un listado paginado de todas las votaciones creadas con sus respectivos identificadores, nombres, fecha de inicio y fin. Tanto el identificador como el nombre son enlaces a la votación en cuestión. En la parte superior de esta lista podemos observar un número que nos indica el total de votaciones realizadas.  Junto con esto, observamos dos gráficas que muestran el número de votaciones según estado (sin empezar, empezadas, finalizadas, cerradas) y el porcentaje de cada votación por estado, respectivamente.

La segunda página muestra en detalle más información de una votación seleccionada. Se dispone de una gráfica que muestra el recuento de votos, así como las abstenciones de la votación.

Además de esto, hemos implementado un bot en telegram y en discord, de modo que podemos visualizar los resultados de las votaciones por medio de comandos, así como las gráficas que mostramos en la aplicación. El funcionamiento del bot de telegram se basa en un sistema de comandos por el cual podemos tanto consultar los datos y resultados de todas las votaciones como los de una sola votación, así como suscribirnos a una votación para que se nos muestre el resultado de la misma a la hora de finalizar.

En cuanto al bot de discord, podemos obtener los resultados de una votación indicando el ID de la misma, así como datos sobre las votaciones finalizadas o empezadas. Esta funcionalidad no ha sido mergeada a la rama master, debido a que el proyecto no consigue construirse si lo hacemos. Esto es debido a que para que el proyecto se inicie debe estar iniciado el bot. Por lo tanto, esta funcionalidad está implementada en una rama dedicada a ella.

Ambos bots reutilizan los métodos de métricas creados para la implementación del dashboard general y del pintado de gráficas en el software de Decide. Los resultados de estos métodos son enviados a los bots por medio de APIs.

Cada integrante del grupo se ha focalizado más en una parte distinta, para repartir equitativamente las labores del proyecto. 

La tecnología utilizada principalmente para este desarrollo fue VueJs, un framework open source de Javascript con el cual hemos logrado desarrollar la interfaz de usuario a satisfacer.


## Descripción del sistema.

### Resumen de cambios implementados
El proyecto ha resultado en la ampliación de las funcionalidades del Módulo de Visualización. El subsistema en cuestión es el encargado de obtener los datos obtenidos tras el post procesado y representarlos de una manera gráfica y entendible, generando gráficas y tablas. 
En su estado previo, el Módulo de Visualización se limitaba a proveer una visualización estática de los datos brutos de una votación concreta. Los cambios implementados durante el proyecto han consistido por una parte en la ampliación de las funciones y opciones de visualización en el Módulo de Visualización, y por otra parte en la creación de subsistemas adicionales que permitan la difusión de los datos y visualizaciones generados.

En concreto: 
* El Módulo de Visualización ahora permite la generación de gráficos y métricas conteniendo información general acerca de todas las votaciones, y la generación de gráficos y métricas conteniendo información sobre votaciones concretas. 
* Adicionalmente, mediante un bot de Telegram se permite el acceso a estos gráficos y métricas por medio de comandos, y la subscripción para la recepción de actualizaciones de los resultados de votaciones. 
* Se ha implementado un bot de Discord no integrado en master, pero funcional, que permite la obtención por medio de comandos de métricas sobre las votaciones. 
* Por último, el sistema implementado es desplegable a través de Docker.

### Descripción funcional

* Visualizer: Calcular métricas de las votaciones, obtener gráficos de las votaciones, implementación de vistas mostrando el total de votaciones y su estado y mostrar la paginación de los votos totales. 
* Telegram Bot: Integración de decide con telegram. Los comandos del bot permiten mostrar los datos de las votaciones o listar el total de votaciones en formato texto o mediante imagen, además de suscribirse y cancelar suscripción para ser o no notificado sobre una votación creada en el momento en el que finalice.
* Discord Bot: Integración de decide con discord. Los comandos del bot permiten ver a través de la plataforma qué votaciones han sido empezadas y los resultados de una votación. Este módulo no está integrado con las otras funcionalidades puesto que no se ha encontrado forma de lanzar el bot fuera del entorno local.

### Descripción arquitectónica

* Visualizer: Los archivos modificados son ‘metrics.py’, ‘plots.py’, ‘urls.py’ y ‘views.py’. Desde metrics calcula las métricas de las votaciones, que son requeridas para implementar los gráficos a través de plots. Al hacer una petición, el archivo urls redirige a la vista requerida definida en el views. En el views, además, se le pasan los datos calculados por el plots y los manda sobre la plantilla html necesaria. Debido a los cambios en el urls para poder mostrar los datos generales, se han añadido archivos html al templates y se han modificado los existentes. En concreto, existen los templates ‘visualizer.html’, ‘all.html’ y ‘question/visualizer.html’
* Telegram Bot: Se ha añadido el módulo telegram bot para la integración con la red social. En el documento telegrambot.py se definen los handlers usados para añadir los comandos reconocidos por el bot. Este documento requiere de los archivos metrics.py y plots.py del módulo de visualizer para mostrar los datos haciendo llamadas al bot mediante los comandos definidos. Además de esto, para el registro de suscripciones o su cancelación, es necesario modificar el ‘models.py’ del módulo para añadir una clase que relacione el id del chat de usuario desde donde se ha hecho la llamada al bot así como el id de la votación a la cual se acaba de suscribir.
* Discord Bot: Se ha añadido el módulo bot para la integración con la plataforma. En dicho módulo, se define la implementación en el archivo bot.py, desde el cual se conecta a discord al ejecutarse y manda peticiones asíncronas a la vista requerida para cargarla sobre el canal de discord desde el cual se haya hecho la petición.

### Relación con otros subsistemas

Las métricas sobre las  votaciones generadas en el Módulo de Visualización, son accesibles desde otros módulos mediante la importación de metrics.py, o mediante el uso de peticiones http a la API creada en /visualizer, que da acceso a las funciones de metrics.py. Puesto que la generación de gráficos en la vista de visualizer se realiza mediante javascript, se precisa de la funcionalidad de plots.py para la generación de gráficos en otros módulos. 

En Telegram Bot se integran los cambios de Visualizer al darse acceso a las métricas de metrics.py y los gráficos de plots.py mediante la implementación de Command Handlers. Estos permiten al usuario obtener mediante comandos resultados análogos a las funciones de ambos módulos, en un formato legible.
De forma similar, en Discord Bot se integra parte de la información generada en Visualizer, en este caso accedida a través de peticiones http a la API en visualizer.

## Visión global del proceso de desarrollo.
Para gestionar la organización del trabajo, hemos decidido hacerlo de forma conjunta mediante reuniones, ya sean presenciales o telemáticas. Por lo que el liderazgo y la organización recae sobre todos los miembros del grupo.

En estas reuniones hemos decidido cuáles iban a ser los incrementos, definido las issues, y repartido el trabajo. Además de trabajar en conjunto buscando soluciones para problemas comunes.

En cuanto a la herramienta utilizadas durante el desarrollo de este proyecto, hemos utilizado:

GitActions: con GitActions realizamos la integración continua, que se lanzaba cada vez que se hacía una pull request a master. Esta nos permite lanzar la aplicación, migrar la base de datos, ejecutar los test, así como generar el informe de Codacy y lanzar un mensaje de aviso en nuestro servidor de discord.
Codacy: Nos permite valorar la calidad de nuestro código fuente, dándonos un informe el cual hemos utilizado para llevar a cabo un análisis continuo del código y del estado de las pruebas,que previamente habíamos vinculado a nuestro repositorio de GitHub y el cual analiza cada una de las ramas cada vez que se realice un pull-request. 

Discord: Ha sido nuestra principal vía de comunicación, donde realizamos las reuniones telemáticas. También lo hemos integrado en nuestra integración continua, avisando cuando se completaba, con un mensaje en nuestro servidor. Además lo hemos integrado con nuestro repositorio para que también avise de los commit, estando así todos bien informados de cómo estamos, y qué trabajo se está haciendo.

Para el seguimiento de las horas invertidas en el trabajo individual de cada miembro de nuestro equipo, así como para contabilizar las horas destinadas al proyecto en general y en las reuniones que tuvieran lugar, hemos utilizado la herramienta Clockify, que funciona como un contador de tiempo en el que podemos tener una visión global e individual del tiempo invertido por cada miembro así como las tareas que han llevado más horas de trabajo, para valorar su dificultad, estimación.

En cuanto a la gestión de todo el proyecto y para llevar a cabo una buena organización de nuestro equipo, ha sido esencial mantener una buena comunicación, para ello hemos utilizado principalmente el servidor de comunicación de Discord, y un grupo en la aplicación de Whatsapp. En Whatsapp concertamos las reuniones, así como exponemos dudas de resolución rápida. Y en Discord realizamos las reuniones telemáticas, cuando era necesario, así como trabajar en conjunto para la resolución de problemas o en el trabajo de una nueva funcionalidad o un nuevo incremento.

El servidor de Discord estaba compuesto por un canal de texto, por el que pasar documentación, enlaces, etc. Además, de unos canales de voz, uno general para las reuniones grupales, y otros para las parejas de desarrollo puedan trabajar en conjunto telemáticamente.En esta plataforma de Discord, realizamos distintos reuniones de tipo:

Reuniones de planificación: en las cuales organizamos las tareas a realizar,y el reparto de las mismas a cada miembro del equipo o por parejas. Este tipo de reuniones solíamos realizarlas con una periodicidad de cada 15 días o coincidía al empiece de cada de planificación por cada sprint/milestone.

Reuniones de seguimiento: en estas reuniones se comenta el trabajo realizado por cada miembro actualmente , lo que queda por realizar, y las dificultades encontradas. Además aprovechamos este tipo de reuniones para la revisión de las tareas pendientes o simplemente para ver conocer en todo momento la evolución del proyecto o resolver cualquier tipo de incidencias de estas reuniones entre todos los miembros del equipo. Así como resolución de dudas y dificultades. Normalmente veníamos haciendo unas reuniones de este tipo una vez cada 3 o 4 días para llevar un seguimiento adecuado de los avances realizados por los miembros del grupo.Dichas reuniones nos llevaban a más de 1h y es por ello que las realizamos en fines de semana dado que el 50% de los miembros del equipo, se encuentra actualmente trabajando.

Reuniones de revisión: Antes y después de cada entrega o milestone, el equipo de desarrollo se encarga de revisar el trabajo realizado y se lleva a cabo una sesión de retrospectiva, en la cual se van comentando los aspectos positivos y mejorables del mismo.

Para trabajar en conjunto sobre documentación, formularios, actas o entregas utilizamos la herramienta de Google Drive, con una carpeta compartida entre todos los miembros del equipo de desarrollo. Ya que esta plataforma permite modificar de forma síncrona el mismo archivo a todos los miembros del equipo, siendo muy fácil el trabajo equipo y aumentando así la productividad del equipo y evitando posibles errores y solapamientos con las distintas versiones que tengan los documentos.

Para la organización de nuestro código, seguimos el flujo de trabajo Gitflow. Dicho sistema nos permite gestionar el código de manera cómoda y sencilla, y mantener un amplio historial de cambios para conocer así el trabajo realizado por cada uno de los distintos miembros del grupo. 

Gitflow alberga una serie de pasos para la gestión del código. Dichos son:

* Primero se creará una issue o incidencia para cualquier tipo de funcionalidad que añadir, error que corregir o cambios en algún módulo del proyecto. Dicha incidencia tendrá un esquema concreto, donde vendrán definidos elementos importantes a la hora de crearla como el nombre o identificador, el creador, el asignado, la fecha de creación, el tipo o el impacto. Para más información sobre las incidencias revisar el apartado de Gestión de Incidencias en la Wiki.

* Posteriormente, se creará una rama en Github. Dicha rama albergará los cambios de dicha funcionalidad. Ésta rama tendrá como nombre el ID y el nombre de la incidencia asociada. Cada una de estas ramas deben ser atómicas y tener la menor carga necesaria para poder cumplir el objetivo de dicha incidencia. Habrá una rama superior donde no se podrá añadir código de forma directa, ya que será el elemento sobre el que crearemos las versiones de despliegue. Su nombre será Para más información revisar el apartado de la Wiki sobre Gestión del Código.

* Cada una de estas ramas se actualizarán mediante commits atómicos que contendrán el código ya funcional en el entorno local del desarrollador. Cada uno de estos commits seguirán un patrón compuesto, que consiste en una palabra reservada que indica el tipo de información que busca actualizar la rama, y una pequeña descripción que indicará con un poco más de información qué se está añadiendo. Para más información ver el apartado de la Wiki sobre Gestión del Código. 

* Una vez actualizada la rama con toda la información necesaria para implementar la funcionalidad descrita por la incidencia, se procederá a realizar una pull request. Con esto lo que buscamos es actualizar la rama master. Para ello, enviamos una solicitud donde describimos el cambio que queremos realizar a la rama, y si genera algún conflicto, lo solventamos. Debemos asignar como mínimo a un miembro del grupo que no sea quien haya hecho los cambios, y dicho compañero deberá revisar los cambios.

* Antes de que dicho compañero pueda añadir los cambios a la rama principal, deberán completarse dos eventos. Primero se deberá comprobar que el código con dichos cambios es capaz de realizar un build. Esto implica que el código es capaz de seguir el workflow asignado para comprobar que funciona correctamente y ninguna de las funcionalidades relevantes falla. Tras esto, habrá que revisar los errores de estilo de los que nos informará Codacy. Si bien muchos de ellos no perjudicarán al proyecto ni a ninguna funcionalidad por extensión, es una buena práctica intentar eliminar tantos errores como se pueda.

* Finalmente, el desarrollador encargado de la pull request, tras comprobar que ambos eventos finalizan satisfactoriamente, añadirá los cambios a la rama master, y cerrará la rama encargada de dichos cambios. 
Por último, el encargado de la incidencia cerrará esta, indicando el resultado y la fecha de finalización. 
Este sistema será utilizado para todas las incidencias del proyecto, hasta finalizarlo.
En caso de que la incidencia sea de tipo external o de documentación. El proceso será mucho más sencillo.
Se creará la incidencia cuya finalidad será añadir información a la Wiki, crear actas o documentar cualquier proceso. Esta incidencia llevará la misma estructura que una incidencia normal. Para más información revisar la Gestión de Incidencias de la Wiki.

La persona asignada usará toda la información de la que disponga para documentar aquello que indique la incidencia. En caso de tener dudas, creará una reunión, bien oficial o extraoficial, con el resto del equipo donde en conjunto discutirán aquellos elementos necesarios para completar la información. 
Una vez acabada, este desarrollador pedirá que otro miembro del equipo revise la documentación dada y, si está conforme, se añadirá a la Wiki y se cerrará la incidencia.

Este proceso se repetirá para todas las tareas de documentación.

En caso de un problema, error o conflicto importante que afecte al código del proyecto, o la capacidad de implementar funcionalidades específicas, se establecerá una reunión oficial o extraoficial donde se discutirán las razones de dicho error o problema y se buscarán soluciones. En caso de que no se encuentren soluciones a dicho error, el equipo podrá decidir si cerrar dicha incidencia por fallo o incluso apartar dicha funcionalidad de la rama principal, a pesar de que esta funcione parcialmente y solo genere conflicto con algún evento de la rama principal. 


## Entorno de desarrollo.

Para conseguir y llevar a cabo el proyecto, todos los miembros tuvieron varias alternativas, pero se decidió por unanimidad utilizar Visual Studio Code, en concreto la versión 1.61.2 en los equipos. El despliegue como tal ha sido gestionado de varias formas, ya que uno de los integrantes ha usado MacOS 12.1, cuatro de los integrantes han usado Ubuntu, con la versión 20.04.3 LTS ambos tienen incorporados gestión por SSH en los terminales y un integrante ha usado Debian 9.

Para desplegar la aplicación deberemos tener instalado Ubuntu o MacOS en el caso de tenerlo y se deben cumplir una serie de requisitos y pasos para que funcione de forma correcta, o en el caso de ser necesario una máquina virtual donde ejecutar Ubuntu.
Hemos utilizado Visual Studio Code para la implementación de las funcionalidades y el desarrollo del proyecto. Debemos tener instalado Docker para que se ejecute Decide.

Visual Studio Code: https://code.visualstudio.com/ Ubuntu: https://ubuntu.com/download VirtualBox: https://www.virtualbox.org/ Docker: https://www.docker.com/

Cómo Comenzar: 1- Hacemos un git clone desde la terminal a git clone https://github.com/decide-single-hierro1/decide-single-hierro1.git 2- Desde la terminal entramos al directorio creado, entramos a la carpeta decide y una vez allí nos metemos en la carpeta docker. 3- Ejecutamos el siguiente comando: docker compose up. Esperamos a que se complete el proceso. 4- Para crear por primera vez un usuario admin en la terminal estando en la carpeta de decide ejecutamos el siguiente comando: docker exec -it $(docker ps -q -f name=decide_web) /bin/sh y luego en ejecutamos en /app/decide # ./manage.py createsuperuser. Nos pedira una serie de datos, teniendo que introducir como usuario: admin y contraseña pondremos complexpassword, adicional a esto también nos pedirá que se introduzca un correo electrónico. Una vez realizados los siguientes procesos deberemos hacer un exit en la consola. Este apartado solo se tendrá que realizar la primera vez que se realice el despliegue, no siendo necesario para futuros despliegues en la misma máquina.

Con ello ya habríamos realizado el despliegue de decide corriendo en docker, estando la aplicación lista para su uso y desplegado, siendo accesible desde la dirección http://localhost:8000/admin . Ahí, podremos entrar con el usuario creado anteriormente (Usuario: admin, Contraseña:complexpassword) o con otro usuario que hayamos creado.

Por otro lado, la aplicación como hemos dicho la desplegamos únicamente con Docker, que automatiza el despliegue de aplicaciones dentro de los contenedores de software. Aprendimos a desplegar la aplicación con Docker en la práctica 4 (Despliegue de aplicaciones: Contenedores). Para poder hacerlo podemos instalarlo directamente desde la web de docker indicada anteriormente, pero si queremos realizarlo desde la terminal, previamente deberemos realizar su instalación siguiendo los siguientes pasos: 1- Desinstalamos las versiones antiguas: sudo apt-get remove docker docker-engine docker.io containerd runc 2- Hacemos sudo apt-get update 3- Instalamos las dependencias: sudo apt-get install

apt-transport-https

ca-certificates

curl

gnupg-agent

software-properties-common 
4- Nos instalamos la llave: curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - 

5- Añadimos el repositorio: sudo add-apt-repository

"deb [arch=amd64] https://download.docker.com/linux/ubuntu

$(lsb_release -cs)

stable" 
6- Realizamos un sudo apt-get update

7- Instalamos Docker: sudo apt-get install docker-ce docker-ce-cli containerd.io 

8- Instalamos Docker-compose con : sudo apt-get install docker-compose 

9-A continuación añadimos el usuario a docker: sudo usermod -aG docker $USER

## Ejercicio propuesta de cambio.
### Seguimiento de archivos
Se hará un seguimiento de todos los archivos con la excepción de logs, archivos del entorno local y archivos de configuración local.

### Usage model
Se empleará el flujo de trabajo de **GitHub flow**.
* Se emplearán ramas para trabajar de forma aislada en la implementación de _issues_ y el desarrollo de nuevas funcionalidades. 
* La versión en _master_ se mantendrá ejecutable en todo momento.
* Una vez finalizado el desarrollo en una rama (y garantizada su estabilidad): 
    1. Se actualizará con el contenido de _master_. 
    2. Se resolverán los conflictos ocasionados en la rama. 
    3. Se hará un _merge_ con _master_.
    4. Una vez  integranda la _feature_ con la rama principal, se cerrará la rama.

### Nomenclatura de ramas
Los nombres de las ramas se adherirán al siguiente formato: `<issue id>-<descriptive-name>`

### Política de commits
Se harán commits atómicos, que permitan un historial de commits claro, legible y manejable. Cada commit deberá contener un único cambio autocontenido.

El template de commits se define en el archivo `.gitmessage`. Puede configurarlo como el template predeterminado con el siguiente comando: `git config --global commit.template ./.gitmessage`

Los commits seguirán el siguiente formato:
```
<type>: <subject> (50 char limit)

<body> (not mandatory, 72 char limit)

<commit co-authors> (if exists)
```
Valores permitidos para `<type>`:
* `feat` (nueva funcionalidad)
* `fix` (bug fix)
* `docs` (cambios en la documentación)
* `style` (cambios de formato, sin cambios funcionales)
* `refactor`
* `test` (añadir nuevos tests, sin cambios funcionales)
* `chore` (cambios de configuración, etc.)  

`<subject>` deberá estar escrito en imperativo y comenzar con mayúscula.
## Conclusiones y trabajo futuro.
Durante el trabajo con la aplicación de Decide pensamos que ha sido una experiencia enriquecedora a nivel de equipo, ya que nos ha ayudado a poner en práctica técnicas para gestionar la configuración del proyecto de todo lo que vemos en las sesiones de prácticas y de teoría además de poner en práctica otras cosas que hemos aprendido en otras asignaturas.

Sin embargo, para aprender a gestionar esta configuración, hemos tenido que usar la aplicación Decide, que usa el framework Django, lo que nos ha supuesto un sobre esfuerzo a la hora de invertir una gran cantidad de tiempo investigando en su uso, desarrollo y el adaptarnos a este entorno, so solo para configurarlo con los requisitos que están un poco desactualizados, sino por cómo se tiene que hacer el despliegue y las distintas integraciones.

También, pensamos que es esta es una asignatura muy útil, ya que en la carrera se nos enseña mayoritariamente a programar, pero se deja un poco de lado esta gestión de la aplicación que tanto se pide en el mercado laboral en los puestos de integración continua, además del hacernos trabajar no solo con nuestro equipo, sino también con los otros equipos, siendo un acercamiento mayor a lo que es el mercado laboral. 

Por otra parte, hemos visto que la carga de trabajo de la asignatura se centra sobre todo al final y que debería estar más repartida en el tiempo.

Por último, también hemos aprendido el manejo y uso de nuevas herramientas que pensamos que nos beneficia enormemente a la hora de realizar otras aplicaciones, ya que nos ahorrará problemas y facilitará la detección de problemas tanto de código, como organizativo.
