# Manual Despliegue de Sistemas Canalización de Datos para análisis de Información en AWS

---

## Índice de contenido

1. [Introducción](Introducción_manual)
2. [Instalación de Agente de CloudWatch y crear el archivo de configuración](Instalación-de-agente-de-cloudwatch-y-crear-el-archivo-de-configuración)
   1. [Instalación del agente en el Servidor Web](Instalación-del-agente-en-el-servidor-web)
   2. [Creación del archivo de configuración](#creación-del-archivo-de-configuración)
   3. [Configurar el archivo httpd.conf para que los logs se registren en formato JSON](Configurar-el-archivo-httpdconf-para-que-los-logs-se-registren-en-formato-json)
   4. [Usar el archivo de configuración actualizado con el CloudWatch Agent](Usar-el-archivo-de-configuración-actualizado-con-el-cloudwatch-agent)
3. [Comprobación del funcionamiento del agente de CloudWatch](Comprobación-del-funcionamiento-del-agente-de-cloudwatch)
   1. [Uso de logs de ejemplo generados manualmente](Uso-de-logs-de-ejemplo-generados-manualmente)
4. [Usar la función de CloudWatch Log Insight para el Análisis](Usar-la-función-de-cloudwatch-log-insight-para-el-análisis)
   1. [Determinar el número de visitantes con Log Insight](Determinar-el-número-de-visitantes-con-log-insight)
   2. [Determinar el número de visitantes que han realizado una compra con Log Insight](Determinar-el-número-de-visitantes-que-han-realizado-una-compra-con-log-insight)
5. [Ajustar las consultas y paneles de CloudWatch para obtener información más detallada](Ajustar-las-consultas-y-paneles-de-cloudwatch-para-obtener-información-más-detallada)
   1. [Crear las tablas para observar la información](Crear-las-tablas-para-observar-la-información)
6. [Guardar los registros en servicio S3 para posteriores ampliaciones y otorgar flexibilidad con otros servicios](Guardar-los-registros-en-servicio-s3-para-posteriores-ampliaciones-y-otorgar-flexibilidad-con-otros-servicios)
   1. [Comprobar que podemos realizar consultas con el servicio de S3 Select](Comprobar-que-podemos-realizar-consultas-con-el-servicio-de-s3-select) 22