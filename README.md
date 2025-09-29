# Temario: Fundamentos de Contenedores (antes de Kubernetes)

Esta guía nace con un objetivo claro: **entender de verdad qué son los contenedores, cómo funcionan por dentro y cómo se administran en la práctica**, antes de dar el salto a Kubernetes.

Más que una colección de comandos rápidos, este material está pensado como un **camino de estudio**. Cada tema se desarrolla con detalle, para que no te quedes en “picar botones”, sino que comprendas qué ocurre en el sistema operativo cuando creas, corres o eliminas un contenedor. La idea es que, al terminar, tengas la base sólida para trabajar con Docker, Podman, Buildah, Skopeo, containerd o CRI-O, y entiendas cómo encajan en el ecosistema moderno.

La idea central es que, antes de entrar en Kubernetes, es necesario entender bien la anatomía de un contenedor. De esta manera, en lugar de aprender a “picar botones” sin contexto, podrás comprender qué ocurre por debajo, por qué ocurre y cuáles son las mejores prácticas para trabajar con seguridad y eficiencia.

## [**I. Introducción y conceptos base**](./introduccion.md)

1. **Qué es un contenedor y qué problema resuelve**

    * Diferencia con máquinas virtuales.
    * Conceptos: imagen, contenedor, registry.
    * Caso práctico: “funciona en mi máquina”.
2. **Historia breve**

    * Docker y su papel en la popularización.
    * Surgimiento del estándar OCI.
    * Aparición de Podman, Buildah, Skopeo.

---

## [**II. Arquitectura y componentes técnicos**](./arquitectura.md)

1. **Cómo funciona un contenedor en Linux**

    * Kernel compartido.
    * **Namespaces** (PID, Network, Mount, UTS, IPC, User).
    * **cgroups** (control de CPU, memoria, I/O).
    * Concepto de aislamiento.
2. **Runtimes de contenedores**

    * runc, crun.
    * Diferencias entre Docker, containerd y CRI-O.
3. **Seguridad básica**

    * Contenedores root vs rootless.
    * Capabilities de Linux.
    * SELinux/AppArmor (visión general).

---

## [**III. Imágenes y construcción**](./imagenes.md)

1. **Estructura de una imagen**

    * Capas y sistema de archivos UnionFS.
    * Capa base, capas intermedias, capa de escritura.
2. **Dockerfile / Containerfile**

    * Instrucciones clave: `FROM`, `RUN`, `COPY`, `WORKDIR`, `CMD`, `ENTRYPOINT`, `EXPOSE`, `ENV`, `VOLUME`.
    * Buenas prácticas (multi-stage builds, minimizar tamaño, evitar secretos).
    * Diferencias entre Dockerfile y Containerfile (Podman).
3. **Registries y repositorios**

    * Docker Hub, Quay.io, Red Hat registry.
    * Etiquetas (`tags`) y versionado.

---

## [**IV. Orquestación local de contenedores**](./orquestacion.md)

1. **Docker Compose / Podman Compose**

    * Estructura de un `docker-compose.yml`.
    * Servicios, redes, volúmenes, dependencias.
    * Variables de entorno y `.env`.
    * Diferencias entre `docker-compose` y `podman-compose`.
2. **Networking en contenedores**

    * Tipos de redes: bridge, host, none.
    * Puertos expuestos vs publicados.
    * Redes personalizadas en Compose.

---

## [**V. Operación y administración**](./operacion.md)

1. **Ciclo de vida de contenedores**

    * Crear, correr, detener, eliminar.
    * Logs y debugging (`exec`, `logs`, `inspect`).
2. **Almacenamiento**

    * Volúmenes vs bind mounts.
    * Persistencia de datos.
    * Buenas prácticas de persistencia.
3. **Procesos y monitoreo**

    * Cómo ver qué contenedores corren (ps/top).
    * Uso de recursos con `stats`.

---

## [**VI. Ecosistema moderno**](./ecosistema.md)

1. **Podman y rootless containers**

    * Diferencias prácticas con Docker.
    * `alias docker=podman`.
2. **Buildah y Skopeo**

    * Construcción sin demonio.
    * Copia y firma de imágenes.
3. **containerd y CRI-O**

    * Su papel en Kubernetes.
    * Diferencias de enfoque.

