# V. Operación y administración

Operar contenedores no es solo “arrancarlos y ya”; es hacerse cargo del **ciclo de vida**, de la **observabilidad** y del **estado** que generan. La operación diaria parte de una idea sencilla: una imagen inmutable se convierte en un proceso de Linux, aislado por namespaces y gobernado por cgroups; alrededor, el runtime y sus herramientas aportan controles para crear, arrancar, detener, inspeccionar, registrar, limitar y, llegado el caso, eliminar con limpieza. Administrar bien significa que cada transición de estado sea predecible, que los datos que deben sobrevivir estén donde corresponde, que puedas ver con claridad qué está ocurriendo y que cualquier diagnóstico tenga puntos de apoyo concretos: logs, metadatos, métricas y eventos. Aunque aquí nos moveremos con Docker por su ubicuidad y con Podman por su enfoque sin daemon y soporte rootless, el modelo mental es el mismo: prepara una configuración, matériala en un contenedor, deja que el kernel ejecute el proceso con sus reglas y conserva señales suficientes para saber cómo se comporta. Con esa base podrás reproducir ejecuciones, automatizar despliegues, depurar con método y mantener tus máquinas limpias incluso cuando el volumen de contenedores crece.

---

## 4.1) Ciclo de vida de contenedores

El ciclo de vida comienza antes de que exista ningún proceso: empieza en la **configuración**. Cuando invocas `docker run` o `podman run`, en realidad estás definiendo un conjunto de parámetros que el runtime convertirá en un “plan de ejecución”: qué imagen usar, qué variables de entorno inyectar, qué directorio de trabajo establecer, qué puertos exponer, qué límites de CPU y memoria imponer, qué montajes crear y con qué usuario ejecutar. Ese plan se guarda como metadatos del contenedor, se prepara el sistema de archivos con UnionFS y, solo entonces, se lanza el proceso PID 1 dentro de su propio espacio de procesos. Si prefieres, puedes separar explícitamente la **creación** del contenedor del **arranque**: `create` escribe la configuración y deja el contenedor en estado “created”; `start` ejecuta el proceso cuando decidas. Esta separación permite, por ejemplo, conectar el contenedor a una red definida por ti, precargar archivos o revisar la configuración antes de dar vida al proceso.

En Docker, la creación sin arranque luce así. Primero defines el contenedor sin ejecutarlo, asignas nombre y puerto; luego lo pones a correr y verificas que está en ejecución. Puedes detenerlo con una orden clara y eliminarlo cuando ya no lo necesites.

```bash
docker create --name web -p 8080:80 nginx:1.25
docker start web
docker ps
docker stop web
docker rm web
```

Cuando usas `docker run`, haces “create + start” en un solo paso. Si además añades `-d`, el contenedor se va a segundo plano; si incluyes `-it`, abres una sesión interactiva con TTY, útil para procesos que esperan entrada humana. El siguiente ejemplo arranca un servidor HTTP simple, mapea un puerto del host y deja el proceso en segundo plano.

```bash
docker run -d --name http -p 8000:8000 python:3.12-slim python -m http.server 8000
```

Una vez que el proceso está vivo, la **detención** no es un acto brusco; el runtime envía primero la señal **SIGTERM** al PID 1 del contenedor para que se apague con gracia. Si tras un tiempo de gracia configurable (por defecto, unos segundos) el proceso no ha salido, se envía **SIGKILL**, que lo mata sin oportunidad de limpieza. Por eso es tan importante que tu aplicación responda a SIGTERM: debe cerrar conexiones, vaciar buffers, soltar bloqueos y terminar de forma ordenada. Puedes ajustar el tiempo de gracia con `docker stop -t 20` para cargas que necesitan un poco más de margen. Si el proceso se queda colgado, `docker kill` envía directamente SIGKILL. Detener no equivale a borrar: el contenedor pasa a estado “exited” y conserva su capa de escritura efímera y sus metadatos, listo para un `start` posterior.

