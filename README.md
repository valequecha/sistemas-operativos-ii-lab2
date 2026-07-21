# Laboratorio 2: WordPress con HAProxy, Redis y tolerancia a fallos

Laboratorio de Sistemas Operativos II realizado en Ubuntu 24.04 sobre WSL2. Se despliega WordPress con dos réplicas Apache/PHP, balanceo de carga mediante HAProxy, MariaDB, Redis y almacenamiento compartido.

## Arquitectura

```mermaid
flowchart TD
    U["Usuario"] -->|"localhost:803"| H["HAProxy"]
    H --> W1["web1"]
    H --> W2["web2"]
    W1 --> DB[("MariaDB")]
    W2 --> DB
    W1 --> R[("Redis")]
    W2 --> R
    W1 --> F["/home/orh"]
    W2 --> F
```

HAProxy distribuye las solicitudes mediante `roundrobin`. Las dos réplicas comparten la base de datos, Redis, los archivos de WordPress y la configuración de autenticación.

## Componentes

| Componente | Función |
|---|---|
| HAProxy 3.2 | Balanceo de carga y comprobaciones de salud |
| web1 | Primera réplica de Apache y PHP 8.3 |
| web2 | Segunda réplica de Apache y PHP 8.3 |
| MariaDB 11.4 | Persistencia principal de WordPress |
| Redis 7.4 | Caché de objetos y sesiones PHP de plugins |
| `/home/orh` | Bind mount compartido con los archivos de WordPress |

## Identidades de Linux

El usuario `orh` es propietario de los archivos de WordPress:

```text
uid=1003(orh) gid=1003(orh)
```

Dentro de ambos contenedores, `www-data` se ajusta dinámicamente a:

```text
uid=1003(www-data) gid=1003(www-data)
```

Linux utiliza los números de UID y GID para comprobar permisos. Por ello, los archivos creados por Apache/PHP aparecen en Ubuntu como propiedad de `orh:orh`.

## Estructura del repositorio

```text
.
├── .env
├── ANALISIS.md
├── README.md
├── compose.yaml
├── evidencias/
│   ├── capturas/
│   └── archivos de salida
├── haproxy/
│   └── haproxy.cfg
└── web/
    ├── Dockerfile
    ├── docker-entrypoint.sh
    └── redis-session.ini
```

Los archivos de WordPress no se almacenan en GitHub. Permanecen en `/home/orh`, como requiere el laboratorio.

## Requisitos

- Ubuntu 24.04 en WSL2.
- Docker Engine.
- Docker Compose.
- Usuario `cmendez` con acceso administrativo a Docker.
- Usuario `orh` con UID/GID `1003:1003`.
- Puertos `803` y `8404` disponibles.

## Construcción y despliegue

Desde la raíz del repositorio:

```bash
docker compose config
docker compose build --no-cache web1 web2
docker compose up -d
docker compose ps
```

Servicios públicos:

- WordPress: <http://localhost:803>
- Estadísticas de HAProxy: <http://localhost:8404/stats>

MariaDB y Redis no publican puertos en el host; solamente están disponibles dentro de la red Docker `webnet`.

## Instalación de WordPress

La conexión utilizada por WordPress es:

| Campo | Valor |
|---|---|
| Base de datos | `mi_base_de_datos` |
| Usuario | `usuario` |
| Contraseña | `password` |
| Servidor | `mariadb` |
| Prefijo | `wp_` |

Antes de que exista `wp-config.php`, `/wp-login.php` responde con una redirección. Para realizar la instalación inicial se comenta temporalmente esta línea de `haproxy.cfg`:

```haproxy
# http-check expect status 200
```

Después de instalar WordPress se restaura:

```haproxy
http-check expect status 200
```

La configuración final conservada en este repositorio utiliza la comprobación estricta con estado `200`.

## Redis

Redis utiliza dos bases lógicas:

- Base `0`: caché de objetos de WordPress.
- Base `1`: sesiones PHP de plugins que utilizan `session_start()`.

WordPress Core no depende normalmente de sesiones PHP para mantener la autenticación. La continuidad del inicio de sesión se obtiene al compartir la URL, cookie, base de datos, archivos, `wp-config.php`, claves y salts.

## Comprobación del balanceo

```bash
for i in $(seq 1 10); do
    printf "Solicitud %02d: " "$i"

    curl -sI \
      -H 'Connection: close' \
      "http://localhost:803/?probe=$i" \
    | awk -F': ' '
        tolower($1) == "x-backend" {
            gsub("\r", "", $2);
            print $2
        }
      '
done
```

El resultado alterna entre `web1` y `web2`.

## Pruebas de tolerancia a fallos

Detener y restaurar la primera réplica:

```bash
docker compose stop web1
curl -sI http://localhost:803/ | grep -i x-backend
docker compose start web1
```

Detener y restaurar la segunda réplica:

```bash
docker compose stop web2
curl -sI http://localhost:803/ | grep -i x-backend
docker compose start web2
```

Al detener una réplica, HAProxy la retira de la rotación y utiliza la réplica saludable. La sesión de WordPress permanece activa porque ambas réplicas comparten el estado necesario.

## Evidencias

| Evidencia | Archivo |
|---|---|
| Estado inicial de los contenedores | [docker-compose-ps](evidencias/01-docker-compose-ps.txt) |
| Identidad de `web1` | [identidad-web1](evidencias/02-identidad-web1.txt) |
| Identidad de `web2` | [identidad-web2](evidencias/03-identidad-web2.txt) |
| Propiedad del bind mount | [propiedad-bind-mount](evidencias/04-propiedad-bind-mount.txt) |
| Diez solicitudes balanceadas | [balanceo](evidencias/05-balanceo-10-solicitudes.txt) |
| Redis conectado | [captura de Redis](evidencias/capturas/redis-conectado.png) |
| Ambos backends activos | [HAProxy UP](evidencias/capturas/haproxy-ambos-up.png) |
| `web1` detenido | [salida](evidencias/07-web1-detenido.txt) / [captura](evidencias/capturas/haproxy-web1-down.png) |
| Sesión activa mediante `web2` | [captura](evidencias/capturas/sesion-activa-con-web1-detenido.png) |
| `web2` detenido | [salida](evidencias/09-web2-detenido.txt) / [captura](evidencias/capturas/haproxy-web2-down.png) |
| Sesión activa mediante `web1` | [captura](evidencias/capturas/sesion-activa-con-web2-detenido.png) |
| Estado final | [contenedores](evidencias/11-estado-final-contenedores.txt) |
| Propiedad de WordPress | [muestra](evidencias/12-propiedad-wordpress.txt) |
| Verificación de propietarios | [resultado](evidencias/13-verificacion-propietarios.txt) |

## Análisis técnico

Las respuestas a las 16 preguntas se encuentran en [ANALISIS.md](ANALISIS.md).

## Alcance

La redundancia se aplica únicamente a la capa web. El host, Docker Engine, HAProxy, MariaDB, Redis y el almacenamiento local continúan siendo puntos únicos de fallo. Por tanto, el laboratorio demuestra balanceo de carga y tolerancia al fallo de una réplica web, pero no alta disponibilidad integral.
