# 06. Plan de recuperación ante desastres (DRP)

## 1. Introducción

Este documento establece los procedimientos para recuperar la infraestructura ante situaciones que provoquen interrupciones graves del servicio o pérdida de información.

El plan de recuperación ante desastres (Disaster Recovery Plan - DRP) tiene como finalidad restablecer los servicios y minimizar el impacto de las incidencias.

## 2. Objetivos

- Recuperar los servicios afectados.
- Minimizar la pérdida de información.
- Reducir el tiempo de indisponibilidad.
- Garantizar la integridad de los datos.
- Establecer procedimientos de actuación.
- Definir responsabilidades durante la recuperación.

## 3. Alcance

El plan contempla posibles incidencias relacionadas con:

- Fallos del servidor.
- Corrupción o pérdida de información.
- Errores de configuración de Apache.
- Problemas con los certificados SSL.
- Fallos de almacenamiento.
- Incidentes de seguridad.
- Errores durante actualizaciones.
- Pérdida de disponibilidad de los servicios.

## 4. Clasificación de desastres

| Nivel | Descripción | Impacto |
|---|---|---|
| Bajo | Incidencia puntual de un servicio | Reducido |
| Medio | Interrupción parcial de la infraestructura | Moderado |
| Alto | Caída de servicios principales | Elevado |
| Crítico | Pérdida del servidor o información esencial | Muy elevado |

## 5. Responsabilidades

| Responsable | Funciones |
|---|---|
| Administrador del sistema | Diagnóstico y recuperación |
| Responsable de infraestructura | Evaluación del impacto |
| Responsable de seguridad | Evaluación de incidentes de seguridad |
| Responsable del proyecto | Coordinación y validación |

## 6. Estrategia de copias de seguridad

Las copias de seguridad deben permitir recuperar la información y las configuraciones necesarias para reconstruir la infraestructura.

### 6.1. Elementos que deben protegerse

- Archivos de configuración de Apache.
- Certificados y configuraciones de Certbot.
- Archivos de aplicación.
- Bases de datos, si existen.
- Configuración del sistema.
- Archivos y datos persistentes.
- Documentación técnica.

### 6.2. Política de copias

| Tipo de copia | Frecuencia | Finalidad |
|---|---|---|
| Completa | Semanal | Recuperación integral |
| Incremental | Diaria | Guardar cambios recientes |
| Extraordinaria | Antes de cambios importantes | Protección ante modificaciones |

Las copias deben almacenarse en una ubicación independiente del servidor principal.

Se recomienda disponer de una copia externa y comprobar periódicamente su integridad.

## 7. Parámetros de recuperación

Se establecen dos indicadores fundamentales:

### 7.1. RTO (Recovery Time Objective)

Tiempo máximo objetivo para recuperar el servicio.

**Objetivo propuesto:** 4 horas.

### 7.2. RPO (Recovery Point Objective)

Cantidad máxima de información que se acepta perder, expresada en tiempo.

**Objetivo propuesto:** 24 horas.

Estos valores son objetivos iniciales y deberán validarse según las necesidades reales del proyecto.

## 8. Procedimiento general de recuperación

### 8.1. Identificación del desastre

1. Detectar la incidencia.
2. Identificar los servicios afectados.
3. Evaluar el alcance del problema.
4. Determinar si es necesaria una recuperación completa o parcial.
5. Registrar la incidencia.

### 8.2. Aseguramiento del entorno

Antes de iniciar la recuperación:

- Evitar modificaciones adicionales.
- Comprobar la disponibilidad de las copias.
- Verificar el estado del almacenamiento.
- Identificar la última copia válida.
- Comprobar que el entorno de recuperación es seguro.

### 8.3. Recuperación del servidor

En caso de pérdida del servidor:

