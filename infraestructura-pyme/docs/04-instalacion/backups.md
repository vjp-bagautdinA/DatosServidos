# Política de Backups de Servidor

## 1. Objetivo

Garantizar la integridad, disponibilidad y recuperación de los datos críticos y configuraciones del servidor ante fallos de hardware, errores humanos, corrupción de datos o incidentes de seguridad (como *ransomware*).

## 2. Alcance

Esta política cubre todos los activos críticos del servidor de producción:
* **Bases de datos:** Volcados completos de las bases de datos en producción.
* **Archivos de aplicación:** Código fuente, archivos subidos por usuarios y contenido web.
* **Configuración del sistema:** Directorios críticos (`/etc/`, configuración del servidor web, firewall, certificados SSL y scripts de automatización).

## 3. Estrategia y Planificación (Regla 3-2-1)

Se aplicará la **regla 3-2-1** (3 copias de los datos, en 2 soportes distintos, con al menos 1 copia fuera de las instalaciones o en la nube).

| Tipo de Backup | Qué incluye | Frecuencia | Horario | Retención |
| :--- | :--- | :--- | :--- | :--- |
| **Incremental / Diferencial** | Cambios en archivos y BD | Diaria | 02:00 AM | 7 días |
| **Completo (Full)** | Sistema, BD y archivos | Semanal (Domingos) | 03:00 AM | 4 semanas |
| **Mensual (Histórico)** | Copia completa consolidada | Mensual (Día 1) | 04:00 AM | 6 meses |

## 4. Herramientas y Almacenamiento

* **Herramientas:** `rsync` / `borgbackup` / `restic` para archivos del sistema y `mysqldump` o `pg_dump` para bases de datos, automatizados mediante `cron`.
* **Ubicación local:** Disco secundario o servidor NAS interno para recuperaciones rápidas.
* **Ubicación externa (Off-site):** Almacenamiento en la nube (por ejemplo, AWS S3, Backblaze B2 o servidor remoto vía SFTP).

## 5. Seguridad de las Copias

* **Cifrado:** Todas las copias enviadas fuera del servidor deben viajar y almacenarse cifradas (por ejemplo, con AES-256 o GPG).
* **Control de acceso:** Solo el personal administrador autorizado tiene permisos de lectura y gestión sobre los repositorios de backups.

## 6. Verificación y Pruebas de Restauración

* **Comprobación automática:** Revisión diaria de los logs de ejecución para confirmar que cada copia finalizó sin errores y envío de alertas en caso de fallo.
* **Pruebas de restauración:** Se realizará una prueba de restauración en un entorno aislado al menos **una vez al trimestre** para validar que los respaldos son funcionales y medir el tiempo real de recuperación (RTO).