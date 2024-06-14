El servicio de CloudWatch permite la creación de diferentes tipos de gráficos para la visualización de manera sencilla y estructurada la información de los registros almacenados.

En esta implementación añadiremos 4 tipos de tablas para ofrecer una información lo más amplia posible.

Antes de realizar las tablas introduciremos nuevos registros, en este caso estos contendrán información de geolocalización de los visitantes de la web. Cabe aclarar que estos registros están introducidos a mano al igual que los anteriores, para proporcionar una cantidad más lógica con el escenario presentado, pero para que el servicio apache2 capturase la información de geolocalizacion sería necesario instalar el módulo Geo2IP que contrasta la información de los registros con una base de datos de localizaciones.

Sin embargo en esta implementación no desarrollaremos el funcionamiento del módulo en cuestión por limitaciones del entorno utilizado.

Una vez introducidos los registros plantearemos las tablas con la información que nos interesa:

* 	Un gráfico circular que muestra las 10 ciudades que tuvieron la mayor cantidad de visitantes al sitio web que accedieron a la página del menú.

* 	Una tabla de registro que muestra las 10 ciudades que tuvieron la mayor cantidad de visitantes al sitio web que realizaron una compra.

* 	Un gráfico circular que muestra las 10 regiones que tuvieron la mayor cantidad de visitantes que accedieron a la página principal del sitio web.

* 	Un gráfico de barras que muestra las 10 regiones que tuvieron la mayor cantidad de visitantes al sitio web que realizaron una compra.

## -  Crear las tablas para observar la información.

Para crear las tablas debemos acceder a la opción de tablas en la parte izquierda del servicio de cloudwatch

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/7fed0f5b-4714-4b91-b308-d55e40d43dbd)

Clicaremos en crear un panel y especificaremos el nombre del mismo

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/b5e071e3-3984-479f-8ef9-23d412e3b9bc)

* Un gráfico circular que muestra las 10 ciudades que tuvieron la mayor cantidad de visitantes al sitio web que accedieron a la página del menú

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/849bb82a-e457-41d1-acd4-91a1102f21da)

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/2d1153df-0578-4000-a4db-941e16257305)

* Una tabla de registro que muestra las 10 ciudades que tuvieron la mayor cantidad de visitantes al sitio web que realizaron una compra.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/3985ac1d-d600-4295-bf92-78d1041e5170)

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/6ed54440-7745-469d-8ad6-f42fe8a3eadd)

* Un gráfico circular que muestra las 10 regiones que tuvieron la mayor cantidad de visitantes que accedieron a la página principal del sitio web.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/262fba6a-8bad-48d1-bee5-44ed253af11b)

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/ba6ce810-a752-43eb-b19b-b79b72c24c9c)

* Un gráfico de barras que muestra las 10 regiones que tuvieron la mayor cantidad de visitantes al sitio web que realizaron una compra.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/24d1f6fb-396b-482d-ac27-fe77028690ed)

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/777a76b1-15b0-4444-95bf-5e55bfcfaac7)