Entre “crear” y “eliminar” existen estados intermedios menos usados pero muy útiles. Pausar un contenedor congela sus procesos mediante el freezer de cgroups; reanudarlo los descongela exactamente donde estaban. Esta técnica es valiosa para detener temporalmente una carga que no quieres reiniciar. Reiniciar (`restart`) es un ciclo stop→start; combinado con una política de reinicio puedes definir comportamientos automáticos, por ejemplo, “reinicia siempre que el proceso termine con error”. Incluso puedes reemplazar con un nuevo arranque una imagen actualizada manteniendo el mismo volumen de datos si el nombre del volumen persiste, lo cual es clave para actualizaciones seguras.

El final del ciclo llega con la **eliminación**. `docker rm` borra los metadatos y la capa de escritura; si el contenedor está en ejecución, `-f` obliga a matarlo y borrarlo en un solo acto. Es buena higiene eliminar contenedores que ya no usas y, periódicamente, podar recursos huérfanos con `docker system prune`, aunque conviene recordar que este comando también puede eliminar volúmenes anónimos y redes no referenciadas. Si un contenedor tenía datos valiosos en su capa efímera y lo eliminas, esos datos se pierden; por eso la persistencia debe residir en volúmenes o servicios externos. En Podman, las órdenes equivalentes (`podman run`, `podman stop`, `podman rm`) funcionan igual en esencia, con el añadido de que Podman opera sin daemon y se integra muy bien con entornos **rootless**, lo que hace más segura la operación cotidiana en estaciones de trabajo multiusuario.

La observabilidad es la otra mitad del ciclo de vida, porque sin vista interna cualquier operación se vuelve a ciegas. Los **logs** del contenedor son simplemente lo que tu proceso escribe a `stdout` y `stderr`. Docker los captura por defecto con su “local log driver” y los guarda en archivos controlados por el daemon; `docker logs` los muestra, y con `-f` puedes seguirlos en tiempo real, igual que con `tail -f`. Si además acotas con `--since` o `--tail`, reduces ruido y te concentras en el intervalo relevante. Un vistazo rápido a errores de arranque o a pistas de liveness suele resolverse con estas variantes.

```bash
docker logs http
docker logs -f --since=30m --tail=200 http
```

Cuando el log no alcanza, la herramienta de **depuración** más directa es `exec`. Entrar en un contenedor con una shell te coloca dentro de su namespace de PID, con su root filesystem y sus rutas de red. Allí puedes inspeccionar procesos con `ps`, revisar archivos de configuración, probar comandos en el mismo entorno que usa la aplicación y confirmar hipótesis. Es importante recordar que cualquier cambio manual que hagas dentro de esa sesión desaparecerá al recrear el contenedor; por eso, lo que aprendes con `exec` debe traducirse luego a cambios en la imagen o en los manifiestos de ejecución.

```bash
docker exec -it http sh
# o bash si la imagen lo incluye
```

Para ir más allá de la vista empírica, `inspect` devuelve el **contrato real** con el que fue creado el contenedor: variables de entorno inyectadas, redes y direcciones IP, montajes, límites de recursos, capacidades de Linux, perfil de seccomp, healthchecks y, en definitiva, todo lo que rige su comportamiento. La salida es JSON y, combinada con `jq`, permite enfocarse en la sección relevante. Con una sola línea puedes verificar el límite de memoria efectivo, el usuario que ejecuta el proceso o el estado del healthcheck.

```bash
docker inspect http | jq '.[0].HostConfig.Memory, .[0].Config.User, .[0].State.Health'
```

Ese **healthcheck** merece una mención: si la imagen define un `HEALTHCHECK` o lo proporcionas al crear, el runtime ejecuta periódicamente un comando dentro del contenedor y marca el estado como healthy o unhealthy. Es una sonda de vida sencilla pero poderosa. Un healthcheck demasiado exigente o lento puede generar falsos negativos y reinicios innecesarios; uno demasiado laxo dejará pasar fallos silenciosos. Ajustarlo con criterio forma parte de la buena operación: una sonda rápida y específica del servicio, con intervalos y tiempos de espera razonables, ofrece una señal confiable para acciones automáticas de reinicio o para alertas.

