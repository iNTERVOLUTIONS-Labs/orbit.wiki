# Primeros pasos

De un VPS recién creado a una web con HTTPS. Unos 15 minutos, casi todos esperando al instalador.

> Esta página es el camino corto. El paso a paso con todas las comprobaciones está en [`docs/INSTALL.md`](https://github.com/davabe/orbit/blob/main/docs/INSTALL.md).

## Lo que necesitas antes de empezar

- **Un VPS con Ubuntu 24.04 LTS o Debian 12**, recién creado. 1 GB de RAM es el mínimo; con 2 GB o más vas tranquilo si compilas Next en el servidor.
- **Un dominio** con el DNS apuntando a la IP del servidor.
- **Acceso root o sudo** por SSH.
- **Cuenta de Cloudflare**: opcional, pero muy recomendada. Es lo que permite emitir el certificado por DNS-01, que funciona con el proxy naranja activado.

## 1 · Instalar

```bash
git clone https://github.com/intervolutions/orbit.git
cd orbit
sudo bash install.sh
```

Entre 5 y 10 minutos. Instala nginx, Node 22 con pnpm, PostgreSQL, PHP FPM, Python, Certbot, GitHub CLI, UFW y fail2ban. En Debian se adapta solo: PHP 8.2 en vez de 8.3, y los paquetes que allí no vienen de serie.

El instalador habla el idioma de tu sistema, en español o inglés.

## 2 · Conectar las cuentas

```bash
orbit github      # abre el flujo web de GitHub CLI
orbit cf-token    # guarda el token de Cloudflare
```

`orbit github` sólo hace falta para repositorios privados. `orbit cf-token` pide un token con permiso de edición de zona DNS; se guarda en `/etc/orbit/cloudflare.ini`, legible sólo por root.

## 3 · Apuntar el dominio

En Cloudflare, un registro `A` con la IP del servidor. Con el proxy naranja activado si quieres: el método DNS-01 funciona igual, que es precisamente por lo que Orbit lo usa.

## 4 · Desplegar la primera web

```bash
orbit new
```

El asistente te pregunta, en este orden:

1. **Qué repositorio.** Sale la lista de tu GitHub; también puedes pegar una URL.
2. **Qué dominio.** Si escribes un subdominio, no te añade `www`.
3. **Cómo se compila y cómo se sirve.** Orbit lo detecta leyendo tu proyecto — ver [Stacks soportados](Stacks-soportados) — y te enseña lo que ha decidido para que lo confirmes o lo cambies.
4. **Si necesita base de datos.** Crea el rol y la base de PostgreSQL y te pone la variable en el `.env`.
5. **Si emite certificado.**

Al terminar, la web está sirviendo.

### Sin asistente

Todo dato se puede pasar por argumento, y `--yes` acepta los valores por defecto sin leer de la entrada:

```bash
orbit new --repo usuario/mi-web --domain mi-web.com --yes
```

Útil para automatizar. `orbit new --help` lista todas las banderas.

## 5 · Asegurar el SSH

El paso que más se salta la gente y el que más duele saltarse. Está desarrollado en [INSTALL §Paso 8](https://github.com/davabe/orbit/blob/main/docs/INSTALL.md): clave en vez de contraseña, deshabilitar el acceso de root por contraseña y, si mueves sshd de puerto, comprobar que el cortafuegos abre **el tuyo**.

> Cuidado con `ufw allow OpenSSH`: ese perfil declara el puerto 22 a pelo. En un servidor con sshd en otro puerto te abre el 22 y tapa el tuyo, sin dar un solo error, y te enteras al reconectar. Orbit ya no lo usa; si lo haces a mano, pregúntale al servicio en qué puerto está de verdad.

## 6 · Comprobar

```bash
orbit doctor    # diagnóstico completo; con --fix aplica los arreglos seguros
orbit list      # tabla con todas las apps
orbit status    # salud del servidor
```

## Y a partir de aquí

```bash
orbit deploy mi-web              # actualizar
orbit autodeploy enable mi-web   # que se actualice sola al hacer push
orbit watch enable               # vigilancia cada minuto
orbit notify setup               # avisos por Telegram, Discord, webhook o correo
```

Sigue por [Recetas](Recetas) para las tareas del día a día.
