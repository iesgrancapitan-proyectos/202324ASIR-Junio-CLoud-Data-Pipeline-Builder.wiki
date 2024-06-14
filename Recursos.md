Para la elaboración de este proyecto el grueso de los recursos se concentra en el apartado de software puesto que los servicios son proporcionados por Amazon Web Services, a continuación se enumerara los recursos necesitados para la puesta en marcha del proyecto y su funcionamiento adecuado.


## -	HERRAMIENTAS HARDWARE

En este proyecto los recursos hardware necesarios son básicos, contando principalmente con la necesidad de un equipo informático preparado para poder realizar la administración y configuración necesaria por parte del soporte técnico, en los servicios de aws.

Además, también pueden ser necesario equipos adicionales para la monitorización de los datos, si es que el cliente así lo solicita. 

Por lo demás, también es imprescindible contar con una conexión red estable puesto que, tanto el almacenamiento, como las aplicaciones utilizadas y demás infraestructura se encuentran en los servidores de Amazon, de manera que si existieran cortes en la red, no se podrían acceder a estos correctamente.


## -	HERRAMIENTAS SOFTWARE

Donde se encuentra la mayor carga de recursos en este proyecto es en las herramientas software utilizadas, esto debido a que el mismo se desarrolla sobre la plataforma de Amazon Web Services, la cual contiene, no solo los servicios y aplicaciones que se usaran en la implantación de la canalización de datos, sino también las propias instancias donde se levantan los servidores web y el servicio para el almacenamiento de seguridad de los registros.

De esta manera el proyecto se encuentra desarrollado  en su gran parte en la nube de los servidores de Amazon, esto permite que una empresa no deba contar necesariamente con infraestructura de servidores físicos, ahorrando dinero en la cara implantación que ello supondría, sobre todo para empresas medianas o pequeñas.

Las herramientas software utilizadas para este proyecto se enumeran como las siguientes:

1.	**EC2**: El servicio de Amazon Elastic Compute Cloud o por sus siglas Amazon EC2, se trata de un servicio que permite a los usuarios crear instancias virtuales, las cuales se pueden utilizar como si se tratara de un equipo informático común utilizando los servidores de amazon.
En estas instancias serán donde se encuentra alojado tanto el servidor web, como la base de datos de la propia página web de la franquicia de cafeterías.
En este caso se puede ver como la instancia cuenta con IP publica para el acceso y se encuentra securizada limitando el tipo de protocolos y direcciones IP a los que responde.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/012257b8-e308-4ce4-84f8-b828a5c63f56)


![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/e41c0b44-f16c-4d5c-813d-05a5db7082fc)


2.	**Cloud9**: Es un entorno de desarrollo integrado (IDE) basado en la nube que permite a los desarrolladores escribir, ejecutar y depurar código utilizando solo un navegador web. Ofrece un editor de código completo, un terminal y un depurador potente.
En este caso se utilizara para mayor comodidad a la hora de la configuración e integración de aplicaciones en la instancia EC2.

3.	**VPC**: Es un servicio de amazon de computación en la nube que brinda a los usuarios una nube privada virtual, en este caso se utilizara para asignar una red a las instancias EC2, además también se creara una puerta de enlace a internet para dar acceso a la máquina hacia el exterior.

4.	**CloudWatch**: Es el principal servicio que usaremos para poder monitorear los registros e información generada con las visitas de los clientes al sitio web.
Se trata de un servicio el cual permite monitorear y recopilar métricas, que se tratan de variables que se usan para medir recursos y aplicaciones. Además permite crear paneles personalizados para mostrar métricas  específicas de manera clara y sencilla sobre sus aplicaciones.
También puede crear alarmas que observen métricas y envíen notificaciones o realicen cambios automáticamente en los recursos que está monitoreando cuando se supera un umbral. Por ejemplo, puede monitorear el uso de la CPU y las lecturas y escrituras en disco de sus instancias Amazon EC2 y luego usar esos datos para determinar si debe lanzar instancias adicionales para manejar una mayor carga.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/a46c12ed-cdb2-4704-bf08-71831b17d272)

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/71649b7d-70f3-40e5-96ba-2a0a03c90e57)

5.	**S3**: Es un servicio de almacenamiento de objetos que ofrece escalabilidad, disponibilidad de datos, seguridad y rendimiento.
En este caso se utilizará para poder almacenar los registros previamente enviados al servicio de cloudwatch, de esta manera podemos conseguir elasticidad para expandir el proyecto con otros tipo de servicios, como por ejemplo S3 Select.

## -	PERSONAL

En el apartado se detalla el equipo humano necesario para llevar a cabo el proyecto, incluyendo los roles, responsabilidades.

Que en este caso consta de un equipo bastante reducido debido a la automatización del proyecto, y a las limitaciones, sin embargo esto puede variar dependiendo de las circunstancias y las dimensiones de la empresa.

**Roles y Responsabilidades**

### 1. Administrador e Integración de Servicios

**Responsabilidades**
* 	Planificación e implantación de Servicios.
* 	Coordinación del equipo.
* 	Gestión de riesgos y resolución de problemas.

Sera quien se encargue principalmente del seguimiento del proyecto y la integración de los servicios y aplicaciones necesarias, tendrá acceso de administrador y recursos requeridos para la correcta implementación del proyecto, además también ayuda a solventar los posibles problemas que puedan surgir.

### 2. Monitoreo de Datos y Errores

**Responsabilidades**
* Monitorización del Funcionamiento
* 	Identificación de Errores
* 	Solución de Errores, y mantenimiento de Integridad y Mantenimiento de Datos

Sera el grupo de personas que se encargue de monitorizar que el flujo de datos está funcionando correctamente y transmitiendo datos de manera adecuada, además de verificar que se realizan copias de seguridad de la información.

Identificaran los Errores o posibles errores que puedan surgir con los servicios de datos, ayudando a resolverlos lo antes posible.
El tamaño del grupo es variable dependiendo del tamaño y las sedes de la empresa.

### 3. Análisis de Datos

**Responsabilidades**
* 	Análisis de la tendencia de los datos registrados
* 	Asesorar sobre los tipos de datos en los que concentrar la atención

Como ayuda adicional, un grupo de personas que se encargara de analizar la tendencia de los datos registrados, ayudando a determinar en qué clase de datos concentrar la atención y monitorear.

**Cabe destacar que la última palabra en este aspecto siempre la tendrá el cliente**, pues este grupo solo se encargara de aconsejar y asesorar de la mejor manera posible.

## -	PRESUPUESTO

El presupuesto necesario cumpliendo todos los requerimientos de servicios ascendería a 10.319 $ al més lo que haría unos 123.837 $ al año.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/4876dc16-c576-48af-ac73-ace845328b1c)

El precio asciende de tal manera debido a las dimensiones de la empresa, se ha tenido en cuenta que se trata de una supuesta empresa a escala internacional, que cuenta con múltiples cafeterías múltiples ciudades a lo largo de todo el globo, esto hace que la necesidad por capacidad de almacenamiento de registros de clientes potenciales ascienda exponencialmente.

Como resultado, la capacidad media inicial de almacenamiento de datos tanto en Cloudwatch como S3 por la que se ha optado para realizar el aproximado, es de unos 25 TB de almacenamiento los cuales se refrescaran cada unos meses.

Sin embargo esta capacidad puede variar dependiendo del tamaño real de la empresa y la carga de datos.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/fc32fda0-b908-4871-afe8-58b06337eba9)



