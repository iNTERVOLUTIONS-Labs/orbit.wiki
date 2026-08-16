# Stacks soportados

Orbit lee tu proyecto y decide cómo compilarlo y cómo servirlo. No hay que declarar nada.

## Cómo decide

Hay dos modos de servir, y la diferencia importa:

- **Estático** — nginx sirve ficheros del disco. No hay proceso, no hay puerto, no hay nada que reiniciar.
- **Proceso** — una unidad de systemd escuchando sólo en `127.0.0.1`, con nginx delante haciendo de proxy.

PHP es un tercer caso: va por socket a php-fpm, con un pool propio por app.

## La tabla

| Detecta | Modo | Cómo se sirve |
|---|---|---|
| `next` | proceso | Node en puerto interno, `/_next/static` servido por nginx |
| `next` con `output: 'export'` | estático | Ficheros de `out/` |
| `astro` | estático | Ficheros de `dist/` |
| `astro` + `@astrojs/node` | proceso | Proxy a `dist/server/entry.mjs` |
| `nuxt` | proceso | Proxy a `.output/server/index.mjs` |
| `vite` | estático SPA | `dist/`, con fallback a `index.html` |
| `react-scripts` | estático SPA | `build/` |
| `@sveltejs/kit` + `adapter-node` | proceso | `node build`, con el puerto por variable |
| `@sveltejs/kit` + `adapter-static` | estático | Ficheros de `build/` |
| `@react-router/serve` o `@remix-run/serve` | proceso | Remix y React Router 7, con su propio `start` |
| React Router con `ssr: false` | estático SPA | `build/client` |
| `@angular/core` | estático SPA | `dist/<proyecto>/browser`, leído de `angular.json` |
| `@angular/core` + `@angular/ssr` | proceso | `dist/<proyecto>/server/server.mjs` |
| `hugo.toml` | estático | `hugo --minify` a `public/` |
| `@11ty/eleventy` | estático | Ficheros de `_site/` |
| `express` `fastify` `koa` `nest` `hono` | proceso | Proxy al puerto interno |
| `go.mod` + paquete `main` | proceso | `go build -trimpath`, binario por systemd |
| `deno.lock` o `deno.json` | proceso | `deno install --frozen`, caché en `shared/deno` |
| `bun.lock` + arranque con bun | proceso | `bun install --frozen-lockfile` |
| `bun.lock` con un framework | según el framework | Bun sólo como gestor de paquetes |
| `artisan` + `laravel/framework` | laravel | php-fpm con `public/` de docroot, `storage/` compartido |
| `composer.json` o un `.php` | php | php-fpm por socket |
| `manage.py` | proceso | Django: venv, `collectstatic`, `/static/` y `/media/` desde nginx |
| `fastapi` | proceso | venv propio con uvicorn |
| `flask` | proceso | venv propio con gunicorn |
| `requirements.txt` `pyproject.toml` | proceso | venv propio, con pip, Poetry o uv |

## Toolchains que instalas tú

**Hugo, Go, Deno y Bun no los instala Orbit**, a propósito: son binarios que se mueven rápido y cada quien quiere su versión.

Ponlos donde los vea el `PATH` de las unidades de systemd — `/usr/local/bin` es el sitio seguro. Si los pones sólo en tu `$HOME`, el build funciona y el arranque falla.

> **Bun en un Xeon sin AVX2**: el binario por defecto muere con SIGILL. Necesitas su build `baseline`.

## Monorepos

Ningún stack tiene que estar en la raíz del repositorio. Orbit busca dentro y traduce las rutas solo.

El orden importa y es deliberado: **lo que hay en la raíz es el repositorio**, y sólo cuando la raíz no reconoce nada tiene sentido mirar dentro. Si no fuera así, un sitio estático con un `tools/pyproject.toml` al lado pasaría a ser una app de Python.

Detalle en [USAGE §Monorepos](https://github.com/davabe/orbit/blob/main/docs/USAGE.md).

## Una estática con PHP dentro

El caso del formulario de contacto. Si tu web estática lleva un `.php`, Orbit lo detecta y se lo pasa a php-fpm sin que dejes de tener un sitio estático.

Con una garantía que conviene conocer: **lo que suba un visitante no se ejecuta.** Las carpetas de subidas quedan sin intérprete, que es el agujero clásico de esta combinación.

## Si tu proyecto no encaja

El asistente te deja definir a mano el comando de build, el de arranque y la carpeta de salida. `orbit init` escribe un `orbit.json` en el proyecto con lo detectado, para que lo ajustes y viaje con el repositorio.

## Cuando no coincide nada

La rama de repuesto deja el sitio como estático sirviendo la raíz del repositorio. Para un sitio que es HTML eso es lo correcto; para cualquier otra cosa significa **publicar el código fuente y el `.env`**.

Ese camino ya avisa de lo que va a hacer. Si añades un stack nuevo al detector, la primera prueba que hay que escribir es qué pasa cuando no coincide nada: un despliegue que falla en voz alta es mucho mejor que uno que sale bien y enseña los secretos.