También existen **eventos** del runtime que narran la historia operativa en tiempo real: creaciones, arranques, detenciones, reinicios dictados por política, y, muy especialmente, OOMKills cuando el kernel mata un proceso por exceder su memoria asignada. Escuchar ese flujo con `docker events` durante una sesión de diagnóstico puede revelar patrones sutiles, como reinicios cíclicos cada cierto tiempo o picos de memoria que coinciden con cierta carga. Cuando aparece “OOMKilled” seguido de un restart, la primera verificación es doble: comprobar los límites de memoria que impusiste y observar el consumo real de la aplicación, para decidir si se trata de un límite mal calibrado o de una fuga o pico legítimo que exige corrección de código.

```bash
docker events --since=1h
```

Todo lo anterior tiene su espejo en Podman, con la ventaja añadida de ejecutar sin daemon y con usuarios no privilegiados por defecto. `podman logs`, `podman exec`, `podman inspect` y `podman events` ofrecen las mismas capacidades, y el flujo operativo es el mismo: prepara, ejecuta, observa, depura y limpia. La ganancia práctica de este enfoque es que, sin importar si lo haces con Docker o con Podman, el **ciclo de vida** se convierte en una secuencia conocida y repetible. Configuras con intención, arrancas con consciencia, detienes con cuidado, inspeccionas con datos y eliminas sin miedo porque sabes que el estado valioso vive fuera de la capa efímera. Con esa disciplina, operar contenedores es tan natural como administrar servicios tradicionales, pero con un control mucho más fino sobre sus límites, su empaquetado y su reproducibilidad.

---

# 4.2) Almacenamiento

Uno de los puntos que más confunden al empezar con contenedores es **dónde viven los datos** y qué ocurre con ellos cuando detienes o eliminas un contenedor. Por diseño, el filesystem que recibe un contenedor en el momento de arrancar está compuesto por las **capas inmutables de la imagen** más una **capa de escritura efímera**. Esa capa superior funciona con un mecanismo copy-on-write: si el proceso modifica un archivo que venía de la imagen, el kernel copia ese archivo a la capa de escritura y allí aplica los cambios. El problema es que esa capa desaparece en cuanto el contenedor se elimina. Por lo tanto, cualquier cosa almacenada ahí se considera **no persistente**. Esta naturaleza efímera es útil para procesos desechables —jobs, compilaciones, tests— pero resulta un dolor de cabeza para servicios que deben conservar estado, como bases de datos, colas o aplicaciones que generan archivos de usuario. Para resolverlo, los runtimes de contenedores ofrecen dos mecanismos principales: **volúmenes** y **bind mounts**.

---

### 4.2.1) Volúmenes vs bind mounts

Los **volúmenes** son directorios administrados por el runtime (Docker, Podman, containerd). Se crean dentro del espacio de almacenamiento que el motor controla —por ejemplo, en Docker bajo `/var/lib/docker/volumes`— y tienen un ciclo de vida independiente de los contenedores que los usan. Cuando defines un volumen, Docker lo registra con un nombre o un identificador, y puedes adjuntarlo a cualquier contenedor que lo necesite. Este aislamiento te da varias ventajas: portabilidad (el runtime puede copiar o exportar ese volumen a otra máquina), facilidad de gestión (puedes listarlos y borrarlos explícitamente con comandos como `docker volume ls` y `docker volume rm`), y sobre todo independencia respecto a la estructura del host. Un ejemplo común es montar un volumen llamado `dbdata` en el directorio de datos de PostgreSQL:

```bash
docker volume create dbdata
docker run -d --name pg -v dbdata:/var/lib/postgresql/data postgres:16
```

Aquí, aunque destruyas el contenedor `pg`, el volumen `dbdata` seguirá existiendo con todos los datos. Puedes volver a crear un contenedor con la misma imagen y reusarlo. En Podman, la sintaxis es casi idéntica, con `podman volume create`.

Los **bind mounts**, en cambio, exponen **un path específico del host** dentro del contenedor. Si tienes datos en `/srv/web` en tu máquina, puedes montarlos dentro del contenedor en `/var/www/html` con un bind:

