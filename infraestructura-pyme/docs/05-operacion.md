# 05. Operación y mantenimiento diario

## 1. Introducción

Este documento describe los procedimientos habituales de operación, supervisión y mantenimiento de la infraestructura del proyecto.

El objetivo es garantizar la disponibilidad, estabilidad, seguridad y correcto funcionamiento de los servicios.

## 2. Objetivos

- Garantizar el funcionamiento continuo de los servicios.
- Detectar posibles incidencias de forma anticipada.
- Mantener actualizados los componentes del sistema.
- Comprobar el estado de los certificados SSL.
- Verificar la correcta ejecución de las copias de seguridad.
- Documentar las tareas de mantenimiento realizadas.

## 3. Componentes de la infraestructura

| Componente | Tecnología | Función |
|---|---|---|
| Servidor web | Apache 2.4 | Gestión de peticiones HTTP/HTTPS |
| Certificados SSL | Certbot | Gestión de certificados TLS |
| Sistema operativo | Linux | Plataforma de ejecución |
| Firewall | Según configuración | Protección de accesos |
| Copias de seguridad | Según configuración | Protección de datos |

## 4. Rutina de mantenimiento diario

### 4.1. Comprobación del estado de los servicios

Verificar que los servicios principales están funcionando correctamente.

```bash
sudo systemctl status apache2
```

Comprobar también los servicios adicionales que formen parte de la infraestructura.

### 4.2. Supervisión de recursos

Comprobar el consumo de recursos del servidor.

```bash
# Uso de memoria
free -h

# Espacio disponible
df -h

# Procesos activos
top

# Tiempo de actividad
uptime
```

### 4.3. Revisión de registros

Consultar los registros de Apache para detectar errores o comportamientos anómalos.

```bash
# Registro de errores
sudo tail -n 50 /var/log/apache2/error.log

# Registro de accesos
sudo tail -n 50 /var/log/apache2/access.log
```

### 4.4. Comprobación de certificados SSL

Consultar los certificados gestionados por Certbot.

```bash
sudo certbot certificates
```

Comprobar que los certificados no están próximos a caducar.

Realizar una simulación de renovación:

```bash
sudo certbot renew --dry-run
```

### 4.5. Verificación de copias de seguridad

Comprobar:

- Que las copias se han ejecutado correctamente.
- Que los archivos generados existen.
- Que el tamaño de las copias es coherente.
- Que los archivos pueden recuperarse.

## 5. Mantenimiento semanal

Realizar las siguientes tareas:

- Revisar los registros de errores.
- Comprobar el espacio de almacenamiento.
- Revisar los intentos de acceso sospechosos.
- Comprobar el estado de las copias de seguridad.
- Verificar la configuración de Apache.
- Revisar las actualizaciones disponibles.

## 6. Mantenimiento mensual

- Revisar las actualizaciones del sistema operativo.
- Aplicar actualizaciones de seguridad siguiendo el procedimiento establecido.
- Comprobar la configuración del firewall.
- Revisar usuarios y permisos.
- Realizar una prueba de recuperación de copias.
- Revisar la documentación técnica.
- Evaluar la capacidad de almacenamiento y recursos.

## 7. Gestión de incidencias

Ante una incidencia se seguirá este procedimiento:

1. Identificar el problema.
2. Determinar qué servicios están afectados.
3. Consultar los registros del sistema.
4. Evaluar el impacto.
5. Aplicar una solución controlada.
6. Comprobar que el servicio vuelve a funcionar.
7. Documentar la incidencia y su resolución.

### 7.1. Comprobación de configuración de Apache

Antes de aplicar cambios en la configuración:

```bash
sudo apachectl configtest
```

Si la configuración es correcta, se puede recargar el servicio:

```bash
sudo systemctl reload apache2
```

## 8. Registro de mantenimiento

Mantener un registro de las operaciones realizadas.

| Fecha | Tarea | Resultado | Responsable |
|---|---|---|---|
| DD/MM/AAAA | Revisión de Apache | Correcto | Administrador |
| DD/MM/AAAA | Revisión SSL | Correcto | Administrador |
| DD/MM/AAAA | Copia de seguridad | Correcto | Administrador |

## 9. Buenas prácticas

- No modificar configuraciones sin realizar una copia previa.
- Evitar reinicios innecesarios.
- Mantener actualizados los componentes.
- No compartir credenciales administrativas.
- Supervisar periódicamente los registros.
- Documentar todos los cambios realizados.
- Verificar los resultados después de cada intervención.

## 10. Conclusiones

El mantenimiento periódico permite reducir incidencias, mejorar la seguridad y garantizar la disponibilidad de la infraestructura.

La aplicación de estas rutinas facilita la administración y conservación de los servicios.