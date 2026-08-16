# Orbit

**Despliega tus webs en tu propio VPS con un comando.** Un solo script de Bash sobre nginx, systemd, PostgreSQL y php-fpm. Sin demonios, sin base de datos de control, sin panel web que mantener.

```bash
orbit new
```

Eliges un repo de tu GitHub, escribes el dominio, y en un par de minutos la web está online con su certificado. A partir de ahí, cada actualización es `orbit deploy mi-web`.

## Por dónde empezar

| Si quieres… | Ve a |
|---|---|
| Montarlo desde un VPS vacío | [Primeros pasos](Primeros-pasos) |
| Saber qué comando hace qué | [Referencia de comandos](Referencia-de-comandos) |
| Comprobar si tu proyecto encaja | [Stacks soportados](Stacks-soportados) |
| Entender qué pasa al desplegar | [Anatomía de un despliegue](Anatomia-de-un-despliegue) |
| Resolver una tarea concreta | [Recetas](Recetas) |
| Arreglar algo que va mal | [Cuando algo va mal](Cuando-algo-va-mal) |
| Decidir si es la herramienta correcta | [Preguntas frecuentes](Preguntas-frecuentes) |

## Qué resuelve

Tienes un VPS de cinco euros al mes con recursos de sobra y varias webs pequeñas. Cada vez que publicas una se te va la tarde entre configurar nginx a mano, recordar cómo iba certbot, escribir una unidad de systemd y confiar en que el build no tumbe la versión que ya funcionaba.

Orbit automatiza exactamente eso, y nada más.

## Lo que lo distingue

- **Despliegues atómicos.** Cada versión va a su carpeta y sólo al final se mueve un symlink. Si el build falla, la web anterior ni se entera.
- **Rollback automático.** Si la app arranca pero no responde al health check, vuelve sola a la versión anterior.
- **Sin webhooks ni puertos abiertos.** El autodespliegue es un temporizador que pregunta si la rama ha avanzado.
- **Todo legible con `cat`.** La configuración de cada app son 16 líneas de texto. Si Orbit desapareciera mañana, el servidor seguiría funcionando: lo que genera son vhosts de nginx, unidades de systemd y certificados de certbot, todo estándar.
- **Se vigila solo.** Un temporizador comprueba cada minuto que todo responde, reinicia lo que se cae y avisa por Telegram, Discord, webhook o correo. Con freno: si una app se reinicia tres veces en diez minutos, se rinde y lo dice.

## Dónde vive la verdad

Este wiki es la capa de orientación: te lleva rápido al sitio correcto y resuelve tareas concretas. **La documentación de referencia vive en el repositorio**, se actualiza en el mismo PR que el código y manda sobre lo que leas aquí:

| Documento | Qué contiene |
|---|---|
| [`docs/INSTALL.md`](https://github.com/davabe/orbit/blob/main/docs/INSTALL.md) | Instalación paso a paso, los ocho pasos con sus comprobaciones |
| [`docs/USAGE.md`](https://github.com/davabe/orbit/blob/main/docs/USAGE.md) | Referencia completa de uso, 1.700 líneas |
| [`docs/ARCHITECTURE.md`](https://github.com/davabe/orbit/blob/main/docs/ARCHITECTURE.md) | Cómo está construido y **por qué**. Casi toda decisión rara tiene un bug detrás |
| [`docs/TROUBLESHOOTING.md`](https://github.com/davabe/orbit/blob/main/docs/TROUBLESHOOTING.md) | 40 síntomas concretos con su causa y su arreglo |
| [`docs/DEVELOPMENT.md`](https://github.com/davabe/orbit/blob/main/docs/DEVELOPMENT.md) | Para tocar el código: principios, trampas de Bash, lo que las pruebas no ven |
| [`ROADMAP.md`](https://github.com/davabe/orbit/blob/main/ROADMAP.md) | Lo planificado y, más importante, **Fuera de alcance** |

## Estado

Versión **1.3.6**. Ubuntu 24.04 LTS y Debian 12, los dos instalados de principio a fin en máquinas de verdad. 32 suites de pruebas, 2.528 comprobaciones. Licencia MIT.
