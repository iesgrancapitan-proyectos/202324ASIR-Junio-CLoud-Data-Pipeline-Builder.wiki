La función de Log Insight nos permite utilizar consultas para obtener información de los registros almacenados en el servicio de CloudWatch, para comprobar su funcionamiento lo usaremos para obtener el número de visitantes que accedieron al menú de la pagina web.

## -  Determinar el número de visitantes con log Insight al menu

Para obtener la información haremos uso de consultas, en este caso de ejemplo la consulta que usaremos será la siguiente:

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/3a3bf1ff-9b86-4a7b-adab-166b9d5fd1da)

En esta se filtrara por la solicitud a la dirección de /café/menú.php y contara los resultados por fe-cha y hora.

 Asignaremos el rango de fechas que queremos analizar con dicha consulta y el grupo de logs que queremos analizar.

El resultado es el siguiente:

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/e2611948-b9b3-4347-85f6-16228ca5692f)

Como vemos solo se muestran 1000 de los 50.272 resultados.

Justo debajo podemos guardar la consulta con un nombre determinado como por ejemplo “menu-visitors”, en la opción “guardar”.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/469b388a-46a8-430f-ae39-ba3d84a376ed)

## -  Determinar el número de visitantes que han realizado una compra con log Insight

También podemos comprobar los visitantes que han realizado compras en la página web, cambiando la dirección de la solicitud a **/café/processOrder.php **

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/dcbfe0ba-b0a7-4b78-8757-2ddb37426a0c)

Y con esto podríamos incluso calcular porcentajes, como el porcentaje de personas que visitaron la web pero no compraron nada.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/38a87885-298e-4c6b-97a1-00045632fb85)

