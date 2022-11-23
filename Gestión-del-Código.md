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

El template de commits se define en el archivo `.gitmessage`. Puede configurarlo como el template predeterminado con el siguiente comando: n`git config --global commit.template ./.gitmessage`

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