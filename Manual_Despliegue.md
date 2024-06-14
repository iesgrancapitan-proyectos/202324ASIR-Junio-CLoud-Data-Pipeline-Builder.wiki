# Manual Despliegue de Sistemas Canalización de Datos para análisis de Información en AWS

---

## Índice de contenido

1. 1. [Introducción](Introduccion_manual)

1. 2. [Instalación de Agente de CloudWatch y crear el archivo de configuración](Instalación_de_Agente_de_CloudWatch_y_crear_el_archivo_de_configuración)

1. ii. 	Instalación del agente en el Servidor Web
1. 2. 	Creación del archivo de configuración
1. 3. 	Configurar el archivo httpd.conf para que los log se registren en formato JSON
1. 4. 	Usar el archivo de configuración actualizado con el CloudWatch Agent
1. 3. Comprobación del funcionamiento del agente de CloudWatch
1. 3.1 	Uso de logs de ejemplo generados manualmente
1. 4. Usar la función de CloudWatch Log Insight para el Análisis
1. 4.1 	Determinar el número de visitantes con log Insight al menu
1. 4.2 	Determinar el número de visitantes que han realizado una compra con log Insight
1. 5. Ajustar las consultas y paneles de CloudWatch para obtener información más detallada
1. 5.1 	Crear las tablas para observar la información
1. 6. Guardar los registros en servicio S3 para posteriores ampliaciones y otorgar flexibilidad con otros servicios.
1. 6.1 Comprobar que podemos realizar consultas con el servicio de S3 Select
