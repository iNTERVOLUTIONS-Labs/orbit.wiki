# Referencia de comandos

Salida de `orbit --help` en la v1.3.6, ordenada y anotada. Sin comando, `orbit` abre el menú interactivo.

> **Cuando el subcomando y el nombre de tu app coinciden, gana el subcomando.** Si tu app se llama `status`, escríbelo entero: `orbit maintenance status status`.

## Despliegue

| Comando | Qué hace |
|---|---|
| `new` | Asistente para añadir una web nueva |
| `deploy [app] [--pick]` | `git pull` + build + reinicio + nginx |
| `deploy [app] --pr <n>` | Despliega un pull request **sin fusionarlo** |
| `deploy [app] --ref <x>` | Despliega un commit o una rama concretos |
| `deploy --all [--if-changed]` | Todas de una pasada, con resumen al final |
| `autodeploy enable\|disable\|status <app>` | Desplegar sola cuando avance la rama |
| `autodeploy every <min>` | Cada cuánto se mira el remoto |
| `queue enable\|disable\|run\|status <app>` | Cola de Laravel por temporizador |
| `queue every <min>` | Cada cuánto se vacía la cola |
| `env get\|set\|unset\|list <app> [CLAVE] [valor]` | Variables de entorno desde un script |
| `maintenance on\|off\|edit\|status [app] ["motivo"]` | Página de aviso con código 503 |
| `clone <app> [nuevo]` | Duplicar una app para montar un staging |
| `rollback [app] [release]` | Volver a una versión anterior |
| `list` | Tabla con todas las apps |
| `info [app]` | Detalle de una app |
| `top [--once]` | Panel en vivo: CPU, memoria y peticiones por app |
| `metrics [app]` | Histórico: cuánto tardan los builds, cuántos fallaron |
| `traffic [app] [--since 24h]` | Quién visita, del log de nginx: sin cookies ni JS |

## Día a día

| Comando | Qué hace |
|---|---|
| `logs [app] [--since 1h] [--lines 200] [--nginx]` | Logs en vivo, o una ventana concreta |
| `restart\|start\|stop [app]` | Control del servicio |
| `env [app]` | Editar el `.env` |
| `exec <app> [comando]` | Ejecutar algo con el entorno de la app. Sin comando, abre shell |
| `migrate [app] [--yes]` | Migraciones, enseñando el plan antes |
| `redirect add\|list\|rm [app]` | Redirecciones de ruta o de dominio entero |
| `port [app] [puerto]` | Cambiar el puerto interno. Sin número, coge uno libre |
| `isolate [app]` | Darle su propio usuario de sistema. Las nuevas ya nacen así |
| `init [dir] [--force]` | Escribir un `orbit.json` con lo detectado |
| `domain [app]` | Cambiar dominios |
| `remove [app] [-y] [--purge]` | Eliminar. `--purge` borra también sus datos |

## Infraestructura

| Comando | Qué hace |
|---|---|
| `ssl [app]` | Certificado de Let's Encrypt |
| `db create\|list\|backup\|shell` | PostgreSQL |
| `backup [app]\|--all\|list` | Copia de configuración, `.env`, subidas y base de datos |
| `restore <fichero>\|--all` | Devolver una copia a su sitio, o el servidor entero |
| `github` | Conectar la cuenta de GitHub |
| `cf-token` | Guardar el token de Cloudflare |
| `cf-update` | Refrescar los rangos de IP de Cloudflare |
| `firewall status\|lock\|unlock` | `lock` deja 80 y 443 sólo para rangos de Cloudflare |
| `watch enable\|disable\|status\|history\|once` | Vigilancia por temporizador de systemd |
| `notify status\|setup\|test` | Avisos por Telegram, Discord, webhook o correo |
| `lang [código]` | Idioma en el que habla Orbit |
| `nginx-rebuild` | Regenerar todos los vhosts |
| `status` | Salud del servidor |
| `doctor [--fix]` | Diagnóstico. Con `--fix`, aplica los arreglos seguros |

## Los dos modos

| Modo | Comportamiento |
|---|---|
| `orbit …` | **Sencillo.** Decide por ti y pregunta lo justo |
| `orbit --eva …` | **EVA** (Extra-Vehicular Activity): sale de la nave sin asideros. No decide nada solo — te enseña los scripts del `package.json`, los PRs y los commits, y deja escribir el comando que quieras en cada paso |

## Para scripts

| Bandera | Qué hace |
|---|---|
| `--json` | Salida legible por máquina en `list`, `info`, `status`, `doctor`, `top`, `version`, y en `env list`, `db list`, `redirect list` y `watch status` |
| `--lang <código>` | Idioma sólo para esa orden |
| `orbit new --yes …` | Crear una app sin preguntar nada |
| `orbit rollback <app> <release>` | Sin selector |
| `orbit remove <app> -y` | Sin confirmaciones interactivas |

**El contrato `--json` es estable**: los campos se añaden, nunca se renombran. Se puede depender de ellos.

Con `--json`, por stdout no sale nada que no sea el JSON. Y una colección vacía significa «no hay», nunca «no he podido preguntar»: si el dato no se puede obtener, aborta con error por stderr dejando stdout limpio.

## El idioma

Orbit habla español e inglés, y elige según el idioma del sistema. `orbit lang <código>` lo fija; `orbit --lang en <comando>` lo cambia sólo para esa orden.
