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

