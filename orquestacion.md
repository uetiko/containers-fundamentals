
### 1) Qué es “Compose” y qué problema resuelve

Compose es el lenguaje declarativo (YAML) para describir una **aplicación multi-contenedor** como una sola unidad: defines servicios (contenedores), sus redes y volúmenes, y cómo se relacionan. Ese contrato está recogido hoy en la **Compose Specification**, que unificó los viejos formatos v2/v3 y es lo que implementa el CLI moderno (`docker compose …`). La especificación detalla con precisión las claves válidas (services, networks, volumes, configs, secrets) y su semántica, por eso tu mismo archivo es portable entre Docker Desktop, Linux, o CI. Dicho corto: Compose describe la **topología** de tu app; el motor (Docker Engine) se encarga de materializarla. ([Docker Documentation][1])

---

### 2) Estructura real de un `docker-compose.yml`

Todo Compose serio empieza con **`services:`**; cada clave dentro es el **nombre lógico** de un servicio, que además se convierte en **hostname DNS** para que otros servicios lo alcancen por ese nombre dentro de la red de Compose. Además puedes declarar **`volumes:`** (para persistencia) y **`networks:`** (para aislar tráfico). Si no declaras redes, Compose crea **una red por defecto** para el “proyecto” (carpeta), y **todos los contenedores** de ese archivo se conectan a esa red; por eso, de entrada, se ven por nombre. Ese comportamiento es deliberado y está documentado: Compose “levanta” una red por app y asocia cada contenedor de `services` a esa red, a menos que tú especifiques redes personalizadas. ([Docker Documentation][2])

Cuando declaras **volúmenes** al nivel superior (`volumes:`) no montas nada aún: solo **defines** volúmenes **nombrados** reutilizables. El **montaje** ocurre dentro del servicio, indicando qué volumen y a qué ruta va. Ese desacople te deja **compartir** el mismo volumen entre servicios (por ejemplo, “datos” para db y un job de backup), y Compose garantiza crear/adjuntar ese volumen con el driver del motor. ([Docker Documentation][3])

---

### 3) Relaciones sanas entre servicios (dependencias y orden)

Dos reglas prácticas aquí: **(a)** la **conectividad** entre servicios en la misma red **no exige** `depends_on`; basta con que pertenezcan a una red común para que se resuelvan por nombre. **(b)** el **orden de arranque** no implica **disponibilidad**. `depends_on` controla que A **arranque antes** que B, pero no que “ya esté listo” (por ejemplo, que la base ya acepte conexiones). La guía moderna es: combina `depends_on` con **healthchecks** (salud) y, cuando sea necesario, usa la condición `service_healthy` para que Compose **espere a que el servicio esté saludable** antes de iniciar su dependiente. Esto te quita la clásica carrera “el app sube demasiado rápido y muere al no encontrar la DB”. ([Docker Documentation][4])

---

### 4) Variables y archivo `.env`: de dónde salen los valores

Compose **sustituye variables** en el YAML con la sintaxis `${VAR}`. Esas variables pueden venir del **entorno del shell**, de un **`.env` en el directorio de trabajo**, o de un archivo que tú especifiques con `--env-file`. Hay detalles finos: si necesitas **un `$` literal**, se escribe `$$`. Si una variable no existe y no diste **valor por defecto** en la interpolación, Compose **avisa** y sustitye por cadena vacía, lo que puede romper rutas o comandos si no lo consideras. La interpolación está definida formalmente (orden de precedencia, escapes, defaults) y conviene leerla con calma para evitar sorpresas en CI. ([Docker Documentation][5])

---

### 5) Docker Compose vs Podman Compose: qué cambia de verdad

En Docker, el propio CLI (`docker compose`) **implementa la spec**. En Podman el enfoque es distinto: **`podman compose`** es un **envoltorio** que delega en un proveedor Compose (por ejemplo, `docker-compose` instalado como plugin) y **habla con el socket de Podman** para crear contenedores, redes y volúmenes. Funciona muy bien para la mayoría de casos, pero no es un calco bit-a-bit del CLI de Docker ni pretende serlo; además, Podman tiene **dos backends de red** (CNI histórico y **Netavark** moderno), lo que significa que el **modelo de red subyacente** no es idéntico al de Docker aunque la semántica Compose “se vea” igual. Resultado práctico: para stacks sencillos, tu YAML suele “correr” igual; para features avanzadas, Docker Compose sigue yendo **un paso por delante** en soporte, mientras que en el mundo Podman muchos equipos prefieren **YAML de Kubernetes** directo (o `podman play kube`) cuando el caso se complica. ([Podman][6])

