# Documentación del Servidor Web

**Entorno:** Servidor de Producción (`infraestructura-pyme`)

**Servidor Web:** Nginx

**Rama de trabajo:** `feature/servidor-web-y-bd`

## Preparación de la rama

Continué trabajando sobre la rama `feature/servidor-web-y-bd` para mantener agrupados los cambios del servidor web y la base de datos antes de abrir el Pull Request hacia `main`:

```bash
git checkout feature/servidor-web-y-bd
```

## 1. Instalación y configuración inicial de Nginx

Instalé el paquete `nginx` en el servidor, habilité el servicio con `systemd` para asegurar su arranque automático tras cualquier reinicio y verifiqué que respondía correctamente en el puerto 80. Después documenté la instalación y la verificación del servicio en `servidor-web.md`.

```bash
git add infraestructura-pyme/docs/04-instalacion/servidor-web.md
git commit -m "feat(web): instalar Nginx y documentar configuracion inicial"
```

## 2. Configuración del bloque de servidor (Virtual Host)

Creé el directorio raíz del proyecto en `/var/www/pyme` con los permisos adecuados para el usuario `www-data`. Configuré un archivo de sitio dedicado en `/etc/nginx/sites-available/pyme`, lo enlacé en `sites-enabled`, validé la sintaxis con `nginx -t` y recargué el servicio.

```bash
git add infraestructura-pyme/docs/04-instalacion/servidor-web.md
git commit -m "feat(web): configurar virtual host para pyme y permisos del directorio raiz"
```

## 3. Activación de HTTPS con certificado SSL

Configuré Certbot con Let's Encrypt para emitir e instalar el certificado SSL del dominio, habilitando el acceso seguro por el puerto 443. También activé la redirección automática de todo el tráfico HTTP hacia HTTPS y dejé documentada la renovación automática del certificado.

```bash
git add infraestructura-pyme/docs/04-instalacion/servidor-web.md
git commit -m "feat(web): habilitar HTTPS con Let's Encrypt y redireccion desde HTTP"
```

## 4. Endurecimiento (Hardening) y gestión de logs

Oculté la versión de Nginx en las cabeceras de respuesta (`server_tokens off`), añadí cabeceras básicas de seguridad (`X-Frame-Options`, `X-Content-Type-Options`) y activé la compresión Gzip. Por último, configuré rutas dedicadas para los logs de acceso y errores en `/var/log/nginx/` para facilitar su posterior monitorización.

```bash
git add infraestructura-pyme/docs/04-instalacion/servidor-web.md
git commit -m "fix(web): aplicar medidas de hardening, compresion gzip y logs dedicados"
```

## Subida de cambios y Pull Request

Una vez finalizada y documentada la configuración del servidor web, subí los nuevos commits a la rama remota para actualizar el Pull Request hacia `main`:

```bash
git push -u origin feature/servidor-web-y-bd
```