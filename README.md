#  Módulo: Fundamentos de Computación en la Nube - ClimAir S.L.

Este apartado del proyecto intermodular detalla la estrategia de migración y el diseño de la arquitectura Cloud para **ClimAir S.L.**, transformando una infraestructura local en una solución profesional de alta disponibilidad bajo el modelo de **Amazon Web Services (AWS)**.

##  1. Elección del Proveedor
Se ha seleccionado **AWS** como proveedor estratégico debido a:
* **Capa Gratuita (Free Tier)**: Permite operar la infraestructura a coste cero durante los primeros 12 meses, ideal para una PYME en fase de lanzamiento
* **Cumplimiento Normativo**: AWS facilita la implementación de controles alineados con la **ISO/IEC 27001**, objetivo central de seguridad de la empresa
* **Disponibilidad**: Garantiza que los técnicos en campo tengan acceso 24/7 a sus partes de trabajo desde cualquier ubicación

##  2. Arquitectura Cloud Propuesta
Se propone una arquitectura de dos capas (Two-Tier) dentro de una **VPC (Virtual Private Cloud)** para asegurar el aislamiento de los datos:

* **Capa de Aplicación**: Instancia **Amazon EC2** ejecutando **Ubuntu 24.04 LTS** para gestionar servicios de red y el dashboard operativo
* **Capa de Datos**: Servicio gestionado **Amazon RDS (MySQL)** para albergar la base de datos relacional de la empresa, garantizando backups automáticos e integridad
* **Conectividad**: Los usuarios acceden mediante una **Internet Gateway**, filtrados por **Security Groups** que actúan como firewalls perimetrales 

##  3. Servicios Cloud Utilizados
* **Amazon EC2**: Cómputo escalable para el servidor de archivos y administración
* **Amazon EBS (30 GB)**: Almacenamiento de bloque que hereda la flexibilidad del esquema **LVM** configurado en local
* **Amazon S3**: Almacenamiento de objetos para la persistencia a largo plazo de los backups generados mediante **Cron**
* **AWS IAM**: Gestión de identidades para replicar la jerarquía de roles de Ana (Administración) y Pepe (Técnicos) con permisos de mínimo privilegio
##  4. Estimación de Costes (TCO)
El análisis de costes refleja la viabilidad económica de la propuesta:
* **Coste Primer Año**: **0.00 USD** gracias a la acogida al AWS Free Tier
* **Coste Post-Free Tier**: Estimado en **~27.80 USD/mes**, cubriendo cómputo, base de datos gestionada y tráfico de datos.
* **Justificación**: El modelo de pago por uso elimina gastos de mantenimiento de hardware físico, electricidad y refrigeración, optimizando el ROI de la empresa

##  5. Red y Seguridad (VPC & IAM)
* **Aislamiento**: La base de datos RDS se sitúa en una subred privada, inaccesible directamente desde Internet
* **Identidad**: Uso de políticas de **IAM** para restringir accesos a la consola de AWS, asegurando que solo el personal autorizado pueda modificar la infraestructura crítica

**Responsable Técnico**: Alejandro Sánchez Abellán 