```bash
docker run -d -v /srv/web:/var/www/html nginx:1.25
```

La ventaja es inmediata: trabajas con tus propios archivos directamente, lo que resulta muy útil en desarrollo para hacer hot-reload de código o para compartir directorios que ya entran en tu estrategia de backup. Pero esa comodidad tiene un costo: dependes de la estructura del host, de los permisos de usuarios y de las etiquetas de seguridad. En sistemas con SELinux, por ejemplo, necesitas añadir `:Z` o `:z` al final para que se reetiqueten adecuadamente y el contenedor tenga acceso. Si un path del host desaparece o se rompe, el contenedor fallará. Los bind mounts son, por lo tanto, una herramienta precisa pero acoplada: útiles en desarrollo o cuando realmente necesitas acoplar el contenedor al host, pero más frágiles en producción.

La regla general que aplican muchos equipos es clara: **volúmenes para persistencia controlada, bind mounts para integración con paths concretos del host y para desarrollo**.

---

### 4.2.2) Persistencia de datos

La persistencia no es opcional en aplicaciones de negocio. Bases de datos, sistemas de mensajería, servicios de almacenamiento de archivos, caches que deben sobrevivir a reinicios: todos necesitan que los datos vivan fuera de la capa efímera del contenedor. Para lograrlo, existen tres enfoques complementarios.

El primero es usar **volúmenes gestionados por el runtime**, como vimos antes. Este es el modelo más simple y más portable entre distintas máquinas que usen el mismo motor.

El segundo enfoque es integrar **almacenamiento externo gestionado**, como NFS, Ceph, EFS (en AWS), GlusterFS, o volúmenes de Kubernetes persistentes (Persistent Volumes, PV). En estos casos, los volúmenes del runtime son simples montajes de sistemas distribuidos que dan redundancia, escalabilidad y respaldo automático.

El tercer enfoque es evitar el almacenamiento local por completo y delegar estado en **servicios externos especializados**: en vez de correr MySQL en un contenedor con un volumen, usas RDS de AWS; en lugar de guardar archivos en un directorio montado, los mandas a S3. Este patrón “contenedores sin estado + servicios gestionados con estado” es muy común en arquitecturas cloud nativas, porque simplifica la administración y traslada la persistencia a plataformas diseñadas para ella.

En cualquier caso, la idea central es que **los datos valiosos no deben vivir en el rootfs efímero**. Cuando alguien elimina un contenedor con `docker rm` y descubre que la base de datos desapareció, lo que ocurrió es que los datos estaban en la capa de escritura temporal y se destruyeron con ella. La persistencia empieza cuando decides explícitamente qué datos salen del ciclo de vida efímero y dónde van a residir.

---

### 4.2.3) Buenas prácticas de persistencia

Al trabajar con almacenamiento en contenedores, han surgido un conjunto de prácticas que se consideran básicas para garantizar estabilidad y seguridad.

La primera es **no almacenar datos críticos en la capa efímera**. Aunque funcione para pruebas rápidas, es una receta para perder información en producción. Si tu aplicación escribe en `/var/lib/mysql` o `/data`, asegúrate de que esos paths estén respaldados por volúmenes o servicios externos.

La segunda es **planear la estrategia de UID/GID y permisos**. Ejecutar contenedores como root es un riesgo; si usas usuarios no privilegiados, los volúmenes deben tener dueños y modos compatibles. Una técnica común es crear en la imagen el usuario de la aplicación con UID fijo (por ejemplo, `1001`), de manera que los volúmenes en el host puedan prepararse con `chown 1001:1001`. Esto evita choques y errores de “permission denied”.

La tercera es **limitar la proliferación de volúmenes anónimos**. Cuando declaras un volumen en el Dockerfile con `VOLUME /data` y no especificas uno al ejecutar, el runtime crea un volumen anónimo que a menudo nadie gestiona. Con el tiempo, esos volúmenes se acumulan ocupando disco y sin estar atados a nombres claros. Es preferible crear y nombrar los volúmenes explícitamente para poder listarlos, hacer backup o eliminarlos con facilidad.

