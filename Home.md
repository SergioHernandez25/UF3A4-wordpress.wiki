<H1 align="center"> Proceso de instalación de Wordpress en local </H1>
Lo primero de todo para que funcione la instalación de wordpress en local, es necesario tener los siguientes requisitos (que lo indica en la pagina oficial de wordpress.org/download) también esta instalación se esta realizando en Windows 10 con una arquitectura x64:

> 1. PHP v7.4.13 o superior
> 1. Apache 2.4.46 
> 1. Mysql v5.6 o superior|mariadb vs 10.1 o superior
> 1. Http "certificado".

Y todo esto con la aplicación xampp te lo reúne todo en una aplicación. Seguidamente vamos a la pagina oficial de xampp y descargamos la última versión disponible.

![](https://raw.githubusercontent.com/SergioHernandez25/UF3A4-wordpress/main/Descarga%201.PNG)

Y ahora comenzamos con el proceso de instalación de xampp en este caso la versión 7.4.13: 


![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/Xampp1.PNG?raw=true)

Al haber dado a siguiente nos sale lo siguiente y tenemos que dejar por defecto todas las casillas marcadas como en la siguiente imagen:

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/Xampp2.PNG?raw=true)

Continuamos dándole a siguiente y tenemos que escoger la carpeta de destino donde quieres que se instale el xampp en este caso en la carpeta C:

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/Xampp3.PNG?raw=true)

Me surgió un problema que hay que tener en cuenta y es que te pide que la carpeta tiene que estar completamente vacía:

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/Xampp4.PNG?raw=true)

Una vez acabada la instalación del xampp podemos empezar con la instalación del wordpress en local. Para iniciar la instalación primero tendremos que descargar el wordpress en local y nos iremos a la pagina principal y le daremos en el botón get wordpress:

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress%20descarga.PNG?raw=true)

Luego vamos a la carpeta donde se ha descargado el archivo y lo descomprimimos:

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress1.PNG?raw=true)

A continuación en la aplicación del xampp abrimos el panel de control e iniciamos los dos primeros servicios:

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/xampp%20panel%C3%B1.PNG?raw=true)

Después de eso vamos al navegador y escribimos o localhost o 127.0.0.1 que es la red interna de nuestro ordenador y en esa pagina en la barra seleccionamos el phpMyAdmin.

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress2.PNG?raw=true)

Aquí va un recordatorio en que versión de phpMyAdmin estamos realizando esta instalación:

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress3.PNG?raw=true)

Después de la aclaración y estemos dentro del php en la barra le daremos a la base de datos y creamos una nueva:

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress4.PNG?raw=true)  

Después le ponemos un nombre en este caso wordpress y el idioma seleccionamos el uft8_general_ci que te recomienda en la guía oficial del wordpress.org y la creamos.

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress5.PNG?raw=true)

Después vamos la carpeta donde teníamos descomprimido el wordpress y lo copiamos. 

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress12.PNG?raw=true)

Luego vamos donde tenemos instalado el xampp en este caso esta en el disco:C xampp, abrimos la carpeta y encontraremos el htdocs y dentro de la carpeta pegamos el wordpress.

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress13.PNG?raw=true)

Después de estos pasos ya comienza la instalación del wordpress en local, y para eso en el navegador donde teníamos abierto una pestaña con el localhost, hacemos una nueva y ponemos localhost/wordpress :point_left: aquí se pone el nombre de la carpeta que esta dentro de htdocs y nos saldrá algo parecido a esta pantalla:

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress14.PNG?raw=true)

Le damos a vamos a ello! y nos saldrá la siguiente pantalla en este caso he puesto que el nombre de la base de datos sea wordpress, el usuario maestro el root (este no requiere de contraseña), el proveedor en este caso lo dejamos por defecto es decir locahost nuestra maquina física y como empiece el nombre de las tablas se queda también por defecto:
 
 ![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress15.PNG?raw=true)

Si hemos seguido todos los pasos hasta te tendría que salir un aviso que el que se vera a continuación de que se a realizado correctamente la instalación.

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress16.PNG?raw=true)

A continuación de eso tenemos que realizar como se llamara el domino que tiene que te tener el mismo con la base de datos en este caso Blog_travel para que se puedan enlazar entre si, un usuario que tenga rol de administrador y una contraseña en este caso lo dejaremos en Acc:Admin Pass:Admin y un correo electrónico. 

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress17.PNG?raw=true)

Con este paso final por fin se ha instalado el wordpress en local! Únicamente para poder ir al back_end tendríamos que iniciar sesión en la pagina con el usuario Admin y su contraseña.

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress18.PNG?raw=true) 

Comprobamos que el usuario y la contraseña funciona correctamente.

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress18.PNG?raw=true)

Y nos direccionaría a esta página como se puede ver en la barra donde se ve la url.

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress20.PNG?raw=true)

Como podemos en la base de datos dentro de usuarios el tipo de encriptado que usa wordpress es uno que está bastante cifrado en MD5 basado en 128 bits y uno de sus usos es comprobar que algún archivo haya sido modificado. 

![](https://github.com/SergioHernandez25/UF3A4-wordpress/blob/main/wordpress21.PNG?raw=true)

# Glosario:

### Back end 

Es cuando inicias sesión en un pagina web situado en el apartado de administración y que funcione correctamente. Esta en la url http://localhost/wordpress/wp-admin/index.php

### Front end 

Es la parte acabada de la página web final que ve normalmente el usuario. Esta situado en la siguiente url http://localhost/wordpress

### Base de datos 

Es un conjunto de datos coherente y accesible de uno o más programas, que esto hace que puede ser extraída o actualizada. Y su ruta con el wordpress es http://localhost/phpmyadmin/server_databases.php

### htdocs 

Es la carpeta donde guardamos todos los archivos y sitios que utilizamos el PHP y es lo que hace que funcione correctamente con el xampp. Esta situado en disco C/xampp/htddocs.

### PHP 

Es un código de lenguaje abierto que se utiliza normalmente para el desarrollo web y puede ser incrustado en HTML. Podemos ver mas información en la siguiente url http://localhost/dashboard/phpinfo.php.

### phpMyAdmin 

Es un herramienta escrita en PHP que te ayuda a manejar la administración de MYSQL. Y esta situada en la siguiente url http://localhost/phpmyadmin/.

### Role 

Es un privilegio otorgado que le permites acceder a tu pagina web con diferentes recursos. Y lo puedes modificar ya sea el tuyo que es administrador cuando creas la pagina o cuando añades uno nuevo y esta situado en http://localhost/wordpress/wp-admin/user-new.php en perfil.

### web server 

Es un programa que procesa una aplicación, que realiza conexiones bidireccionales o unidireccionales. 

### Widget
Es una pequeña aplicación, que facilita acceso a funciones que frecuentemente usas. Y en wordpress esta situado en http://localhost/wordpress/wp-admin/plugins.php.
