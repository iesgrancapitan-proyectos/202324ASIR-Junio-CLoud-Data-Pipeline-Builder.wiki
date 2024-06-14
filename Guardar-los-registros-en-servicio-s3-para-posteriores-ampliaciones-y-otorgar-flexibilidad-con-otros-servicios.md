Para terminar, con objetivo de tener tanto un backup, y expandir la flexibilidad de servicios guardaremos los registros en un servicio de almacenamiento S3, para ello usaremos el siguiente comando que sincronizara los datos a la hora de traspasarlos, haciendo un almacenamiento completo de todos los registros presentes en el servidor web.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/511dfbe9-714a-423b-ae7d-c7077268c56b)

Una vez hecho eso nos dirigiremos a la instancia de S3 creada y veremos en los objetos que efectivamente se han traspasado los registros.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/949be999-ad89-42fd-8f6b-d803544f4295)

## -  Comprobar que podemos realizar consultas con el servicio de S3 Select

Como último paso comprobaremos que efectivamente los registros se han traspasado de manera adecuada, para ello usaremos el servicio de S3 Select que permite realizar consultas utilizando el lenguaje de SQL.

Para ello en Acciones accederemos a la opción de “Consultar con S3 Select”

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/2a5274c6-f9b9-4f4b-b389-426f0240dd87)

Podremos especificar el formato en el que se encuentran los registros además de algunos parámetros más, en nuestro caso indicaremos que estamos trabajando con el formato JSON y En lineas.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/746925d1-ec52-4f8c-a941-5c790212faf8)

Y como vemos podemos comprobar con una simple consulta que efectivamente los registros se han traspasado adecuadamente

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/1d0fbb8b-4e25-4e5d-b714-c697940dcb34)