---

### 6) Redes: bridge, host, none… y cómo afectan a Compose

**Bridge** es la **red por defecto** en Docker: el motor crea un **bridge** L2 en el host y conecta a él los contenedores mediante interfaces virtuales; el tráfico entre contenedores de la **misma red** fluye sin publicar puertos y todos se resuelven por DNS interno. Si quieres que **otros hosts** (o el propio host) accedan a un servicio, **debes “publicar” puertos**; en el mundo Docker eso es `-p host:container` o, en Compose, la clave `ports:`. Lo crucial: **exponer** no es **publicar**. “Expuesto” es metadato; “publicado” crea un mapeo real en el host. La documentación de Docker lo repite: si no publicas, el puerto **no sale** de la red del contenedor; publicar sin restringir IP lo expone a “todo el mundo”. ([Docker Documentation][7])

**Host** significa “no me des namespace de red, usa el **del host**”. El proceso ve la pila del host, por eso **no hay** NAT ni `-p`: si tu servicio escucha en `0.0.0.0:8080`, lo hará **en el host** directamente. Es útil para latencia mínima o servicios que necesitan descubrir interfaces reales, pero renuncias al aislamiento de puertos. En **Podman rootless**, el backend de red por defecto usa **slirp4netns**, no el host: por eso el modo “host” se maneja con más restricciones y matices en ese escenario (no es un calco del “host” de Docker rootful). ([Podman][8])

**None** crea el contenedor **sin red**: ni salida a Internet ni DNS ni enlaces. Lo usas cuando tú vas a **inyectar** red (por ejemplo, con network namespaces externos) o para procesos que **no** deben hablar con nadie. En Compose, que un servicio esté en `network_mode: "none"` significa que **no** participará de la red por defecto de la app; cualquier comunicación tendría que venir de **montajes** o IPC, no TCP. (El docs de Docker lo cubre como driver “none”; en Compose aplicas esto vía `network_mode` o conectando cero redes). ([Docker Documentation][9])

---

### 7) Publicar vs exponer puertos: por qué tantos confunden esto

Si en la **imagen** declaras `EXPOSE 8080`, has dicho “mi app **escucha** 8080”; eso ayuda a herramientas y a la **documentación** de la imagen, pero **no** abre nada en el host. Publicar es **decisión de despliegue**: en CLI `-p 8080:80` o en Compose `ports: ["8080:80"]`. Cuando usas `ports`, Docker crea reglas en el NAT del host (y, salvo que limites a `127.0.0.1:`, abre el puerto **hacia fuera**). La guía oficial incluso advierte que **publicar es inseguro por defecto**: sin `127.0.0.1:` cualquier cliente en tu red alcanzará ese puerto. Para mantenerlo local, publica a `127.0.0.1:8080:80`. ([Docker Documentation][10])

---

### 8) Redes personalizadas en Compose: cuándo y por qué

Con una sola red por defecto todo se ve con todo, lo que es cómodo pero **poco explícito**. Compose te permite definir **varias redes** y conectar cada servicio solo a las que necesita: por ejemplo, una red “interna” entre `api` y `db`, y otra “edge” donde vive `nginx` que sí publica puertos. Esta separación reduce el radio de exposición y hace visibles las **fronteras de tu arquitectura** en el YAML. La spec de Compose describe cómo declarar `networks:` arriba y asignarlas en cada servicio; Docker crea los bridges que hagan falta y genera DNS por red. ([Docker Documentation][11])

---

### 9) Aterrizándolo en el YAML: piezas clave que verás

Aunque aquí estamos en modo conceptual, vale la pena ligar ideas con un vistazo mental a las claves más influyentes:

* En `services.<nombre>.build` o `image` decides **cómo** nace el contenedor (construyendo o tirando de registry).
* En `services.<nombre>.volumes` montas volúmenes **nombrados** (declarados arriba) o **bind mounts** del host.
* En `services.<nombre>.environment` y `env_file` le pasas **configuración** al proceso (que no es lo mismo que interpolación del YAML).
* En `services.<nombre>.depends_on` declaras **orden**, idealmente unido a `healthcheck` para esperar estado “healthy”.
* En el tope `volumes:` defines **volúmenes nombrados**; en el tope `networks:` defines **redes**; Compose se encarga de crearlas.
  Todo esto está formalizado en la referencia de la spec; si una clave no existe, no es “porque hoy no cargó”, es que **no forma parte del contrato**. ([Docker Documentation][1])

---

### 10) ¿Qué pasa exactamente en Podman?

