El procedimiento de gestión de incidencias permite recoger información sobre una petición de nueva funcionalidad, para resolver un fallo o cualquier tarea.

## Para crear una incidencia:
Para crear una incidencia se deberá cumplimentar el documento asociado. En dicho documento habrá que poner en un primer momento un **identificador** de la incidencia, la **fecha de creación**, el **tipo**, el **creador** y el **impacto**. Además de esto, habrá que añadir una **descripción** de la incidencia y, si fuera necesario, una **asignación**. Cada uno de los campos a rellenar tendrán como parámetros:

### Identificador:
Un nombre que permita identificar la secuencia, seguido en caso de que sea necesario de el ID y el _milestone_ donde afecte dicha incidencia.

### Fecha de creación:
Fecha en la que se crea dicha incidencia.

### Tipo:
Identificador que permite conocer si dicha incidencia de debe a una nueva funcionalidad (**feature**), un error a solventar (**bug**) o es un agente externo (**external**). Una breve descripción de cada uno:

-**Feature**: implica una nueva funcionalidad. Dicha funcionalidad debe ser revisada en una reunión oficial dejando en el acta de dicha reunión la resolución que ha dado el equipo sobre si se procederá o no implementarla y a quien asignarla. En caso de que  o haber tiempo suficiente para tratarla en una reunión oficial, se hablará en una extraoficial. 
En la descripción de dicha incidencia, se explicará cuál es la nueva funcionalidad, el motivo, los cambios a realizar y el módulo que afecta.

-**Bug**: implica un error en el código. Estos errores deberán ser solucionados de inmediato, por lo que se tratarán de forma extraoficial y se asignarán con rapidez a cualquier miembro del grupo disponible. 
En la descripción de dicho bug, se hará una descripción del error, como reproducirlo, el comportamiento esperado, el entorno y cualquier información adicional necesaria.

-**External**: implica un problema externo a nuestro código o documentación. Al depender de sistemas externos, estos pueden no funcionar de la forma adecuada, por lo que el equipo buscará una solución a dichos problemas. Se discutirán en la reuniones oficiales y, en caso de que sean críticos, en extraoficiales, dejando constancia de la resolución por parte del equipo en el acta de la reunión. 


La prioridad de las incidencias será: **external**, **bug**, **feature**; siempre teniendo en cuenta el **impacto** de dicha incidencia.

Además, otros tipos de incidencias de caracter secundario son:

-**Documentation**: implica editar o añadir documentación sobre el proyecto. El objetivo de la documentación es facilitar el uso del proyecto explicando las funcionalidades o facilitar la implementación de la funcionalidad en cuestión.

-**Duplicate**: implica que ya existe una incidencia similar a la que se ha creado. La etiquetada por tanto, no será contemplada.

-**Enhancement**: implica una funcionalidad recién creada candidata a desarrollarse. Tras aprobarse, deberá ser cambiada a **Feature**.

-**Good first issue**: implica una incidencia sencilla para empezar a trabajar.

-**Help wanted**: implica una incidencia que requiere un numero mayor de recursos. Se debe indicar a los miembros del equipo que se requieran para resolver la incidencia.

-**Invalid**: implica una incidencia descartada porque incumple los criterios de creación de incidencias.

-**Question**: implica falta de conocimiento sobre la incidencia. Se debe de indicar junto a la incidencia las preguntas y dudas sobre las áreas de conocimiento de las cuales se requieren.

-**Wontfix**: implica una incidencia que se va a ignorar.

### Creador: 
Persona que crea la incidencia.

### Impacto: 
Implica la relevancia de dicha incidencia: La clasificación será:

-**Critical**: incidencias de máxima prioridad. El equipo intentará solventarlas lo antes posible.

-**Medium**: incidencias de medio impacto, deberán resolverse después de cualquier elemento de impacto crítico.

-**Low**: incidencias de bajo impacto, en caso de no afectar de forma importante al trabajo podrán ignorarse. Se solucionarán las últimas.

### Descripción: 
Resumen de dicha incidencia. En caso de que sea una **feature ** deberán incluir además cual es la nueva funcionalidad, el motivo, los cambios a realizar y el módulo que afecta. En caso de **bug** incluirá como reproducirlo, el comportamiento esperado, el entorno y cualquier información adicional necesaria. En caso de **external** se incluirá toda la información importante.

### Asignación: 
Persona que deberá solventar la incidencia. El equipo discutirá quien debe de ser asignado.


## Para cerrar una incidencia:
Para cerrar una incidencia ya creada habrá que cumplimentar el documento con los campos **fecha de cierre** y **resolución**. Una vez hecho esto se notificará al equipo y este validará la solución dada. En caso de que quede conforme, será archivada y los cambios añadidos al trabajo conjunto. Una descripción de dichos campos:

### Fecha de cierre:
Fecha en la que se archiva la incidencia, estando esta ya revisada por el grupo y siendo este conforme,

### Resolución:
Solución propuesta por la persona asignada. Esta solución puede ser desde la creación de cambios en el proyecto hasta la decisión de no modificar nada, ya sea por falta de tiempo o herramientas para ello. Toda resolución deberá ser revisada por el equipo antes de ser archivada.