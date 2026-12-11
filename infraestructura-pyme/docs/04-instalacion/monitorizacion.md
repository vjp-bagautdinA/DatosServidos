# Política de Monitorización de Servidor

## 1. Objetivo
Establecer las directrices, métricas y umbrales necesarios para supervisar el estado, rendimiento y disponibilidad del servidor de producción, permitiendo detectar incidencias de forma proactiva y minimizar tiempos de inactividad.

## 2. Alcance
Esta política aplica al servidor principal de la infraestructura (sistema operativo, recursos de hardware, servicios web, base de datos y conectividad de red).

## 3. Métricas y Umbrales de Alerta
Se monitorizarán de forma continua los siguientes indicadores clave con sus respectivos niveles de advertencia (*Warning*) y crítico (*Critical*):

| Métrica | Umbral *Warning* | Umbral *Critical* | Frecuencia de revisión |
| :--- | :--- | :--- | :--- |
| **Uso de CPU** | > 75% durante 5 min | > 90% durante 5 min | Cada 1 minuto |
| **Uso de Memoria RAM** | > 80% | > 95% | Cada 1 minuto |
| **Espacio en Disco** | > 80% ocupado | > 90% ocupado | Cada 15 minutos |
| **Disponibilidad (Uptime)** | Latencia > 500 ms | Servicio caído (HTTP 5xx / sin respuesta) | Cada 30 segundos |
| **Servicios Críticos** | Reinicio inesperado | Servicio detenido (Web, BD, SSH) | Cada 1 minuto |

## 4. Herramientas de Monitorización
* **Recolección y visualización:** Prometheus y Grafana (o alternativa como Zabbix / Netdata).
* **Logs del sistema:** Revisión centralizada de registros en `/var/log/` (especialmente accesos SSH, errores del servidor web y base de datos).

## 5. Gestión de Alertas y Respuesta
* **Notificaciones:** Las alertas se enviarán automáticamente al correo del equipo de sistemas o a un canal dedicado (Slack, Telegram o Discord).
* **Protocolo de actuación:**
  * **Alerta *Warning*:** Revisión programada en un plazo máximo de **4 horas** laborales para prevenir escaladas.
  * **Alerta *Critical*:** Intervención inmediata en un plazo máximo de **30 minutos** para restaurar el servicio.

## 6. Revisión y Mantenimiento
Los umbrales y reglas de alerta se revisarán trimestralmente (o tras cualquier cambio relevante en el servidor) para evitar falsos positivos y asegurar que la política sigue ajustándose a las necesidades del sistema.