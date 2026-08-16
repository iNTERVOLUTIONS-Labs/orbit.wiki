# Cuando algo va mal

Índice por síntoma. El detalle de cada uno, con la causa y el arreglo, está en [`docs/TROUBLESHOOTING.md`](https://github.com/davabe/orbit/blob/main/docs/TROUBLESHOOTING.md).

## Empieza por aquí

```bash
orbit doctor           # diagnóstico completo
orbit doctor --fix     # aplica los arreglos seguros
```

`doctor` no arregla lo que no debe arreglarse. Si tú bajaste una web a mantenimiento, te lo dice **sin levantarla**: apagar la alarma no es apagar el fuego, y levantar una web que alguien bajó a propósito es peor que dejarla bajada.

## La web no responde

| Síntoma | Suele ser |
|---|---|
| **502 Bad Gateway** | El proceso no está escuchando donde nginx cree |
| **Cloudflare 521 «Web server is down»** | nginx caído, o el cortafuegos tapando el 443 |
| **ERR_TOO_MANY_REDIRECTS** | Doble redirección: Cloudflare en «Flexible» y Orbit forzando HTTPS |
| **Un dominio mío enseña la web de otra app** | Falta el vhost de ese dominio, o `server_name` no coincide |
| **Conexión cerrada, `curl` dice `000`** | El vhost no existe. Ni 404 ni 502: no hay nadie que conteste |
| **Le he puesto un subdominio y me añade `www`** | Se corrige en `orbit domain` |

## La app se reinicia sola

| Error | Causa |
|---|---|
| `EACCES` en `.cache/node/corepack` | `ProtectHome` tapa `/home`; el `HOME` que deduce systemd no se puede abrir |
| `EADDRINUSE` | Otro proceso en el puerto interno. `orbit port <app>` coge uno libre |
| Se rinde: «caída, me he rendido» | Tres reinicios en diez minutos. El freno del vigilante ha actuado |

## El build falla

| Error | Qué hacer |
|---|---|
| `ERR_PNPM_OUTDATED_LOCKFILE` | Orbit lo recupera solo; si no, regenera el lockfile |
| `ERR_PNPM_IGNORED_BUILDS` | Orbit lo arregla y reintenta una vez |
| «Module not found» o errores de PostCSS | Casi siempre `NODE_ENV` podando las devDependencies |
| Se queda sin memoria | Sube el swap o compila fuera |
| «No such file: requirements.txt» | El proyecto no está en la raíz. Ver monorepos |
| Faltan ficheros que sí están en tu máquina | Están en `.gitignore`: Orbit despliega lo que hay en git |

## Despliegues que no ocurren

| Síntoma | Mirar |
|---|---|
| **Hago push y no se despliega** | `orbit autodeploy status <app>` |
| **Ha dejado de desplegar y no dice nada** | Si Orbit no consigue preguntarle al remoto, lo cuenta pero no falla |
| **He cambiado una variable y la app no se entera** | Los cambios de `.env` no reinician nada por defecto |

## Django

| Síntoma | Causa |
|---|---|
| La web sale sin CSS | `collectstatic`, o `/static/` sin servir desde nginx |
| 400 Bad Request en todo | `ALLOWED_HOSTS` sin tu dominio |
| «attempt to write a readonly database» | SQLite en un directorio que la app no puede escribir |

## Datos y copias

| Síntoma | Causa |
|---|---|
| **Han desaparecido las imágenes que subieron los usuarios** | Estaban en la release, no en `shared/`. Lo que la app escribe va en `shared/` |
| **He restaurado y la app no arranca** | Suele ser el `.env` |
| **`orbit backup` dice que el hook ha fallado** | El hook del proyecto salió con error; la copia no se da por buena |

## Otros

| Síntoma | Causa |
|---|---|
| **«Orbit no está instalado» cuando sí lo está** | `PATH` sin `/usr/local/bin` |
| **nginx no arranca tras tocar algo** | `nginx -t` dice qué línea |
| **El certificado no se emite** | Token de Cloudflare, o el DNS aún sin propagar |
| **Se llena el disco** | Releases viejas y logs. `orbit doctor` lo cuenta |
| **`orbit top` no enseña CPU ni memoria** | La app no tiene proceso: no hay nada que medir |
| **`--json` dice que ese comando no tiene salida JSON** | Sólo la tienen los comandos listados en la referencia |
| **Un comando no encuentra mi app y me habla de subcomandos** | Tu app se llama como un subcomando. Nómbralo entero |

## Antes de abrir un issue

1. `orbit doctor` y pega la salida.
2. `orbit logs <app> --since 1h`.
3. Di la versión (`orbit --version`) y la distribución.

Y una regla que ahorra tiempo a todos: **antes de creerte una medición, comprueba qué marca en reposo.** Más de una vez el bug ha estado en la sonda y no en lo medido.