La cuarta es **definir una política de backup y restore** para los volúmenes. El runtime puede exportar el contenido de un volumen con `docker run --rm -v datos:/data busybox tar -czf - /data > backup.tar.gz`. De igual forma, puedes restaurar montando el volumen en un contenedor y descomprimiendo allí. En entornos serios, esos backups se automatizan y se integran con el plan general de recuperación de desastres.

La quinta es **controlar el crecimiento de logs y archivos temporales**. Los logs de aplicaciones suelen terminar en stdout/stderr, que el runtime persiste en archivos locales. Sin límites, esos archivos pueden crecer sin control y llenar el disco. Configurar rotación (con `--log-opt max-size` y `--log-opt max-file`) evita incidentes de capacidad. Para datos temporales, lo ideal es redirigirlos a rutas montadas como `tmpfs`, que viven en memoria y desaparecen con el contenedor.

Finalmente, la sexta buena práctica es **diferenciar entre datos que deben persistir y datos que pueden regenerarse**. No todo merece un volumen: caches que se recalculan, archivos temporales de compilación o índices que se reconstruyen al arranque no necesitan backup ni persistencia. Mantener esa disciplina mantiene tus volúmenes ligeros y tu estrategia de respaldo enfocada en lo realmente valioso.

---

El almacenamiento en contenedores gira en torno a una distinción esencial: lo **efímero** frente a lo **persistente**. La capa de escritura que añade el runtime al rootfs sirve para pruebas y datos desechables, pero todo lo que deba sobrevivir necesita un destino explícito: un volumen gestionado por el motor, un bind mount bien pensado o un servicio externo diseñado para persistencia. Los volúmenes ofrecen aislamiento, portabilidad y gestión; los bind mounts ofrecen flexibilidad y acoplamiento directo al host. Entre ambos y con buenas prácticas de permisos, backups, rotación y disciplina en qué persiste y qué no, puedes construir sistemas de contenedores confiables, donde destruir y recrear contenedores es rutinario y no amenaza los datos.

---

# 4.3) Procesos y monitoreo

Un contenedor, en su esencia más simple, es **un proceso de Linux** ejecutándose dentro de un conjunto de namespaces y cgroups. Dicho de otra forma: cuando levantamos un contenedor, lo único que realmente nace es un proceso (con su PID 1 dentro del namespace aislado), y alrededor el runtime le pone las paredes de aislamiento y las correas de control de recursos. Comprender esto es crucial, porque te permite dejar de ver los contenedores como “cajas negras” y empezar a reconocerlos como procesos perfectamente visibles para el kernel. Si entiendes que son procesos, también entiendes que puedes **listarlos, inspeccionarlos, ver cómo consumen recursos y hasta matarlos** como cualquier otro proceso del sistema operativo, solo que con las interfaces que el runtime nos proporciona.

El monitoreo en contenedores se centra en dos preguntas fundamentales: **qué contenedores están corriendo y qué procesos contienen**, y **cuántos recursos consumen esos procesos**. Con esas dos vistas puedes diagnosticar desde lo más trivial (un servicio que nunca arrancó) hasta lo más complejo (un consumo desproporcionado de memoria que causa reinicios cíclicos).

---

### 4.3.1) Cómo ver qué contenedores corren

La forma más directa de saber qué está vivo en tu sistema es con `docker ps` o `podman ps`. Este comando lista los contenedores en ejecución, mostrando columnas como el ID, el nombre, la imagen, el comando que se está ejecutando, el tiempo de vida y los puertos expuestos. Es equivalente a un inventario en tiempo real de los procesos encapsulados en contenedores. Con `-a`, en lugar de solo los que están corriendo, obtienes **todos los contenedores creados**, incluso los detenidos. Esto es útil cuando quieres diagnosticar por qué algo no arrancó: puede estar en estado `Exited` y sus logs siguen accesibles.

Ejemplo práctico:

```bash
docker run -d --name web -p 8080:80 nginx:1.25
docker ps
docker ps -a
```

En la primera línea se lanza un contenedor con Nginx. Con `docker ps` lo verás listado con el puerto mapeado. Con `docker ps -a` podrías ver también otros contenedores previos que ya salieron pero cuyos metadatos persisten.

