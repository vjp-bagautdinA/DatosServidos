# Documentación de Base de Datos del Servidor

**Entorno:** Servidor de Producción (`infraestructura-pyme`)  
**Motor de BD:** PostgreSQL 16  
**Rama de trabajo:** `feature/servidor-web-y-bd`

## Preparación de la rama

Primero actualicé mi rama `main` local y creé la rama `feature/servidor-web-y-bd` para trabajar sin tocar directamente la rama principal protegida:

```bash
git checkout main
git pull origin main
git checkout -b feature/servidor-web-y-bd
```

## 1. Instalación y configuración inicial de PostgreSQL

Instalé `postgresql` y `postgresql-contrib` en el servidor, habilité el servicio con `systemd` para que arranque automáticamente al iniciar el sistema y cambié la contraseña por defecto del usuario `postgres`. Después documenté todo el proceso y la versión instalada en `base-de-datos.md`.

```bash
git add infraestructura-pyme/docs/04-instalacion/base-de-datos.md
git commit -m "feat(bd): instalar y documentar configuracion inicial de PostgreSQL"
```

## 2. Creación de la base de datos, usuario de aplicación y tablas

Para no utilizar el superusuario en producción, creé el rol `app_pyme` con su propia contraseña y la base de datos `pyme_prod` asignada a ese usuario con permisos limitados. También ejecuté el script SQL inicial para crear las tablas principales (`usuarios`, `clientes` y `pedidos`) y añadí esta estructura a la documentación.

```bash
git add infraestructura-pyme/docs/04-instalacion/base-de-datos.md
git commit -m "feat(bd): crear base de datos pyme_prod, usuario app_pyme y tablas iniciales"
```

## 3. Aseguramiento del acceso y optimización de consultas

Revisé la configuración de red en `postgresql.conf` para asegurarme de que el servicio solo escuche en `localhost` y no quede expuesto a internet. Además, comprobé que `pg_hba.conf` utilice autenticación `scram-sha-256` y creé un índice compuesto en `pedidos(cliente_id, fecha)` para agilizar las consultas más frecuentes.

```bash
git add infraestructura-pyme/docs/04-instalacion/base-de-datos.md
git commit -m "fix(bd): restringir acceso a localhost y anadir indice en tabla pedidos"
```

## 4. Automatización de copias de seguridad

Siguiendo la política de backups del proyecto, preparé el script `/usr/local/bin/backup-bd.sh` usando `pg_dump` y lo programé en `cron` para que genere volcados diarios a las 02:00 AM. Hice una prueba manual para comprobar que el archivo `.sql.gz` se generaba correctamente y dejé documentado cómo restaurarlo.

```bash
git add infraestructura-pyme/docs/04-instalacion/base-de-datos.md
git commit -m "chore(bd): configurar y documentar backup automatico diario con pg_dump"
```

## Subida de cambios y Pull Request

Al terminar, revisé los commits realizados y subí la rama al repositorio remoto para abrir el Pull Request hacia `main`:

```bash
git push -u origin feature/servidor-web-y-bd
```