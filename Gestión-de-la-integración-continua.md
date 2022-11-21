El desarrollo de la integración continua se realiza en el fichero django.yml, ubicado en la carpeta .github/workflows.
En este fichero, se define el nombre de la aplicación, cuándo se realiza la acción de integración continua (en este caso, cuando se haga un push al repositorio), y los jobs a realizar.
El job de build indica la imagen de postgres que utiliza la aplicación, así como el usuario, contraseña, nombre de la base de datos y puerto.
Tras esto, realizamos los distintos steps necesarios para que el proyecto funcione correctamente, corremos los tests y realizamos el coverage con Codacy.