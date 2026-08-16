# Anatomía de un despliegue

Qué pasa exactamente cuando escribes `orbit deploy mi-web`, y por qué está hecho así.

## El árbol de una app

```
/srv/apps/mi-web/
├── cache/       clon de git reutilizado: los deploys son incrementales
├── releases/    20260805-041230/  20260804-235018/  …
├── shared/
│   └── .env     variables persistentes, symlinkeadas a cada release
└── current  ->  releases/20260805-041230
```

## Los pasos

1. **Actualizar el clon** en `cache/`. Se reutiliza, así que el segundo despliegue no vuelve a bajarse el repositorio entero.
2. **Copiar a una release nueva**, con nombre de marca temporal.
3. **Compilar ahí dentro**, en la carpeta nueva. La que está sirviendo no se toca.
4. **Enlazar lo compartido**: el `.env` y lo que viva en `shared/`.
5. **Mover el symlink `current`** a la release nueva. Este es el único paso que cambia lo que ve un visitante, y es atómico.
6. **Reiniciar el servicio** si la app tiene proceso.
7. **Validar y recargar nginx**, con `nginx -t` antes de recargar.

**Si algo falla antes del paso 5, no ha pasado nada.** La web anterior sigue sirviendo y no se ha enterado. Ese es el principio entero: fallar antes de tocar producción.

## El health check y el rollback

Si la app tiene proceso, arrancar no basta: Orbit espera a que **responda**. Si arranca y no contesta, vuelve sola a la release anterior.

La distinción cuesta de aprender y es la que separa un despliegue bueno de uno que anuncia un éxito que no ha ocurrido: `is-active` dice que el proceso existe, no que la app funcione. Con `Restart=always`, una app que arranca y se muere en bucle da `is-active` igual que una sana — lo que las separa es el contador de reinicios.

## El reinicio sin corte

Para apps con proceso, la release nueva arranca como **unidad puente en otro puerto** y el proceso viejo no se retira hasta que la nueva responde. Una release rota ya no toca producción.

> Detalle medido en un servidor de verdad: `systemctl reload nginx` vuelve cuando entrega la señal, **no cuando el cambio está aplicado**. Parar el proceso viejo justo después daba una o dos respuestas 502 por despliegue. Está resuelto, y explica por qué hay una espera que parece de más.

## Qué se recupera solo

Orbit conoce algunos fallos de build y los arregla, reintenta una vez y se lo apunta para la próxima:

- **pnpm bloqueando los scripts** de `esbuild` y compañía (`ERR_PNPM_IGNORED_BUILDS`)
- **Un lockfile que no cuadra** con el `package.json`
- **Un build sin memoria**

Cuando no sabe arreglarlo, al menos lo explica: qué paso falló, con qué salida y cuál es el siguiente comando.

## Dónde está cada cosa

```
/usr/local/bin/orbit                  la herramienta
/etc/orbit/orbit.conf                 configuración global (incluido el idioma)
/etc/orbit/apps/<app>.conf            configuración de cada web, 16 líneas
/etc/orbit/cloudflare.ini             token de Cloudflare, sólo root
/srv/apps/<app>/                      código, releases y datos compartidos
/etc/nginx/sites-available/orbit-*    vhosts generados
/etc/systemd/system/orbit-*.service   servicios de las apps
/var/backups/orbit/                   copias de las bases de datos
/var/log/orbit/orbit.log              historial de despliegues
```

Todo texto plano. Nada binario, nada de estado oculto, ningún formato que sólo Orbit sepa leer.

## Aislamiento

Cada app tiene **su propio usuario de sistema**, y las de PHP **su propio pool de php-fpm** — que es lo que de verdad lo cierra en PHP, porque sus páginas no las ejecuta la app sino php-fpm.

El que trae el código (el *fetcher*, con git, `gh` y las credenciales) sigue siendo `deploy`; el que compila es el usuario de la app.

Las apps creadas antes de esto se migran con `orbit isolate <app>`.

## Los siete principios

Lo que explica casi todas las decisiones de arriba:

1. **Despliega repositorios de git, y nada más.** Nunca aplicaciones que se modifican a sí mismas. Manda sobre las demás.
2. **Sin demonios residentes.** Un temporizador de systemd que llama a `orbit` sí; un proceso escuchando en un puerto, no.
3. **Si Orbit desaparece, el servidor sigue funcionando.**
4. **Fallar antes de tocar producción.**
5. **Todo legible con `cat`.**
6. **Sin dependencias nuevas** salvo justificación fuerte.
7. **Seguro por defecto.** No hay un modo inseguro más cómodo.

El razonamiento completo, con los bugs que hay detrás de cada uno, está en [`docs/ARCHITECTURE.md`](https://github.com/davabe/orbit/blob/main/docs/ARCHITECTURE.md).
