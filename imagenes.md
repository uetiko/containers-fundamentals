# III. Imágenes y construcción


Empiezo por lo esencial: una “imagen de contenedor” no es un .zip mágico; es un **conjunto de blobs con capas de sistema de archivos** y metadatos, organizados por un **manifiesto** y una **configuración** conforme al estándar **OCI**. Ese estándar define con precisión qué piezas forman una imagen (manifiesto, config, capas), cómo se identifican (por `digest`), y cómo se empaquetan y transportan de forma interoperable. Gracias a esa estandarización, una misma imagen puede construirse con Docker, Podman o Buildah y luego ejecutarse bajo containerd o CRI-O sin rehacer nada. Dicho de forma clara: **la compatibilidad la garantiza OCI, no una herramienta concreta**. ([https://opencontainers.github.io][1])

Aterrizo ese modelo en Linux. Las **capas** son tarballs de solo lectura que representan “differences” del sistema de archivos. Al construir una imagen, cada instrucción que **modifica el filesystem** (por ejemplo, instalar paquetes o copiar archivos) suele producir una nueva capa. En tiempo de ejecución, el kernel “apila” las capas de la imagen y encima monta una **capa de escritura efímera** del contenedor: cuando tu proceso crea o modifica archivos, esos cambios van a esa capa superior; las capas inferiores no cambian jamás. A este apilado se le llama **UnionFS** (en Docker moderno, la implementación es **overlayfs/overlay2**), que fusiona las “lower dirs” de solo lectura con un “upper dir” de escritura y presenta una vista “merged” al proceso. Es por esto que un contenedor puede arrancar en milisegundos y que borrar el contenedor no altera la imagen: los cambios vivían en la capa de escritura, que se descarta al salir. ([Docker Documentation][2])

Con esa intuición, pasemos al **Dockerfile/Containerfile**, que es simplemente un **programa declarativo** que describe cómo fabricar esas capas y metadatos. La **primera instrucción obligatoria** es `FROM`, que fija la **capa base** (por ejemplo, `FROM debian:stable` o incluso `FROM scratch` si vas a traerlo todo a mano). A partir de ahí, cada instrucción se evalúa en orden: si copias archivos (`COPY`), si ejecutas comandos (`RUN`), si ajustas variables (`ENV`), vas modificando el filesystem y/o la configuración de la imagen. La documentación oficial detalla todas las instrucciones, pero hay varias que conviene entender con cuidado porque afectan al comportamiento en ejecución: `WORKDIR`, `CMD`, `ENTRYPOINT`, `EXPOSE` y `VOLUME`. ([Docker Documentation][3])

`WORKDIR` **fija el directorio de trabajo** para las instrucciones que le siguen y para el proceso cuando el contenedor arranca. Si no existe, se crea. Esto evita errores de “estaba en / y escribí donde no debía” y aporta previsibilidad; lo más sano es **declararlo siempre** en cada etapa. ([Docker Documentation][3])

`CMD` y `ENTRYPOINT` suelen confundirse. Piensa que **`ENTRYPOINT` define “qué binario”** se ejecuta como PID 1 y **`CMD` define los “argumentos por defecto”** (o, si no hay `ENTRYPOINT`, el comando por defecto). En forma exec, si incluyes ambos, los **args de `CMD` se pasan al `ENTRYPOINT`**; y si vuelves a fijar `ENTRYPOINT`, recuerda que **resetea** el `CMD` heredado, por lo que deberás volver a declararlo si lo necesitas. Este dúo te permite construir imágenes reutilizables que acepten parámetros sin perder el ejecutable principal. ([Docker Documentation][3])

`EXPOSE` genera otra confusión frecuente: **no publica puertos**. Solo **documenta** en la imagen “qué puertos escucha la app”; publicar es una acción de **runtime** con `-p` o `-P` al correr el contenedor, o mediante la configuración del orquestador. Entender esta diferencia evita tardes de “exposé y no se ve nada desde el host”. ([Docker Documentation][3])

`VOLUME` **declara un punto de montaje** y marca esa ruta como “datos persistentes” que vivirán fuera de la capa de escritura efímera. Un detalle fino: al crear el contenedor, Docker inicializa el volumen con cualquier dato que **ya** hubiera en esa ruta dentro de la imagen (útil para semillas o plantillas). Desde ese momento, lo que escribas va al volumen, no a la capa efímera; ideal para datos de la aplicación o bases de datos. ([Docker Documentation][3])

En el día a día, **hacer imágenes pequeñas y seguras** es tan importante como que funcionen. La técnica reina es el **multi-stage build**: encadenas varias etapas `FROM`, construyes en una imagen “gorda” (compiladores, SDKs, tooling), y en la etapa final copias **solo** los artefactos necesarios a una base mínima. Así reduces tamaño, tiempo de descarga y **superficie de ataque**; además, aísla la fase de build de la de runtime. Hoy es una práctica oficialmente recomendada y aplicable a prácticamente cualquier stack. ([Docker Documentation][4])

Para que el multi-stage y la caché brillen, recuerda controlar el **contexto de build**. Todo lo que no necesites **ignóralo con `.dockerignore`** (dependencias locales, `node_modules`, binarios temporales, `.git`, secretos…). El builder **ni siquiera envía** al daemon o a BuildKit lo que coincide con ese fichero, así que reduces I/O, evitas invalidar caché por archivos irrelevantes y, de paso, **no metes por error** ficheros sensibles en la imagen. La propia documentación remarca que lo ignorado **no está disponible** para `COPY`/`ADD`: si lo ignoras, no podrás copiarlo después y es lo correcto. ([Docker Documentation][5])

Hablando de **secretos**, nunca los pases con `ARG` ni los escribas al filesystem de la imagen; quedan en el historial y en metadatos. Con **BuildKit** puedes montarlos **temporalmente** durante un `RUN` con `--mount=type=secret` (por ejemplo, credenciales para descargar un paquete privado) y no persisten en la capa resultante. La propia referencia del Dockerfile avisa de no usar `ARG` para credenciales y remite al uso de `RUN --mount=type=secret`. Ese patrón también está soportado por Podman/Buildah. ([Docker Documentation][3])

Una duda recurrente cuando vienes a OpenShift/Podman: **¿Dockerfile o Containerfile?** Técnicamente, **la sintaxis es la misma**; Podman/Buildah reconocen ambos nombres. En el ecosistema “containers” se prefiere **`Containerfile`**, y si conviven ambos en el mismo directorio, Podman y Buildah **dan prioridad** a `Containerfile`. La elección del nombre no altera la semántica de las instrucciones. ([Podman][6])

Cierro con **registries y etiquetas**. Un **registry** es el servicio donde subes y de donde bajas imágenes. **Docker Hub** es el público por defecto para Docker, pero no es el único; en entornos Red Hat verás mucho **Quay** (el producto es *Red Hat Quay*) y consumirás imágenes del **registry.redhat.io**, que **requiere autenticación** mediante credenciales de suscripción o una *service account*. Entender esto es clave: si tu clúster no puede autenticarse, el `pull` fallará aunque la referencia sea correcta. ([Docker Documentation][7])

La **etiqueta** (tag) es la parte `:algo` del nombre de imagen y sirve para **versionar o distinguir variantes**. Si omites la etiqueta, se asume `:latest`, lo que puede ser cómodo en desarrollo pero frágil en producción porque “latest” **no significa** “la última que tú crees”, sino “la que ese repositorio marcó como latest en ese momento”. Mi consejo pedagógico para tu amigo: usar tags **inmutables** (por ejemplo, semver o `sha`) y reservar `:latest` para pruebas. La documentación explica la estructura completa de una referencia, y el “getting started” remarca el comportamiento de `latest`. ([Docker Documentation][8])

Si junto todas las piezas: **una imagen OCI** es un paquete de capas y metadatos; **UnionFS/overlay** permite que varias capas de solo lectura se vean como un único filesystem y añade una capa efímera de escritura en contenedor; **Dockerfile/Containerfile** dicta cómo fabricar esas capas y la configuración; **multi-stage**, `.dockerignore` y secretos con BuildKit son la tríada para imágenes pequeñas, reconstruibles y seguras; y **registries + tags** son tu sistema de distribución y versionado. Con esto ya tienes la base férrea para pasar a pipelines, Compose/Podman Compose y, por supuesto, a Kubernetes/OpenShift.

## 3.1) Estructura de una imagen, capas y UnionFS

Visto desde el registro (registry) o desde el almacén del runtime, una imagen es un **objeto inmutable** que se identifica por un hash del manifiesto (el famoso `sha256:…`) y que puede agruparse en **índices** multi-plataforma que apuntan a variantes por arquitectura y sistema operativo. El manifiesto describe, en orden, las **capas** que conforman el rootfs. Cada capa es un **diff** del sistema de archivos respecto a la anterior: puede añadir binarios, bibliotecas, directorios de configuración, usuarios y permisos, y también puede marcar borrados mediante **whiteouts**. El **config** acompaña a ese manifiesto con los metadatos de ejecución y el historial de construcción, de modo que el runtime puede recrear con fidelidad la intención del autor (qué `ENTRYPOINT` lanzar, qué `CMD` pasar, qué `WORKDIR` establecer, qué `ENV` definir).

La materialización de esas capas en el host se hace mediante un **snapshotter** del runtime de alto nivel (containerd o CRI-O) o un **graph driver** en Docker, siendo OverlayFS/`overlay2` el camino predominante. El snapshotter descarga y valida los tarballs por su digest, los descomprime como **capas de solo lectura**, organiza su apilado, y crea la **vista unificada** con OverlayFS para que el contenedor la monte como `/`. La **inmutabilidad** de las capas significa que no se reescriben jamás; si construyes una nueva versión, no “modificas” la capa, sino que generas **otra** con un digest distinto. Esa propiedad, sumada a la direccionabilidad por hash, bloquea toda una clase de inconsistencias y potencia el cacheo distribuido.

Resulta vital comprender que **no todas las instrucciones de construcción** generan nuevas capas de sistema de archivos. En Dockerfile, instrucciones como `RUN`, `COPY` o `ADD` sí producen capas al modificar el rootfs; en cambio, ajustes puramente **metadato** como `ENV`, `EXPOSE`, `USER`, `WORKDIR`, `ENTRYPOINT` o `CMD` no crean una capa de filesystem, sino que enriquecen el **config** y el **history**. Esta distinción es decisiva para el **cache** de builds: si cambias el orden de instrucciones o tocas un paso temprano que modifica archivos, invalidas todas las capas posteriores; si solo cambias un `ENV`, el sistema puede aprovechar las capas existentes y reconstruir más rápido.

En la práctica, OverlayFS no es el único enfoque. Existen backends como **btrfs** o **ZFS** que implementan momentáneas y *copy-on-write* en el propio sistema de archivos, y existieron drivers hoy considerados legados como `devicemapper` o `aufs`. Aun así, **OverlayFS** es el estándar de facto en kernel modernos por su sencillez y rendimiento. El punto de aprendizaje que debes retener es que la **“imagen” es una descripción declarativa y direccionable** del rootfs en capas, y el **UnionFS** es el mecanismo que las **fusiona** eficazmente para ofrecer un único árbol visible.

## 3.2) Capa base, capas intermedias y capa de escritura

En el discurso cotidiano, solemos dividir la pila en tres tramos con roles distintos. La **capa base** es la piedra angular declarada por `FROM`. Puede ser una distribución generalista como `ubuntu`, un sabor reducido como `alpine`, una base **distroless** que solo trae el *runtime* necesario para tu binario, o incluso `scratch`, que representa un vacío absoluto desde el cual empaquetar **solo** tus artefactos. Elegir bien esta base define tu **superficie de ataque**, tu **tamaño**, tu **política de parches** y tu **modelo de compatibilidad** de *glibc/musl* y bibliotecas del sistema. Una base más grande te da utilidades y comodidad para depurar, pero arrastras más CVEs y peso; una base mínima reduce riesgos y ancho de banda, pero te exige construir fuera (multi-stage) y traer únicamente lo imprescindible.

Sobre esa base se apilan las **capas intermedias**, que son el resultado de cada paso de construcción que **modifica el filesystem**: instalación de paquetes, copia de binarios, creación de usuarios, consolidación de dependencias, limpieza de *build artifacts*. El orden de estas capas es una decisión de **ingeniería de caché**: lo que cambie con menos frecuencia debe ir primero para reutilizarlo más; lo volátil, más tarde para no invalidar innecesariamente todo el árbol. Por ejemplo, fijar dependencias del sistema y del lenguaje en capas tempranas y copiar el código fuente en un paso posterior permite que un cambio en el código no fuerce a reinstalar todo el mundo de paquetes. Esta estrategia, combinada con **multi-stage builds**, permite compilar en una imagen “pesada” y copiar solo los artefactos finales a una imagen “delgada”, manteniendo limpia la historia y reduciendo a mínimos la superficie de producción.

La **capa de escritura** aparece únicamente cuando la imagen se **ejecuta** como contenedor. No forma parte de la imagen, no tiene digest propio y no es persistente por diseño. Su papel es capturar, mediante *copy-on-write*, cualquier modificación que el proceso realice al filesystem en tiempo de ejecución: logs efímeros, archivos temporales, *caches* de corto plazo. Si reinicias el contenedor, esa capa desaparece; si necesitas **persistencia**, debes montar **volúmenes** o **bind mounts** que escapen del ciclo efímero y que, crucialmente, quedan fuera de la cadena de capas de la imagen. Cuando haces un `docker commit` o un *snapshot* en tu runtime para “guardar” el estado de un contenedor, lo que ocurre es que esa capa de escritura se **congela** y se empaqueta como **una nueva capa de solo lectura**, generando una **nueva imagen** cuyo manifiesto ahora la referencia. Es útil para iteraciones exploratorias, pero en pipelines reproducibles la práctica sana es reconstruir desde el Dockerfile para mantener trazabilidad y minimizar diferencias no declaradas.

Este modelo de tres tramos encaja de forma natural con lo que ya aprendiste sobre runtimes. **containerd** o **CRI-O** no “entienden” solo un tarball plano: administran **capas direccionables** y las montan como instantáneas mediante un **UnionFS**. Los **runtimes de bajo nivel** como `runc` o `crun` no saben de imágenes; reciben un **rootfs ya montado** y, a partir de ahí, aplican namespaces y cgroups para lanzar el proceso. Por eso, buena parte de la optimización de tiempos de arranque y consumo de disco ocurre **antes** de ejecutar nada: en cómo estructures tus capas, qué base elijas y cómo ordenes las modificaciones del filesystem durante la construcción.

---

## 3.2) Dockerfile / Containerfile

Si la **imagen** es el artefacto final, el **Dockerfile** (o **Containerfile**) es la **receta declarativa** que describe cómo construirla. Estos archivos de texto plano son interpretados por motores de construcción (Docker Build, BuildKit, Podman, Buildah) que ejecutan sus instrucciones de arriba hacia abajo, generando una pila de capas intermedias hasta llegar al resultado final. Lo fundamental es que cada instrucción que modifica el sistema de archivos genera una **capa inmutable**, que queda cacheada y puede reutilizarse en futuras construcciones. Esto convierte al Dockerfile en un lenguaje minimalista pero poderoso, que mezcla operaciones de sistema de archivos, configuración del entorno y metadatos de ejecución.

---

### 3.2.1 Instrucciones clave

**`FROM`**
Es siempre el punto de partida: indica la **imagen base** sobre la cual se construirá todo lo demás. Puede ser una distribución generalista (`ubuntu:22.04`), minimalista (`alpine:3.19`), distroless, o incluso `scratch` (vacío absoluto). El `FROM` fija tanto la herencia de bibliotecas como la superficie de ataque y el tamaño inicial de la imagen. Un cambio en el `FROM` invalida toda la cadena de caché, porque las capas siguientes dependen de esa base. En multi-stage builds, se pueden declarar múltiples `FROM` y copiar artefactos entre ellas.

**`RUN`**
Ejecuta comandos dentro de una capa temporal y guarda los resultados como parte del filesystem de la imagen. Es donde instalas paquetes (`RUN apt-get update && apt-get install -y curl`), compilas binarios o limpias dependencias. Cada `RUN` crea una nueva capa, así que es buena práctica encadenar comandos en una sola instrucción para reducir capas innecesarias. El resultado de un `RUN` es inmutable: no es un “script de arranque”, sino la modificación del snapshot de la imagen.

**`COPY` y `ADD`**
Permiten traer archivos desde el contexto de construcción al filesystem de la imagen. `COPY` es la opción preferida porque es explícita y solo copia; `ADD` además puede descomprimir archivos tar y descargar URLs, lo que introduce efectos secundarios a veces indeseados. Como regla, `COPY` para archivos locales, `ADD` solo si realmente necesitas su comportamiento adicional. Cada copia crea una nueva capa con esos archivos.

**`WORKDIR`**
Define el directorio de trabajo para las instrucciones siguientes. Si no existe, se crea automáticamente. Evita tener que encadenar `cd` en múltiples `RUN`, y asegura que `CMD` o `ENTRYPOINT` arranquen en el lugar correcto. Puede definirse varias veces; cada nueva redefine el contexto.

**`CMD`**
Establece el comando por defecto que se ejecutará cuando el contenedor arranque, salvo que el usuario provea uno distinto en `docker run`. Solo puede haber un `CMD` efectivo (el último en el archivo). Se recomienda usarlo para **parámetros por defecto**, no para el proceso principal fijo.

**`ENTRYPOINT`**
Define el proceso principal que **siempre** se ejecutará al arrancar el contenedor. Se puede combinar con `CMD`: el `ENTRYPOINT` fija el binario y el `CMD` añade argumentos por defecto. Por ejemplo:

```dockerfile
ENTRYPOINT ["nginx", "-g", "daemon off;"]
CMD ["-c", "/etc/nginx/nginx.conf"]
```

Aquí siempre arranca `nginx`, pero se puede sobreescribir la configuración con nuevos argumentos.

**`EXPOSE`**
Declara qué puertos escucha el contenedor. Es un metadato (no abre el puerto en el host). Sirve para documentar la intención y para que herramientas como Docker Compose o Kubernetes configuren automáticamente los mapeos o servicios.

**`ENV`**
Define variables de entorno persistentes en la imagen. Son útiles para configuración (paths, flags, locales). Deben usarse con cuidado: nunca incluir secretos ni credenciales. Todo lo que pongas en `ENV` será visible con un simple `docker inspect`.

**`VOLUME`**
Declara puntos de montaje persistentes para datos. Al ejecutar un contenedor con esa imagen, Docker o Podman crean un volumen anónimo ligado a ese path, salvo que el usuario especifique uno distinto. Es una forma de marcar directorios de estado (bases de datos, logs) que no deben vivir en la capa efímera de escritura.

---

### 3.2.2 Buenas prácticas en construcción

La escritura de un Dockerfile no es trivial; una mala receta puede generar imágenes **gigantescas, inseguras y difíciles de mantener**. Existen pautas consolidadas:

1. **Minimizar la base.** Usar imágenes pequeñas (`alpine`, `distroless`, `scratch`) reduce superficie de ataque y tamaño.
2. **Multi-stage builds.** Compilar en una imagen grande con todas las dependencias de build y copiar solo el binario final a una imagen mínima. Esto elimina artefactos y herramientas innecesarias en producción.
3. **Orden lógico de capas.** Poner pasos que cambian raramente primero (instalación de dependencias), y lo más volátil (copiar código fuente) al final. Así se maximiza la reutilización del caché.
4. **Evitar secretos en capas.** Nunca uses `RUN echo "password" > /file`. Cada capa queda registrada y accesible. Para credenciales, usar mecanismos externos (Docker secrets, Kubernetes Secrets, variables de entorno en runtime).
5. **Limpiar en la misma capa.** Si instalas paquetes, limpia caches (`apt-get clean && rm -rf /var/lib/apt/lists/*`) en la misma instrucción, para que no queden residuos en capas inmutables.
6. **Fijar versiones.** Siempre usar versiones explícitas de paquetes e imágenes base para asegurar reproducibilidad. `FROM ubuntu:latest` puede variar con el tiempo y romper builds.

Estas prácticas convierten un Dockerfile de “funciona en mi máquina” en un artefacto confiable y portable a clusters de producción.

---

### 3.2.3 Dockerfile vs Containerfile

Originalmente, el estándar de facto fue el **Dockerfile**, creado por Docker Inc. Sin embargo, la **OCI Image Spec** y el ecosistema alternativo (Podman, Buildah) adoptaron el mismo lenguaje de construcción, pero con un nombre distinto: **Containerfile**.

La diferencia es **nominal, no sintáctica**: un Containerfile acepta exactamente las mismas instrucciones que un Dockerfile. El cambio de nombre surgió para **desacoplar la idea de contenedor de la marca Docker**, subrayando que el formato pertenece al ecosistema abierto de OCI. En Fedora, Red Hat y el stack de Podman, verás que la convención es llamar a los archivos `Containerfile`, aunque puedes usar `Dockerfile` y seguirá funcionando. Buildah y Podman interpretan ambos nombres por igual.

Lo importante aquí es entender que **el lenguaje de construcción está estandarizado** y no es propiedad exclusiva de Docker. Esa estandarización permite que un mismo archivo funcione con `docker build`, `podman build` o incluso sistemas más avanzados como **Kaniko**, **BuildKit** o **Buildah** en entornos CI/CD o Kubernetes.

---

### 3.2.4 Cierre

El Dockerfile (o Containerfile) es, en esencia, **la receta declarativa que traduce requisitos de software en capas de imagen reproducibles**. Consta de instrucciones simples pero poderosas: `FROM` marca la base, `RUN` ejecuta pasos de instalación, `COPY` inyecta artefactos, `WORKDIR` fija contexto, `CMD` y `ENTRYPOINT` definen cómo arranca el contenedor, `EXPOSE` documenta puertos, `ENV` aporta configuración y `VOLUME` señala persistencia.

Construir imágenes es tanto un arte como una ciencia: elegir la base adecuada, diseñar el orden de capas con conciencia de caché, evitar filtraciones de secretos y aplicar multi-stage builds para minimizar el resultado son prácticas que distinguen a un entorno amateur de un pipeline de producción serio. Finalmente, comprender que “Dockerfile” y “Containerfile” son equivalentes y responden al mismo estándar OCI te prepara para moverte sin fricciones entre ecosistemas: desde Docker Desktop hasta Podman en Fedora, o desde un simple `docker build` en tu laptop hasta `kaniko` o `buildah` en un cluster de Kubernetes.

---

## 3.3) Registries y repositorios

Un **registro de contenedores** (container registry) es un **servidor de almacenamiento y distribución de imágenes**. Su papel es equivalente al de GitHub para el código: centraliza artefactos versionados, permite compartirlos entre equipos, integrarlos en pipelines automatizados, y distribuirlos a nodos de producción de forma eficiente y segura.

Cada imagen se almacena en el registro como un **repositorio**, que a su vez contiene múltiples versiones diferenciadas por **etiquetas** (`tags`). Cuando haces un `docker pull nginx:1.25`, estás pidiendo al cliente que vaya al registro por defecto (Docker Hub), busque el repositorio `library/nginx`, identifique la imagen marcada con la etiqueta `1.25`, descargue su manifiesto, verifique los *digests* de las capas y las obtenga si no están en caché local. El runtime luego monta esas capas y lanza el contenedor.

Los registros siguen el estándar **OCI Distribution Specification**, que define cómo subir (`push`), bajar (`pull`), listar y borrar artefactos. Esto garantiza que herramientas distintas (Docker, Podman, containerd, Buildah, Kaniko, crane) puedan interactuar con cualquier registro conforme a la especificación, sin depender de implementaciones propietarias.

---

### 3.3.1 Docker Hub

**Docker Hub** fue el primer registro público ampliamente adoptado y sigue siendo el más popular. Opera como el “registro por defecto” de Docker: si no especificas un hostname, el cliente asume `docker.io`. Docker Hub aloja tanto repositorios públicos (gratuitos) como privados (de pago), y sirve como centro de distribución para imágenes base oficiales como `ubuntu`, `alpine`, `node`, `nginx`, entre muchas otras.

La organización en Docker Hub es jerárquica: `usuario/repositorio:tag` o `organización/repositorio:tag`. Por ejemplo:

* `docker.io/library/alpine:3.19` → imagen oficial mantenida por Alpine Linux.
* `docker.io/angelbarrientos/app:1.0.0` → imagen personalizada bajo tu cuenta.

Una característica clave de Docker Hub son las **imágenes oficiales** (oficial images). Estas no tienen prefijo de usuario y están curadas por Docker en colaboración con los mantenedores de cada software. Suelen ser la base de muchas construcciones por su fiabilidad y actualizaciones frecuentes. Docker Hub también provee herramientas de *webhooks*, escaneo de vulnerabilidades, control de acceso y automatizaciones básicas de build.

Sin embargo, Docker Hub tiene limitaciones en entornos empresariales:

* Límites de *rate limiting* para pulls anónimos.
* Políticas de retención de imágenes para cuentas gratuitas.
* Dependencia de un servicio externo con disponibilidad global, lo que puede ser problemático para entornos aislados.

Por eso, muchas organizaciones complementan Docker Hub con registros privados o espejos locales para tener control y fiabilidad total.

---

### 3.3.2 Quay.io

**Quay.io** (propiedad de Red Hat) es un registro muy usado en entornos profesionales, especialmente en el ecosistema Kubernetes/OpenShift. A diferencia de Docker Hub, Quay.io pone fuerte énfasis en **seguridad, escaneo y automatización CI/CD**. Cada repositorio puede configurarse con políticas de escaneo de vulnerabilidades continuas usando Clair (un analizador de CVEs), firmas de contenido, control de acceso granular (equipos, organizaciones, permisos de lectura/escritura), y flujos de construcción automáticos.

Un aspecto interesante de Quay.io es que está diseñado para integrarse profundamente en pipelines modernos: soporta OAuth, tokens de robot para autenticación no interactiva, y se integra bien con OpenShift y Tekton. También permite “replicación geográfica” para mejorar tiempos de entrega de imágenes en clústeres distribuidos.

En nomenclatura, las imágenes se referencian como:
`quay.io/<organización>/<repositorio>:<tag>`
Por ejemplo:
`quay.io/redhat/ubi8-minimal:8.9`

Quay.io ofrece cuentas públicas gratuitas y planes empresariales, y muchas organizaciones lo usan como registro “intermedio” para publicar artefactos firmados antes de distribuirlos en sus entornos internos.

---

### 3.3.3 Red Hat Registry

**Red Hat Registry** (`registry.access.redhat.com` y `registry.redhat.io`) es el registro oficial de Red Hat, utilizado sobre todo para distribuir **UBI (Universal Base Images)** y componentes certificados para OpenShift. La gran diferencia con Docker Hub es que aquí no hablamos de imágenes comunitarias, sino de **artefactos certificados y con soporte comercial**.

Las imágenes UBI son especialmente relevantes: Red Hat permite que cualquiera las use como base incluso fuera de subscripciones Red Hat, ofreciendo imágenes minimalistas (`ubi-minimal`), normales (`ubi`), y con herramientas de build (`ubi-init`). Esto permite construir contenedores con bases estables, seguras y auditadas, que siguen el ciclo de parches de RHEL sin requerir acceso privilegiado a repositorios privados.

Para acceder a imágenes no públicas o a funciones avanzadas (como suscripciones con soporte), se utiliza autenticación con tokens de servicio. En OpenShift, esta integración es automática: el clúster autentica con Red Hat Registry para obtener imágenes base certificadas y componentes del stack. En pipelines CI/CD, se suele usar `podman login` o `docker login` con credenciales de servicio.

---

### 3.3.4 Etiquetas y versionado

Las **etiquetas** (`tags`) son el mecanismo humano para referirse a distintas versiones de una imagen dentro de un repositorio. Por convención, cada imagen tiene al menos dos etiquetas: una específica (por ejemplo, `1.25.3`) y una flotante (`latest`) que apunta a la versión más reciente.

Internamente, la etiqueta es simplemente un **alias a un manifiesto con un digest único**. Si haces `docker pull nginx:1.25.3`, el cliente resuelve la etiqueta a un digest (`sha256:...`) y descarga la imagen correspondiente. Si haces `docker pull nginx:latest`, simplemente estás usando una etiqueta flotante que puede cambiar en cualquier momento.

Las buenas prácticas de versionado son críticas:

* **Evitar `latest` en producción.** Es conveniente para desarrollo, pero peligroso en despliegues automatizados, ya que puede introducir cambios inesperados sin control.
* **Usar versionado semántico** (`MAJOR.MINOR.PATCH`), igual que en software. Permite identificar rápidamente la naturaleza de los cambios.
* **Etiquetas adicionales para ramas o canales.** Por ejemplo: `stable`, `beta`, `dev`, que apuntan a diferentes flujos de actualización.
* **Firmar y verificar imágenes.** Herramientas como cosign o Notary v2 permiten firmar los manifiestos y garantizar que la etiqueta realmente apunta al digest publicado por el equipo autorizado.

Un punto crucial es que **las etiquetas no son inmutables**, los **digests sí**. Una etiqueta puede reasignarse a otro digest en cualquier momento. Por eso, para garantizar despliegues reproducibles, Kubernetes y muchas plataformas permiten referirse directamente al **digest** en lugar de la etiqueta:

```yaml
image: nginx@sha256:cf9bbf1e6b2...
```

Esto asegura que aunque alguien cambie `nginx:1.25`, tu clúster seguirá usando exactamente la misma imagen.

---

### 3.3.5 Cierre

Los **registros** son el sistema circulatorio del ecosistema de contenedores. Permiten que imágenes viajen desde pipelines de construcción hasta clústeres de producción de manera estandarizada. **Docker Hub** domina el espacio público por su accesibilidad y rol histórico; **Quay.io** añade seguridad, control y CI/CD empresarial; **Red Hat Registry** ofrece estabilidad certificada y bases auditadas para entornos críticos.

Las **etiquetas y el versionado disciplinado** son la columna vertebral de la trazabilidad: definen qué imagen se despliega, cuándo y con qué garantías. Usarlas bien es tan importante como escribir un buen Dockerfile o elegir una base segura. Un error aquí puede significar que tu clúster ejecute una versión distinta de la que creías, o que una actualización automática rompa producción.

Entender profundamente registros, repositorios, tags y digests te da control real sobre tu cadena de suministro de software, algo imprescindible en el mundo moderno de DevOps y Kubernetes.

---




[1]: https://specs.opencontainers.org/image-spec/image-layout/?utm_source=chatgpt.com "The OpenContainers Image Layout Spec"
[2]: https://docs.docker.com/engine/storage/drivers/overlayfs-driver/?utm_source=chatgpt.com "OverlayFS storage driver"
[3]: https://docs.docker.com/reference/dockerfile/ "Dockerfile reference | Docker Docs
"
[4]: https://docs.docker.com/build/building/multi-stage/?utm_source=chatgpt.com "Multi-stage builds"
[5]: https://docs.docker.com/build/concepts/context/?utm_source=chatgpt.com "Build context"
[6]: https://docs.podman.io/en/v3.0/markdown/podman-build.1.html?utm_source=chatgpt.com "podman build [options] [context]"
[7]: https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-registry/?utm_source=chatgpt.com "What is a registry?"
[8]: https://docs.docker.com/reference/cli/docker/image/tag/?utm_source=chatgpt.com "docker image tag"
