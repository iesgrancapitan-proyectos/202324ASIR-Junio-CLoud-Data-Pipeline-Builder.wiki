## -  Instalación del agente en el Servidor Web

Primeramente instalaremos el servicio de agente de CloudWatch en la instancia del servidor para que este monitoree los logs tanto de acceso como logs de error.

Para ello primeramente usaremos el siguiente comando:

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/62d8b8f8-d785-490a-a921-3e7e683e8c28)

## -  Creación del archivo de configuración

Para ello debemos usar un servicio que se instala junto al propio agente de cloudwatch, como se muestra a continuación tras usar el comando para la creación del archivo de configuración, se nos harán una serie de preguntas para especificar los parámetros.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/d7dd3b93-704e-4e68-966e-36735073f5e3)

En caso que descarguemos de manera externa el archivo de configuración tendremos que llevarlo al directorio de configuración del agente de cloudwatch  /opt/aws/amazon-cloudwatch-agent/bin/

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/d057c596-6677-4e32-b2d0-ed4c0875d68e)

## -  Configurar el archivo httpd.conf para que los log se registren en formato JSON

Ahora pasaremos a configurar el archivo httpd.conf de configuración del servicio de apache2 para que los registros se guarden en formato JSON que es el tipo de formato de logs que maneja el servicio de CloudWatch.

Primero localizaremos el archivo httpd.conf, y para mayor seguridad crearemos un archivo de back up de configuración.

Si queremos utilizarlo desde, en este caso, cloud9 podemos crear un enlace simbólico en el directorio de cloud9 y le damos permisos para poder modificar el archivo con los siguientes comandos.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/331ac6e2-d9a7-4051-a993-f3d2d258679f)

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/80332232-cb0e-4dd7-9279-a896e77a4687)

Una vez accedemos al archivo realizaremos las siguientes configuraciones:

Nos moveremos hasta la línea entorno a la 182 donde se lee **ErrorLog "logs/error_log"** y comentaremos la línea, escribiendo seguidamente **ErrorLog “/var/log/www/error/error_log”**  donde indicaremos el archivo en el que se van a guardar los registros de error.

Tras ello indicaremos el formato de los logs de error.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/aa8a748f-0861-4dec-b010-327568a1fd11)

Tras eso nos moveremos a la línea 191 donde se lee **<IfModule log_config_module>** y comenta-remos la línea inferior a esa **LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"" combined.**

Un poco más abajo tras la línea **LogFormat "%h %l %u %t \"%r\" %>s %b" common** escribiremos
**LogFormat "{ \"time\":\"%{%Y-%m-%d}tT%{%T}t.%{msec_frac}tZ\", \"process\":\"%D\", \"filename\":\"%f\", \"remoteIP\":\"%a\", \"host\":\"%V\", \"request\":\"%U\", \"query\":\"%q\",\"method\":\"%m\", \"status\":\"%>s\", \"userAgent\":\"%{User-agent}i\",\"referer\":\"%{Referer}i\"}" cloudwatch**

También comentaremos el modulo entero de **<IfModule logio_module>** que consta de tres líneas y para terminar nos moveremos hasta la línea 219 y justo la siguiente línea a la que se lee **CustomLog "logs/access_log" combined** escribiremos  **CustomLog "/var/log/www/access/access_log" cloudwatch** indicando donde se guardaran los registros de acceso.

Finalmente el archivo quedara así:

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/83cdcd5b-1f7e-4e49-a563-88c11e3e22ec)

Tras eso guardaremos y saldremos.

## -  Usar el archivo de configuración actualizado con el CloudWatch Agent

Primero tendremos que crear los directorios para los archivos de registros de acceso y de error que hemos especificado en el archivo httpd.conf, cabe aclarar que los archivos se crearan automáticamente por el servicio de apache2 en el momento en el que se creen los directorios especificados

Reiniciaremos el servicio de apache2 para que los cambios se apliquen, e iniciaremos el agente de CloudWatch para que utilice el archivo de configuración que creamos config.json como referencia.

Para ello utilizaremos el siguiente comando.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/4af8e130-e4d4-4238-84ca-f6ea684796ed)

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/700cda21-a451-4a0f-b3a9-1ad7fbe08956)

Y comprobaremos que el servicio está funcionando correctamente 

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/53230198-563b-4f75-9f80-1030d98db3b9)







