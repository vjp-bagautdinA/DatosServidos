# Documentación del Firewall

**Entorno:** Servidor de Producción (`infraestructura-pyme`)

**Herramienta:** UFW (*Uncomplicated Firewall*)

**Rama de trabajo:** `feature/servidor-web-y-bd`

## Preparación de la rama

Verifiqué que seguía situado en mi rama de trabajo antes de aplicar y documentar las reglas de red:

```bash
git checkout feature/servidor-web-y-bd
```

## 1. Configuración de reglas y activación de UFW

Configuré UFW estableciendo una política restrictiva por defecto: bloqueé todo el tráfico entrante (`ufw default deny incoming`) y permití el tráfico saliente (`ufw default allow outgoing`). A continuación, habilité únicamente los puertos estrictamente necesarios para el funcionamiento y administración del servidor: **SSH (22)** para no perder el acceso remoto, **HTTP (80)** y **HTTPS (443)** para el servidor web. Finalmente, activé el firewall con `ufw enable`, comprobé el estado de las reglas con `ufw status verbose` y dejé todo documentado en `firewall.md`.


```bash
git add infraestructura-pyme/docs/04-instalacion/firewall.md
git commit -m "feat(seguridad): configurar reglas basicas de UFW y documentar puertos abiertos"
```

## Subida de cambios y Pull Request

Por último, subí el commit a la rama remota para incluir la documentación del firewall en el Pull Request hacia `main`:

```bash
git push -u origin feature/servidor-web-y-bd
```

<<<<<<< HEAD
## Reglas UFW
- Permitir SSH solo desde IP de la oficina: `ufw allow from 192.168.1.0/24 to any port 22`
=======
## Configuración de firewall con UFW
- `ufw default deny incoming`
- `ufw allow 22/tcp`   # SSH para administración
- `ufw allow 80,443/tcp`  # Web
- `ufw enable`
>>>>>>> c990e0c (Configuracion firewall)
