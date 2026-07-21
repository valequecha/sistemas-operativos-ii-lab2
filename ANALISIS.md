# Análisis técnico

## 1. ¿Por qué es relevante que `www-data` tenga UID 1003 dentro de ambos contenedores?

Linux comprueba los permisos mediante UID y GID numéricos. Al utilizar `1003:1003` dentro de ambos contenedores, los procesos de Apache y PHP pueden trabajar con el bind mount `/home/orh`. Los archivos creados desde los contenedores aparecen en el host como propiedad de `orh:orh`.

## 2. ¿Qué ventaja ofrece ajustar el UID/GID en el `entrypoint`?

Permite utilizar la misma imagen con propietarios diferentes, cambiando únicamente las variables de entorno. Si el UID y GID se incorporaran como argumentos de construcción, la imagen quedaría asociada a una identidad particular y sería necesario reconstruirla para utilizar otros valores.

## 3. ¿Qué ocurriría si `web1` utilizara UID 33 y `web2` UID 1003?

Los dos servidores tendrían permisos distintos sobre el directorio compartido. `web2` podría trabajar como propietario, pero `web1` podría recibir errores de acceso o no podría crear y modificar archivos. También podrían generarse archivos con propietarios inconsistentes.

## 4. ¿Por qué Redis Object Cache no mantiene por sí solo el inicio de sesión nativo?

WordPress Core utiliza cookies de autenticación, claves criptográficas y tokens almacenados en la base de datos. Redis Object Cache acelera el acceso a objetos, pero no sustituye el mecanismo nativo de autenticación.

## 5. ¿Qué debe ser idéntico o compartido para validar la cookie?

Las réplicas deben compartir la misma URL pública, base de datos, archivos de WordPress, `wp-config.php`, prefijo de tablas, claves criptográficas y salts. El navegador también debe enviar la misma cookie mediante el dominio y puerto públicos.

## 6. ¿Qué diferencia existe entre balanceo de carga y alta disponibilidad?

El balanceo distribuye solicitudes entre varios servidores. La alta disponibilidad procura que el servicio continúe funcionando cuando falla un componente. Tener dos servidores web balanceados no garantiza alta disponibilidad si otros componentes siguen siendo únicos.

## 7. ¿Por qué la solución no es completamente tolerante a fallos?

Solamente se duplicó la capa web. WSL, Docker Engine, HAProxy, MariaDB, Redis y `/home/orh` continúan siendo puntos únicos de fallo.

## 8. ¿Qué ocurre si falla MariaDB?

Ambas réplicas pierden acceso al estado principal de WordPress. El sitio no puede consultar usuarios, publicaciones, configuraciones ni tokens y normalmente muestra un error de conexión con la base de datos.

## 9. ¿Qué ocurre si falla Redis?

La caché de objetos deja de estar disponible. Dependiendo de la configuración, WordPress puede consultar directamente MariaDB o presentar errores de caché. Si un plugin utiliza sesiones PHP almacenadas en Redis, esas sesiones pueden quedar inaccesibles. La autenticación nativa de WordPress no debería perderse únicamente por la caída de Redis, porque utiliza cookies, salts y tokens de la base de datos.

## 10. ¿Qué limitación presenta `/home/orh` en hosts distintos?

Un bind mount es local al host. En máquinas diferentes, cada ruta `/home/orh` tendría contenido independiente, lo que produciría diferencias en plugins, temas y medios. Sería necesario utilizar almacenamiento compartido, replicado o externo.

## 11. ¿Qué función cumplen `fall 1` y `rise 2`?

`fall 1` marca un backend como no disponible después de una comprobación fallida. `rise 2` exige dos comprobaciones consecutivas exitosas antes de reincorporarlo a la rotación.

## 12. ¿Por qué no se exponen MariaDB y Redis mediante `ports`?

Solo deben comunicarse con los servicios de la red interna `webnet`. No publicar sus puertos reduce la superficie de ataque y evita accesos directos desde el host o desde otras máquinas.

## 13. ¿Qué riesgo representa pertenecer al grupo `docker`?

Un usuario con acceso al socket de Docker puede iniciar contenedores privilegiados, montar archivos del host y obtener capacidades equivalentes a `root`. Por ello, el grupo `docker` debe considerarse un privilegio administrativo.

## 14. ¿Por qué podría fallar una solicitud en ejecución?

Una solicitud en curso mantiene una conexión con un backend específico. Si ese proceso o contenedor se detiene, la ejecución no puede transferirse automáticamente a la otra réplica. HAProxy puede dirigir las solicitudes posteriores al servidor saludable, pero la solicitud interrumpida puede requerir un reintento.

## 15. ¿Qué componentes deberían duplicarse?

Se deberían redundar los hosts, Docker Engine, HAProxy, MariaDB, Redis, almacenamiento, redes y mecanismos de acceso. También se necesitarían una IP virtual o balanceador redundante, copias de seguridad, monitoreo y recuperación.

## 16. ¿Cómo cambiaría en Docker Swarm o Kubernetes?

Las réplicas se definirían mediante servicios o deployments administrados por el orquestador. Se incorporarían reprogramación automática, escalamiento, comprobaciones de salud, secrets, configuración declarativa e ingress. El almacenamiento tendría que ser compartido o persistente, mientras que MariaDB y Redis requerirían soluciones redundantes apropiadas para cargas con estado.
