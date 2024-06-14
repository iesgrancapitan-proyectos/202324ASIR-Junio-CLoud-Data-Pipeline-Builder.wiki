## - 	ESTADO ACTUAL

En la situación desde la que partimos tenemos que contamos con una pagina web implementada por la propia empresa de AnyCompany Café, así como un nodo EC3, el cual en este caso supuesto se usará como host de la misma página web, además que podrá acceder a los servicios de **AWS Systems Manager, Amazon S3, y CloudWatch** para enviar los datos.


En el equipo utilizado se utilizará Apache2 y el servicio de Cloud9 para la manipulación de archivos.



## - 	POSIBLES SOLUCIONES

Una de las soluciones más viables que podemos encontrar para el análisis de datos de esta clase, es la implantación y utilización del servicio de cloudwatch proporcionado por AWS para la canalización, almacenamiento y análisis de datos mediante consultas programadas en el tiempo, de manera que se pueda llevar una monitorización clara y concisa de las visitas a la web y las ventas realizadas a lo largo del tiempo.

También convendría permitir el almacenamiento de los logs recogidos, en un servicio s3 para su posterior utilización mediante diferentes posibles servicios, esto otorgaría más flexibilidad para posibles cambios que puedan producirse  como vista a futuro para la empresa.