Cuando ejecutas `podman compose up`, la herramienta **traduce** el YAML a llamadas contra el **socket de Podman**. Podman, a su vez, gestiona redes y volúmenes con su backend moderno (**Netavark**) o el histórico CNI, y levanta contenedores rootless con **slirp4netns** por defecto. Por dentro no hay `dockerd`: cada contenedor es un proceso de tu usuario; y los DNS/bridges los provee el backend de red de Podman, no Docker. Por eso verás **nombres y comportamientos coherentes**, pero si inspeccionas a bajo nivel encontrarás **otra pila**. Red Hat es explícito: Podman Compose **está integrado con Podman** y saca buen provecho de rootless/pods, pero, si necesitas orquestación declarativa sofisticada, la recomendación práctica suele ser **Kubernetes YAML** (o “play kube”) como fuente de verdad a medio plazo. ([Podman][12])

---

### 11) Seguridad básica aplicada a Compose

Compose **no cambia** los principios de red del motor: si **publicas** un puerto sin restringir IP, expones el servicio. La guía de Docker lo llama “inseguro por defecto” porque abre al exterior; la defensa corta en desarrollo es **ligarlo a loopback** (`127.0.0.1:8080:80`) y en producción **no publicar en el host** en absoluto, sino poner el servicio detrás de un **reverse proxy** en su propia red y que **solo** el proxy publique. Además, recuerda que dos contenedores en la **misma red bridge** se ven **sin necesidad** de publicar puertos: el DNS de Compose resuelve por nombre y el puerto “interno” basta entre servicios. ([Docker Documentation][9])

---

### 12) Ejemplo de un composer.yaml

A continuación se muestra un `compose.yml` que reúne todo lo que venimos trabajando: servicios, redes separadas para “interior” y “borde”, volúmenes con persistencia, variables interpoladas desde el entorno o `.env`, dependencias con salud, publicación de puertos sólo en el reverse proxy y un `build` que alude a un `Containerfile` multi-stage. Es un ejemplo didáctico, pero perfectamente ejecutable con `docker compose up` o `podman compose up` (en Podman, la sintaxis es la misma; detrás cambia la pila de red y el runtime).

```yaml
name: demoapp

services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${DB_USER:-app}
      POSTGRES_PASSWORD: ${DB_PASSWORD:-changeme}
      POSTGRES_DB: ${DB_NAME:-appdb}
    volumes:
      - dbdata:/var/lib/postgresql/data
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB} -h 127.0.0.1"]
      interval: 10s
      timeout: 3s
      retries: 5

  app:
    build:
      context: ./app
      dockerfile: Containerfile
      target: runtime
      args:
        APP_ENV: ${APP_ENV:-production}
    image: uetiko/demo-app:${APP_IMAGE_TAG:-latest}
    depends_on:
      db:
        condition: service_healthy
    env_file:
      - .env
    environment:
      DATABASE_URL: postgres://${DB_USER:-app}:${DB_PASSWORD:-changeme}@db:5432/${DB_NAME:-appdb}
      PORT: "3000"
    expose:
      - "3000"
    networks:
      - backend

  proxy:
    image: nginx:1.27-alpine
    volumes:
      - ./ops/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app
    ports:
      - "127.0.0.1:8080:80"
    networks:
      - backend
      - edge

networks:
  backend:
    driver: bridge
    internal: true
  edge:
    driver: bridge

volumes:
  dbdata:
```

La aplicación se articula en tres servicios. La base de datos Postgres vive aislada en la red `backend` y persiste su estado en un volumen nombrado `dbdata`; por eso, aunque borres y recrees contenedores, los datos sobreviven. Ese servicio declara su salud con `pg_isready`: Compose no sólo arranca contenedores, también puede esperar a que un servicio esté realmente disponible antes de continuar. Observa el detalle de las variables dentro del `healthcheck`: el YAML de Compose usa `${…}` para interpolar valores en tiempo de lectura; para que el comando dentro del contenedor reciba sus propias variables en tiempo de ejecución, escapamos el dólar como `$$`. Así evitamos que Compose sustituya esos nombres y dejamos que sea el proceso en el contenedor quien los resuelva.

