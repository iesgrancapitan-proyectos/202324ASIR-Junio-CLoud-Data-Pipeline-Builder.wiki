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

## -	PROBLEMAS ENCONTRADOS

Los principales problemas encontrados durante el proyecto han tenido que ver con los permisos limitados de los laboratorios utilizados, por ejemplo, debido a que es necesario contar con ciertos roles de acceso para que el agente pueda trasmitir  datos al servicio de Cloudwatch, es imprescindible poder crear nuevos roles y asignar permisos, sin embargo estas funciones están completamente bloqueadas en laboratorios comunes Learner Lab, de manera que es imposible realizar la implementación correctamente en un laboratorio normal de enseñanza.

Por otro lado, el laboratorio facilitado para realizar el proyecto, si bien cuenta con los roles necesarios, a la hora de ampliar las posibilidades, como por ejemplo, añadiendo el módulo GeoIP2 al servicio apache2 que permite el registro de datos de geolocalización, este se encuentra limitado por restricciones de seguridad y también debido a tener que utilizar el SO de Amazon Linux 2 de manera forzada.

Aparte de esos inconvenientes el proyecto no ha presentado mayor problema en la mayor parte de su implementación.

## -	FUTURAS MEJORAS

Como futuras mejoras podemos pensar en la aplicación de otros servicios sobre los registros almacenados en S3 de manera que se puedan usar aplicaciones externas para el acceso a la información.

También una posible mejora consistiría en aplicar un módulo para la detección en tiempo real de la información de geolocalización sobre los visitantes a la página web.

Y por último otra posibilidad interesante a considerar seria, utilizar el servicio de alertas que ofrece cloudwatch para mantener controladas las fluctuaciones de las compras en determinadas zonas o ciudades, de manera que se pueda realizar un control de los recursos necesarios en cada lugar, y se pueda realizar la entrega de los mismos con antelación.

