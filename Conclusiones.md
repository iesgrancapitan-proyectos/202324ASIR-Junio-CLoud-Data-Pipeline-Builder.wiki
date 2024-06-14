## -	GRADO DE CONSECUCION DE OBJETIVOS

1.	Creación de un diagrama de arquitectura y coste estimado para la solución – **TOTALMENTE COMPLETADO**

2.	Usar AWS Cloud9 para acceder al server web. Observar los registros de acceso que se generan cuando se navega en la web – **TOTALMENTE COMPLETADO**

3.	Instalar y configurar el agente de Amazon CloudWatch y el archivo de configuracion (httpd.conf) del servidor web de apache de manera que los logs de acceso y error puedan ser recogidos y enviados a CloudWatch – **TOTALMENTE COMPLETADO**

4.	Confirmar que el servidor web genera logs que el agente de CloudWatch puede recoger y enviar a CloudWatch – **TOTALMENTE COMPLETADO**

5.	Usar log simulados para verificar que CloudWatch recibe los logs correctamente – **TOTALMENTE COMPLETADO**

6.	Usar CloudWatch Logs Insights para hacer consultas al grupo de logs de acceso y generar visualizaciones - **TOTALMENTE COMPLETADO**

7.	Ajustar el proceso de analisis de datos para ofrecer nueva información con los datos de geolocalizacion de los visitantes. Crear un panel de visualizacion para que el dueño del Cafe pueda tomar decisiones en funcion de la información recogida – **MAYORMENTE COMPLETADO**:

Si bien el objetivo esta completado casi en su totalidad, este se podría redondear totalmente si se pudiera aplicar un módulo como GeoIP2 al servicio apache2, de manera que este pudiera recoger datos de geolocalización en tiempo real para posteriormente enviarlos al servicio de Cloudwatch, en lugar de introducir dichos registros de geolocalizacion manualmente, como se ha realizado.

Sin embargo debido a las limitaciones de seguridad del laboratorio en el que se ha realizado el proyecto, no se ha podido implementar dicho modulo.

