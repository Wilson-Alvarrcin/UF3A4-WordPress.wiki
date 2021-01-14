# Documentación de la instalación 
Para poder iniciar la instalación de este, necesitaremos revisar los requisitos necesarios para poder instalar el Wordpress en local.
Como se puede ver en la Imagen, estos son los requisitos del Wordpress para poder realizar la instalación.

(*Imagen*) 

Al tener que cumplir los requisitos del Wordpress para poder realizar la instalación, necesitaremos instalar un programa llamado XAMPP.
Este nos ayudara a cumplir todos los requisitos que nos solicita Wordpress y así podremos iniciar la instalación.


Para poder Descargar tendremos que acceder a su pagina web oficial.

Aquí el [Link](https://www.apachefriends.org/es/index.html)

![Página web XAMPP](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/Pagina%20web.PNG?raw=true)

Una vez estamos en la pagina web podremos escoger la descarga de este con su sistema operativo correspondiente a nuestro ordenador.
Escojo la versión de Windows 10 en mi caso, lo descargo y procedo a instalar lo.

Apenas comenzar con la instalación me surge el siguiente recuadro:

![Recuadro de aviso](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/instalacion%20XAMPP%201.PNG?raw=true)

Le doy a ok y sigo con la instalación.

![Inicio Instalación](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/instalacion%20XAMPP%202.PNG)

Esta es una de las pestañas que nos salen al comenzar la instalación
podemos darle a siguiente y continuamos con la siguiente pestaña.

Una vez iniciada la instalación podemos observar la selección de componentes o características que quiere que instalemos para que nos brinde los servicios necesarios para poder Instalar el WordPress

![Componentes](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/instalacion%20XAMPP%203.PNG)

Las casillas se han marcado por defecto, es decir, que yo no he tocado nada en dicha selección. Como están marcadas todas le doy a siguiente

![Lugar de instalación](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/instalacion%20XAMPP%204.PNG)

Como podemos ver en el titulo de la pestaña indicaremos donde queremos que se instale el XAMPP

Una vez escogido el fichero de instalación debemos de escoger el leguaje de la aplicación

![lenguaje](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/instalacion%20XAMPP%205.PNG)

Después nos dirigen a otra casilla que no es muy relevante

![Informacion de las posibilidades de xampp](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/instalacion%20XAMPP%206.PNG)

Una vez vayas a la siguiente pestaña la instalación comenzara

![Instalando](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/instalacion%20XAMPP%207.PNG)

Dejamos a que termine la instalación

![instalando..](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/instalacion%20XAMPP%208.PNG)

Una vez termine la instalación nos aparecerá la siguiente ventana

![Aviso Firewall](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/instalacion%20XAMPP%209.PNG)

Le permitimos acceso y continuamos. Seguido de dicha ventana nos otra ventana mas relacionada con la instalación del XAMPP que nos dará la opción de abrir el panel de control una vez terminada la instalación.
Por mi parte marce dicha casilla y después le di a finalizar

![Instalación Completa ](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/instalacion%20XAMPP%2010.PNG)

Una vez se cierre la instalación nos saldrá el panel de control de esta aplicación que es la siguiente imagen

![Panel Control Xampp](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/instalacion%20XAMPP%2011.PNG)

Una vez instalado este programa podemos Empezar la instalación del WordPress en local

Para poder observar si la instalación del Xampp ha sido correcta. Para verificar esto deberemos de iniciar los 3 primeros servicios como se puede ver en la siguiente imagen.

![Xampp Control Panel](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/Pagina%20web%201%20.PNG)

Una vez iniciado estos servicios nos dirigimos al navegador (Chrome, Firefox, etc.) insertamos la siguiente dirección "localhost."
si hemos relazado la instalación correctamente nos saldrá la siguiente pagina

![xampp inicio ](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/Pagina%20web%202.PNG)

Esta es la pagina local de nuestra pagina web. Para poder ver detalles mas técnicos o configuración de la misma, debes dirigirte a la opción que esta situada en la parte superior de la izquierda. Con la opción llamada "_phpMyAdmin_"

Una vez realizado esta instalación procederemos a comenzar con la instalación del WordPress en local.
Para comenzar nos dirigimos a  descargar el WordPress en local desde su pagina web.

![wordpress  pagina  web](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/Descarga%20online.PNG)

El  archivo  que nos descarga es una carpeta comprimida.

![descarga zip](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/Descarga%20online%20%201.PNG)

Una vez descargado nos dirigimos dentro  de la carpeta de Xampp (donde esta instalado) siendo nuestra  ruta final 
C:\\xampp\htdocs 

Una vez alli  procederemos a Crear una carpeta con el nombre que le queremos dar a nuestro proyecto. en mi caso Wordpress

![pegnado  la carpeta ](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/4.PNG)

Una vez hecho esto,  nos dirigimos al navegador en localhost,  A phpmyadmin para ser mas concretos,  una vez dentro nos dirigimos a la pestaña de Base de Datos y  creamos una base de datos. En mi caso lo he llamado Wordpress.

![Crear base de datos](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/crear%20base%20de%20datos.PNG)

Ya hecho esto volvemos al explorador de  ficheros y  dentro  de la carpetea Worrdpress (creada dentro de  htdocs)  descomprimimos el zip. descargado de Wordpress.

![pegnado  la carpeta ](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/4.PNG)

Una vez pegado nos dirigimos a nuestro navegador y escribimos "localhost./(nombre de la carpeta)" pongo nombre de la carpeta  porque depende del nombre que se ha  asignado en la carpeta de hitdocs

Si  hemos realizado los pasos con éxito nos saldrá la siguiente pagina en el navegador

![Wordpress inicio](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/5.PNG)

Aquí configuramos el wordpress para poder iniciarlo y usarlo cómodamente.
En el nombre de base de datos debemos de poder exactamente la base de datos creada en phpmyadmin  en mi  caso  Wordpress.
El  nombre de usuario pondremos root y la contraseña la dejamos en blanco.
Los demás campos  que no hemos abarcado los dejamos por defecto.

![configurando](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/7.PNG)

Después tendrás que configurar un usuario para el acceso al wordpres (muy sencillo) 
una vez hecho esto finalmente te saldrá la siguiente imagen si todo el proceso de configuración ha sido correcto 

![Lo lograste](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/9.PNG)

y para poder acceder al panel  de Wordpress tendrás que iniciar sesión 

![inicio  sesión ](https://github.com/Wilson-Alvarrcin/UF3A4-WordPress/blob/main/10.PNG)

Y esto es todo. una vez inicies sesión podrás utilizar el wordpress como en navegador, debido  que las interfaces son muy parecidas por no decir casi idénticas 