1. Preparar un servidor de sustitución.
2. Instalar el sistema operativo correspondiente.
3. Instalar los componentes necesarios.
4. Restaurar los archivos de configuración.
5. Recuperar los datos desde las copias.
6. Verificar los permisos y propietarios.
7. Comprobar el funcionamiento de los servicios.

### 8.4. Recuperación de Apache

Comprobar la configuración restaurada:

```bash
sudo apachectl configtest
```

Si no existen errores:

```bash
sudo systemctl restart apache2
```

Verificar el estado:

```bash
sudo systemctl status apache2
```

### 8.5. Recuperación de certificados SSL

Comprobar los certificados disponibles:

```bash
sudo certbot certificates
```

Si es necesario, recuperar o volver a emitir los certificados siguiendo el procedimiento de Certbot.

Verificar posteriormente el acceso HTTPS.

## 9. Escenarios de recuperación

### 9.1. Caída del servidor web

Acciones:

1. Comprobar el estado de Apache.
2. Consultar los registros de errores.
3. Identificar la causa.
4. Corregir el problema.
5. Reiniciar o recargar el servicio.
6. Verificar el acceso HTTP/HTTPS.

### 9.2. Pérdida de información

Acciones:

1. Identificar los datos afectados.
2. Localizar la última copia válida.
3. Comprobar su integridad.
4. Restaurar los datos.
5. Verificar que la información es accesible.

### 9.3. Fallo de certificados SSL

Acciones:

1. Comprobar la validez del certificado.
2. Revisar la configuración de Certbot.
3. Comprobar la configuración HTTPS de Apache.
4. Renovar o recuperar el certificado.
5. Verificar el funcionamiento del acceso seguro.

### 9.4. Incidente de seguridad

Acciones:

1. Activar el procedimiento de respuesta a incidentes.
2. Aislar los sistemas afectados cuando sea necesario.
3. Evaluar el alcance del incidente.
4. Proteger las copias de seguridad.
5. Identificar y eliminar la causa del problema.
6. Recuperar el entorno desde una fuente confiable.
7. Verificar la seguridad antes de restablecer el servicio.

## 10. Verificación posterior a la recuperación

Una vez finalizada la recuperación, comprobar:

- Que Apache está funcionando.
- Que los servicios necesarios están disponibles.
- Que los certificados SSL son válidos.
- Que los accesos HTTP y HTTPS funcionan.
- Que los datos se han recuperado correctamente.
- Que los registros no muestran errores críticos.
- Que las copias de seguridad vuelven a ejecutarse.
- Que los usuarios pueden acceder a los servicios.

## 11. Pruebas del plan de recuperación

El plan debe probarse periódicamente para comprobar su eficacia.

| Prueba | Frecuencia | Resultado esperado |
|---|---|---|
| Restauración de archivos | Trimestral | Recuperación correcta |
| Restauración de configuraciones | Trimestral | Servicios operativos |
| Recuperación completa | Semestral | Infraestructura funcional |
| Verificación de copias | Mensual | Copias válidas |

## 12. Registro de incidentes

Documentar todos los incidentes y recuperaciones.

| Fecha | Incidencia | Acción realizada | Resultado |
|---|---|---|---|
| DD/MM/AAAA | Caída de Apache | Recuperación del servicio | Correcto |
| DD/MM/AAAA | Fallo de almacenamiento | Restauración de copia | Correcto |

## 13. Actualización del plan

El documento deberá revisarse:

- Cuando cambie la infraestructura.
- Cuando se incorporen nuevos servicios.
- Cuando se modifique la política de copias.
- Después de un incidente importante.
- Después de realizar pruebas de recuperación.

## 14. Conclusiones

El plan de recuperación ante desastres establece una metodología para responder ante fallos graves de infraestructura.

Su aplicación permite reducir el tiempo de indisponibilidad, proteger la información y recuperar los servicios de forma controlada.

La realización periódica de pruebas garantiza que los procedimientos siguen siendo válidos y adecuados para las necesidades del proyecto.
