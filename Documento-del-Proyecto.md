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


## Entorno de desarrollo.

## Ejercicio propuesta de cambio.
## Conclusiones y trabajo futuro.
Durante el trabajo con la aplicación de Decide pensamos que ha sido una experiencia enriquecedora a nivel de equipo, ya que nos ha ayudado a poner en práctica técnicas para gestionar la configuración del proyecto de todo lo que vemos en las sesiones de prácticas y de teoría además de poner en práctica otras cosas que hemos aprendido en otras asignaturas.

Sin embargo, para aprender a gestionar esta configuración, hemos tenido que usar la aplicación Decide, que usa el framework Django, lo que nos ha supuesto un sobre esfuerzo a la hora de invertir una gran cantidad de tiempo investigando en su uso, desarrollo y el adaptarnos a este entorno, so solo para configurarlo con los requisitos que están un poco desactualizados, sino por cómo se tiene que hacer el despliegue y las distintas integraciones.

También, pensamos que es esta es una asignatura muy útil, ya que en la carrera se nos enseña mayoritariamente a programar, pero se deja un poco de lado esta gestión de la aplicación que tanto se pide en el mercado laboral en los puestos de integración continua, además del hacernos trabajar no solo con nuestro equipo, sino también con los otros equipos, siendo un acercamiento mayor a lo que es el mercado laboral. 

Por otra parte, hemos visto que la carga de trabajo de la asignatura se centra sobre todo al final y que debería estar más repartida en el tiempo.

Por último, también hemos aprendido el manejo y uso de nuevas herramientas que pensamos que nos beneficia enormemente a la hora de realizar otras aplicaciones, ya que nos ahorrará problemas y facilitará la detección de problemas tanto de código, como organizativo.
