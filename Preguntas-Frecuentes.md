# Preguntas frecuentes

## ¿Puedo instalar WordPress?

No, y no es una tarea pendiente.

Orbit despliega **tu repositorio de git**: lo compila, lo publica de forma atómica y te deja volver atrás. Una aplicación que se modifica a sí misma —que se actualiza desde su panel, instala plugins y escribe en su propio directorio— es incompatible con ese modelo, porque el despliegue siguiente borraría lo que ella misma escribió.

Soportarlo exigiría una segunda clase de aplicación, con docroot estable, sin build y con su propia copia de seguridad: un segundo producto dentro del primero. Para eso hay herramientas mejores.

## ¿Hay panel web?

No, y no lo va a haber.

`orbit` se auto-eleva a root y `orbit exec` ejecuta comandos arbitrarios. Un panel web encima de eso no sería un panel: sería una shell de root expuesta a internet, y es la clase de producto más atacada del hosting.

El estado en vivo se mira con `orbit top`. La interfaz con ratón es **Orbit Desktop**, un cliente aparte que corre en tu portátil y entra por SSH sin instalar nada en el servidor.

## ¿Sustituye a Docker?

No. Orbit compila en el propio host. Si tu proyecto ya está contenerizado, Orbit no te aporta gran cosa.

## ¿Escala a varios servidores?

Todavía no. Un servidor, un nginx. Está en el roadmap, pero no es hoy.

Si necesitas escalar horizontalmente u orquestar contenedores, necesitas Kubernetes o Nomad.

## ¿Los despliegues son sin corte?

Para las webs estáticas, sí: es mover un symlink.

Para apps con proceso, la release nueva arranca en otro puerto y la vieja no se retira hasta que la nueva responde. Queda un hueco de uno o dos segundos, y las peticiones en vuelo pueden verlo.

## ¿Necesito Cloudflare?

No, pero se nota. Con Cloudflare, los certificados se emiten por **DNS-01**, que funciona con el proxy naranja activado y renueva solo. Sin Cloudflare va por HTTP-01, que también funciona.

Y `orbit firewall lock` deja 80 y 443 accesibles sólo desde rangos de Cloudflare, que es una capa de seguridad barata.

## ¿Qué pasa si Orbit desaparece?

Nada. Todo lo que genera es estándar: vhosts de nginx, unidades de systemd, certificados de certbot, cron. Tu servidor sigue sirviendo exactamente igual.

Es el tercer principio del proyecto, y por eso no existe ningún formato propietario para algo que el sistema ya sabe hacer.

## ¿Corre algo permanentemente?

No. Orbit se ejecuta, hace su trabajo y termina.

El autodespliegue, el vigilante y las colas son **temporizadores de systemd que invocan `orbit`**: no son procesos vivos que Orbit tenga que mantener, es el sistema operativo llamando a un script.

## ¿Cuánta RAM hace falta?

1 GB es el mínimo. Con 2 GB o más vas tranquilo si compilas Next en el servidor — el build es lo que consume, no el servicio.

Probado en un VPS con 12 GB y 6 vCPU sirviendo varias webs a la vez.

## ¿Funciona en Debian?

Sí, Debian 12. El instalador se adapta solo: PHP 8.2 en vez de 8.3, y los paquetes que allí no vienen de serie.

Está instalado de principio a fin en una máquina Debian de verdad: los trece pasos, una app con proceso levantada por systemd, unattended-upgrades trayendo parches, y la máquina reiniciada y volviendo sola.

## ¿Y Windows Server?

No.

## ¿En qué idioma habla?

Español e inglés, según el idioma del sistema, sin configurar nada. `orbit lang <código>` lo fija y `orbit --lang en <comando>` lo cambia para una sola orden.

El español es el **idioma fuente**: la clave de traducción es la propia frase, así que un mensaje nuevo sin traducir sale en español y no rompe nada.

## ¿Puedo usarlo desde un script?

Sí. `--json` en `list`, `info`, `status`, `doctor`, `top`, `version`, `env list`, `db list`, `redirect list` y `watch status`. Los campos se añaden, nunca se renombran: puedes depender de ellos.

Y todo comando interactivo tiene su forma no interactiva: `orbit new --yes …`, `orbit remove <app> -y`, `orbit rollback <app> <release>`, `orbit migrate --yes`.

## ¿Está probado de verdad?

32 suites, 2.528 comprobaciones, y `make test-strict` se niega a dar por buena una tanda en la que alguna suite se haya saltado.

Además, lo que las pruebas no alcanzan se ha ejercido en servidores reales: los seis stacks con proceso, certbot con dominio real detrás de Cloudflare, el ciclo de copia y restauración con base de datos, y la máquina reiniciada de verdad en Ubuntu y en Debian.

El proyecto documenta sus propios fallos en [`CHANGELOG.md`](https://github.com/davabe/orbit/blob/main/CHANGELOG.md), incluidos los que costaron caro. Es la mejor forma de juzgar si te sirve.

## ¿Para qué NO debería usarlo?

Infraestructura crítica con SLA. Orbit está pensado para proyectos personales y negocios pequeños: un VPS, varias webs, un solo administrador.

## ¿Cómo contribuyo?

Lee [`CONTRIBUTING.md`](https://github.com/davabe/orbit/blob/main/CONTRIBUTING.md) y [`docs/DEVELOPMENT.md`](https://github.com/davabe/orbit/blob/main/docs/DEVELOPMENT.md). Lo esencial: Bash 5 con `set -Eeuo pipefail`, `shellcheck -S warning` limpio, cada cambio de comportamiento con su prueba, y cada PR sube el parche de versión.

Para cambios grandes, abre un issue antes: los principios son estrictos y sería una lástima que dedicaras un fin de semana a algo que no encaja.