El servicio de aplicación construye su imagen a partir de `./app` usando un `Containerfile` con etapas y selecciona la etapa final con `target: runtime`. Eso significa que el Dockerfile/Containerfile separa compilación y ejecución (multi-stage) y aquí pedimos explícitamente la etapa ligera que sólo contiene artefactos de runtime. Aun así fijamos una etiqueta de imagen (`image: uetiko/demo-app:…`) para que, si publicas al registro, el nombre sea estable; durante el build, las `args` como `APP_ENV` existen sólo en tiempo de construcción, mientras que `environment` inyecta variables reales para la app en ejecución. También añadimos `env_file: .env` para que Compose lea un fichero de variables por servicio; las claves definidas explícitamente en `environment` tienen prioridad. La URL de la base de datos referencia a `db` como hostname, porque en Compose cada nombre de servicio es, además, un nombre DNS dentro de las redes a las que pertenece. Declaramos `expose: 3000` únicamente como metadato de intención: comunica que la app escucha ese puerto, pero no lo publica al host; esto permite que el reverse proxy le llegue por la red interna sin abrir nada fuera.

El reverse proxy NGINX es el único que “toca” el borde. Lo conectamos tanto a `backend` (para hablar con `app` por el nombre `app:3000`) como a `edge` (para ser el punto de entrada desde el host). En `ports` publicamos el puerto 80 del contenedor en `127.0.0.1:8080` del host. Atento al `127.0.0.1:` delante: así limitas la exposición al loopback; si omites esa IP, el puerto queda accesible desde cualquier interfaz del host. La configuración de NGINX se inyecta con un bind mount de sólo lectura desde `./ops/nginx/default.conf`, lo que ilustra cómo Compose mezcla volúmenes nombrados para datos y montajes directos del host para configuración.

Las redes cierran el modelo. `backend` se declara como `internal: true` para que funcione como una red puramente este-oeste: ahí conviven `db` y `app` y ahí también se conecta el `proxy` para poder descubrirla, pero esa red no expone servicios hacia fuera por sí misma; sólo el proxy, a través de la red `edge` y la publicación de puertos, hace de frontera controlada. La red `edge` es un bridge “normal” pensado para exponer hacia el host lo que decidas publicar. Este patrón —una red interna para tráfico de servicio a servicio y una red de borde donde vive el único punto publicado— te obliga a explicitar tus límites y reduce el radio de exposición accidental.

Por último, los volúmenes se declaran al final. Al escribir `dbdata:` en el tope, no montas nada todavía: defines un volumen nombrado que el motor creará en su backend (Docker o Podman). El montaje real ocurre dentro del servicio `db`. Ese desacoplamiento por nombre permite reutilizar el mismo volumen entre distintos servicios si lo necesitas (por ejemplo, un job de backup que lea de la misma ruta) y, más importante, hace que el YAML no dependa de rutas del host, lo que mejora su portabilidad entre máquinas.

Si lo ejecutas, la secuencia será la esperada: Compose prepara la red por defecto del proyecto y las redes personalizadas `backend` y `edge`, crea el volumen `dbdata`, construye la imagen de la app seleccionando la etapa `runtime`, lanza `db` y espera a que su healthcheck declare “healthy”, luego arranca `app` y finalmente `proxy`. A partir de ese momento, el navegador del host verá la aplicación en `http://127.0.0.1:8080`, NGINX hablará con `app` por el nombre `app:3000` dentro de `backend`, y `app` persistirá sus datos en un volumen independiente del ciclo de vida de los contenedores.

---


[1]: https://docs.docker.com/reference/compose-file/?utm_source=chatgpt.com "Compose file reference"
[2]: https://docs.docker.com/reference/compose-file/services/?utm_source=chatgpt.com "Define services in Docker Compose"
[3]: https://docs.docker.com/reference/compose-file/volumes/?utm_source=chatgpt.com "Define and manage volumes in Docker Compose"
[4]: https://docs.docker.com/compose/how-tos/startup-order/?utm_source=chatgpt.com "Control startup and shutdown order with Compose"
[5]: https://docs.docker.com/reference/compose-file/interpolation/?utm_source=chatgpt.com "Interpolation"
[6]: https://docs.podman.io/en/v5.3.1/markdown/podman-compose.1.html?utm_source=chatgpt.com "podman-compose"
[7]: https://docs.docker.com/engine/network/drivers/bridge/?utm_source=chatgpt.com "Bridge network driver"
[8]: https://docs.podman.io/en/v5.0.1/markdown/podman-run.1.html?utm_source=chatgpt.com "podman-run"
[9]: https://docs.docker.com/engine/network/?utm_source=chatgpt.com "Networking | Docker Docs"
[10]: https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/?utm_source=chatgpt.com "Publishing and exposing ports"
[11]: https://docs.docker.com/reference/compose-file/networks/?utm_source=chatgpt.com "Define and manage networks in Docker Compose"
[12]: https://docs.podman.io/en/stable/markdown/podman-network.1.html?utm_source=chatgpt.com "podman-network"
[13]: https://docs.docker.com/compose/how-tos/networking/?utm_source=chatgpt.com "Networking in Compose"
