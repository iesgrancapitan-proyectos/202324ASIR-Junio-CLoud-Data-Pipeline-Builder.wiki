En este manual, se explicara de manera detallada como llevar a cabo los pasos necesarios para montar un servicio de canalización de datos en una instancia EC2 de AWS, utilizando los servicios de CloudWatch y almacenamiento en S3.

Es necesario dejar algunas especificaciones claras del escenario sobre el que se va a realizar el manual antes de proceder con la implementación:

-	El sistema operativo de la instancia en el que se realizara la implementación será Amazon Linux 2, que se trata de un SO parecido a CentOS, de manera que los comandos serán específicos de esa distribución de Linux, los cuales pueden variar si se utiliza otro SO.
-	Se cuenta con una página web previamente implementada con apache2 que será la que se utilice como método de registro de logs
-	En la implementación se usara Cloud9 para la facilitación de la manipulación de archivos en la instancia EC2
