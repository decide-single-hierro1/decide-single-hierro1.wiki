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

## Entorno de desarrollo.

## Ejercicio propuesta de cambio.
## Conclusiones y trabajo futuro.
Durante el trabajo con la aplicación de Decide pensamos que ha sido una experiencia enriquecedora a nivel de equipo, ya que nos ha ayudado a poner en práctica técnicas para gestionar la configuración del proyecto de todo lo que vemos en las sesiones de prácticas y de teoría además de poner en práctica otras cosas que hemos aprendido en otras asignaturas.

Sin embargo, para aprender a gestionar esta configuración, hemos tenido que usar la aplicación Decide, que usa el framework Django, lo que nos ha supuesto un sobre esfuerzo a la hora de invertir una gran cantidad de tiempo investigando en su uso, desarrollo y el adaptarnos a este entorno, so solo para configurarlo con los requisitos que están un poco desactualizados, sino por cómo se tiene que hacer el despliegue y las distintas integraciones.

También, pensamos que es esta es una asignatura muy útil, ya que en la carrera se nos enseña mayoritariamente a programar, pero se deja un poco de lado esta gestión de la aplicación que tanto se pide en el mercado laboral en los puestos de integración continua, además del hacernos trabajar no solo con nuestro equipo, sino también con los otros equipos, siendo un acercamiento mayor a lo que es el mercado laboral. 

Por otra parte, hemos visto que la carga de trabajo de la asignatura se centra sobre todo al final y que debería estar más repartida en el tiempo.

Por último, también hemos aprendido el manejo y uso de nuevas herramientas que pensamos que nos beneficia enormemente a la hora de realizar otras aplicaciones, ya que nos ahorrará problemas y facilitará la detección de problemas tanto de código, como organizativo.
