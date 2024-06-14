# Manual Despliegue de Sistemas Canalización de Datos para análisis de Información en AWS

---

## Índice de contenido

1. Introducción	3
1. Instalación de Agente de CloudWatch y crear el archivo de configuracióN
1.1	Instalación del agente en el Servidor Web
1.2	Creación del archivo de configuración
1.3	Configurar el archivo httpd.conf para que los log se registren en formato JSON
1.4 	Usar el archivo de configuración actualizado con el CloudWatch Agent
2. Comprobación del funcionamiento del agente de CloudWatch
2.1 	Uso de logs de ejemplo generados manualmente
3. Usar la función de CloudWatch Log Insight para el Análisis
3.1 	Determinar el número de visitantes con log Insight al menu
3.2 	Determinar el número de visitantes que han realizado una compra con log Insight
4. Ajustar las consultas y paneles de CloudWatch para obtener información más detallada
4.1 	Crear las tablas para observar la información
5. Guardar los registros en servicio S3 para posteriores ampliaciones y otorgar flexibilidad con otros servicios.
5.1 Comprobar que podemos realizar consultas con el servicio de S3 Select
