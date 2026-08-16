# Recetas

Tareas concretas, con el comando y lo que conviene saber antes de ejecutarlo.

## Desplegar sola al hacer push

```bash
orbit autodeploy enable mi-web
orbit autodeploy every 5          # cada cuánto se mira el remoto
```

Sin webhooks y sin abrir puertos: un temporizador de systemd pregunta si la rama ha avanzado. Si un commit rompe el build, la web anterior sigue sirviendo y el fallo queda anotado.

> Un autodespliegue fallido deja `orbit-autodeploy.service` en `failed`, **y es deliberado**: es el aviso de que el automático no funciona. La pasada siguiente lo pone en verde sola. Al desactivarlo, `autodeploy disable` lo limpia, porque ya no queda nada que pueda hacerlo.

## Probar un PR sin fusionarlo

```bash
orbit deploy mi-web --pr 42
orbit deploy mi-web --ref v1.2.0     # o un commit, o una rama
```

Para volver a la rama de siempre, un `orbit deploy mi-web` normal.

## Montar un staging

```bash
orbit clone mi-web staging
```

Duplica la app con su propia base de datos copiada. **La copia nace en mantenimiento**, para que no la indexe nadie mientras la ajustas.

Si el staging no arranca, casi siempre es el `.env`: la copia trae las variables de producción, y algunas no valen en otro dominio.

## Volver atrás

```bash
orbit rollback mi-web              # selector de releases
orbit rollback mi-web 20260804-235018
```

Mover el symlink y reiniciar. Segundos, no minutos.

## Bajar la web a propósito

```bash
orbit maintenance on mi-web "Migrando la base de datos"
orbit maintenance edit mi-web      # la página es tuya
orbit maintenance off mi-web
```

Se sirve con **código 503**, no con un 200 — para que Google no indexe la página de aviso como si fuera tu web.

Durante los despliegues largos se pone sola.

> Si pones el mantenimiento y la web sigue sirviendo, mira que estés apuntando a la app correcta: `orbit maintenance status <app>`.

## Variables de entorno

```bash
orbit env mi-web                          # editor
orbit env set mi-web CLAVE 'valor'        # desde un script
orbit env get mi-web CLAVE
orbit env list mi-web --json
```

**Los cambios no reinician nada por defecto.** Un `orbit restart mi-web` después, o el despliegue siguiente.

> Dos trampas que cuestan una tarde. La primera: un valor con `$` **va en comillas simples**, o bash lo expande al cargar el fichero (`'p$assw0rd'`, no `"p$assw0rd"`). La segunda: en Laravel, `config:cache` —que Orbit ejecuta en cada despliegue— hace que **el `.env` no se lea en tiempo de ejecución**, así que un `env set` no cambia nada hasta el despliegue siguiente.

## Migraciones

```bash
orbit migrate mi-web          # enseña el plan y pregunta
orbit migrate mi-web --yes    # sin preguntar, para scripts
```

**Nunca se ejecutan solas en un despliegue.** Una migración destructiva en un despliegue automático es una forma excelente de perder datos.

En Laravel te enseña el SQL exacto, sentencia a sentencia, antes de tocar nada.

## Ejecutar algo dentro de la app

```bash
orbit exec mi-web php artisan tinker
orbit exec mi-web                        # sin comando, abre shell
```

Con el `.env` cargado, en el directorio de la release activa y como el usuario de la app.

No sirve para procesos largos: para eso están las unidades de systemd y `orbit queue`.

## Colas de Laravel

```bash
orbit queue enable mi-web
orbit queue every 1
orbit queue status mi-web
```

Por temporizador, con el ciclo limitado por el intervalo y el límite repartido entre las apps de la pasada. Sin demonio.

> Si `QUEUE_CONNECTION` no está en tu `.env`, **no significa que no haya cola**: desde Laravel 11 el valor por defecto del framework es `database`. Una clave ausente en un `.env` no es un «no», es «pregúntale al framework».

## Redirecciones

```bash
orbit redirect add mi-web /precios /pricing
orbit redirect add mi-web '/blog/*' '/noticias/*'        # comodín
orbit redirect add mi-web '~^/p/(\d+)$' '/producto/$1'   # regex
orbit redirect add viejo.com https://nuevo.com           # dominio entero
orbit redirect list mi-web
```

301 por defecto. Sobreviven a `orbit deploy` y a `orbit nginx-rebuild`.

## Copias de seguridad

```bash
orbit backup mi-web
orbit backup --all
orbit backup list
orbit restore /var/backups/orbit/mi-web-20260810.tar.gz
orbit restore --all                # servidor entero
```

Copia configuración, `.env`, subidas y base de datos. **El código no se copia, y es a propósito**: está en git, que es donde debe estar.

Una copia que vive en el mismo disco que los datos no es una copia: sácalas del servidor. Y `orbit backup verify` comprueba que lo que hay dentro es lo que dice llevar.

## Vigilancia y avisos

```bash
orbit watch enable
orbit watch status
orbit watch history
orbit notify setup       # Telegram, Discord, webhook o correo
orbit notify test        # prueba canal a canal
```

Cada minuto: que cada app con proceso responda en su puerto, que nginx, PostgreSQL y php-fpm estén vivos, que el disco no pase del umbral, que ningún certificado caduque en menos de diez días y que la memoria no esté en zona crítica.

**Con freno**: si una app se ha reiniciado tres veces en diez minutos, deja de intentarlo, la marca como caída y avisa. Un vigilante que reinicia en bucle una app rota es peor que no tener vigilante.

## Ver qué pasa

```bash
orbit top                        # panel en vivo
orbit traffic mi-web --since 24h # quién visita, del log de nginx
orbit metrics mi-web             # cuánto tardan los builds
orbit logs mi-web --since 1h
orbit logs mi-web --nginx
```

`orbit traffic` sale del log de nginx: **sin cookies y sin JavaScript**.

`orbit metrics` enseña la **mediana** y no la media, porque un build que una vez tardó 400 s no describe ningún despliegue real. Y se calla la tendencia con menos de seis builds: dos datos no son una tendencia, y fingirla es peor que no tenerla.

## Cerrar el servidor a Cloudflare

```bash
orbit firewall lock      # 80 y 443 sólo desde rangos de Cloudflare
orbit cf-update          # refrescar esos rangos
orbit firewall unlock
```
