## Instalación Tomcat:
Seguir el tutorial de esta página: https://webxico.blogspot.com.es/2013/05/instalancion-y-configuracion-manual-de.html
Preferiblemente descargar la versión apache-tomcat-7.0.65, con la cual se ha probado el servidor.
Siguiendo este tutorial, la varible %CATALINA_HOME% mencionada posteriormente es la ruta donde está instalado nuestro tomcat.

## Lanzar Tomcat con el war:
copiar el war del servidor (ROOT.war) generado en la carpeta /webapps mediante gradle build o gradle war y copiarlo a la carpeta %CATALINA_HOME%\webapps, también accesible mediante la ruta donde ha sido instalado tomcat, en la carpeta webapps
Lanzar el servidor Tomcat (%CATALINA_HOME%\bin\startup.bat) por defecto y acceder mediante la url localhost:puerto/Servidor (por defecto el puerto es 8080 y /Servidor es el nombre del war, modificable en %CATALINA_HOME%\conf\server.xml).

## Lanzar Tomcat con eclipse:
Ejecutar gradle eclipse para crear los ficheros para el workspace.
Importarlo o crear un nuevo proyecto (preferiblemente en la opción web, dynamic web project) dándole de nombre Servidor y eligiendo la ruta donde está clonado. Importar las librerías mediante properties, java build path add jars que están en la carpeta WebContent, WEB_INF, lib y junit4 mediante add library, junit.
Una vez que compila correctamente, ejecutar run as (preferiblemente en una página html), run on server y crear un nuevo servidor, seleccionando nuestra versión de tomcat y la ruta donde está instalado. En la pestaña server se lanzará el servidor y se abrirá una pestaña del navegador en eclipse donde podremos trabajar.
