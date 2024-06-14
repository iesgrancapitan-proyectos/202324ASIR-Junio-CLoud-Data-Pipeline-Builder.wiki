Realizaremos acciones de acceso a la página web de manera que podamos comprobar que los nuevos registros se muestran en formato json en los archivos que especificamos previamente.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/43190e84-a936-41a6-806e-503f181f28a9)

Observaremos que el agente de CloudWatch está funcionando y transmitiendo, para ello comprobaremos el siguiente archivo con la ayuda del comando cat

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/36ae3cd1-d6bf-4bff-8378-95cec1ec959b)

Donde buscaremos líneas parecidas a las siguientes.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/59793c63-502c-40ea-a52c-5bab77da76bc)

Donde se nos indica que el agente de CloudWatch está leyendo de los dos archivos de logs y enviando dichos registros al servicio de CloudWatch

Ahora podremos verificar que los registros se visualizan en el servicio de CloudWatch, para ello nos desplazaremos en la consola de AWS al Grupo de Registros, y haremos click encima de los grupos, posteriormente nos dirigiremos a flujo de registros y comprobaremos que efectivamente se visualizan las últimas acciones realizadas en la web.

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/c16b70c0-52da-472c-a7c3-98691e612587)

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/c65ba660-d92e-4252-b7b7-e62eff348462)

![image](https://github.com/iesgrancapitan-proyectos/202324ASIR-Junio-CLoud-Data-Pipeline-Builder/assets/122309128/b71dbad0-efce-426c-8818-2bb66293a192)