Si quieres ir más al detalle, `docker top <nombre>` muestra los procesos internos que corren dentro del contenedor, usando el namespace de PID del host para mapearlos. Esto confirma si efectivamente el proceso principal (PID 1 dentro del contenedor) es el esperado, y si hay procesos hijos funcionando correctamente. Por ejemplo, en un contenedor de Nginx verías al maestro como PID 1 y a varios workers como procesos hijos.

```bash
docker top web
```

En Podman ocurre igual, pero la ventaja es que como funciona sin daemon, los procesos son gestionados directamente por el usuario que los lanzó, lo que facilita comprender la equivalencia con el `ps` del host. De hecho, si en el host corres un `ps aux | grep nginx`, verás los procesos que nacieron en el contenedor, aunque aislados bajo su namespace.

---

### 4.3.2) Uso de recursos con `stats`

Saber que un contenedor corre no es suficiente: necesitas ver **cómo se comporta respecto a CPU, memoria, I/O y red**. Aquí entra en juego `docker stats` o `podman stats`. Este comando lee directamente de los cgroups del kernel las métricas de cada contenedor y las muestra en tiempo real: porcentaje de CPU usado, memoria actual versus límite, tráfico de red, bloques de disco leídos/escritos y número de procesos activos.

Ejemplo:

```bash
docker stats
```

La salida típica lista todos los contenedores en ejecución con columnas como:

* **CPU %**: cuánto del tiempo de CPU disponible está usando.
* **MEM USAGE / LIMIT**: memoria en uso y límite impuesto (si existe). Si no fijaste límite, aparece la memoria total del host.
* **NET I/O**: bytes transmitidos y recibidos por las interfaces de red del contenedor.
* **BLOCK I/O**: operaciones de lectura y escritura en disco.
* **PIDS**: número de procesos hijos vivos dentro del contenedor.

Esto permite, por ejemplo, identificar rápidamente un contenedor que consume demasiada memoria y que puede estar a punto de ser terminado por un OOMKill (Out Of Memory). Si tu límite era de 512 MB y ves que ya está en 510 MB, sabes que el kernel lo matará en cualquier pico adicional.

Además, estas métricas son esenciales para **sintonizar límites de recursos**. Si ves que un contenedor rara vez pasa de 100 MB, puedes asignarle un límite más ajustado para liberar memoria para otros procesos. Si, por el contrario, descubres que tu aplicación Python crece hasta 700 MB pero le habías dado 512 MB, entenderás por qué Kubernetes o Docker lo reinician constantemente: la aplicación no cabe en su caja.

Para un monitoreo más profundo, se suele integrar estas métricas en sistemas externos como **Prometheus** y visualizarlas en **Grafana**. En Docker, `docker stats` es perfecto para diagnósticos inmediatos en la consola; en clusters, se usan agentes que recolectan las métricas de cgroups y las agregan por nodo. En Podman, ocurre igual, con la diferencia de que se integra naturalmente con systemd y journald para exponer métricas al sistema de logging.

---

El monitoreo de procesos y recursos no es un lujo, es un **pilar de la operación responsable**. Entender que un contenedor es simplemente un proceso te ayuda a razonar sobre su estado: se lista con `ps`, muestra sus procesos internos con `top`, expone sus métricas con `stats` y genera eventos que puedes capturar. La diferencia entre administrar “cajas negras” y administrar con conocimiento es justo esta: no solo ves si corre o no, sino qué hace, cuántos recursos consume y cómo evoluciona en el tiempo.

En la práctica, este conocimiento te salva en situaciones críticas: un contenedor que reinicia en bucle puede deberse a un OOMKill, visible en `stats` y en los eventos; una aplicación lenta puede estar bloqueada en I/O, detectable en la columna de `BLOCK I/O`; un pod en Kubernetes marcado como `CrashLoopBackOff` puede tener en realidad un proceso que nunca llegó a correr, algo que descubrirías con `docker ps -a` y `docker logs`. Todo ello empieza con entender el vínculo entre proceso, contenedor y recurso.

---

