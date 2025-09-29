# VI. Ecosistema moderno — Introducción

El ecosistema de contenedores nació con Docker, pero no se quedó ahí. Docker fue el gran catalizador que democratizó la tecnología: hizo accesible la creación de imágenes, la ejecución de contenedores y la distribución en masa. Sin embargo, con el tiempo, la comunidad y las grandes plataformas necesitaron **componentes más especializados, más seguros y más modulares**. Así surgieron proyectos como **Podman**, **Buildah**, **Skopeo**, **containerd** y **CRI-O**, cada uno atacando una parte del ciclo de vida con mayor foco y, sobre todo, siguiendo los estándares de la **Open Container Initiative (OCI)**.

Hoy, cuando hablamos de contenedores en producción, hablamos de un ecosistema que se apoya en runtimes estandarizados (runc, crun), en motores que cumplen con CRI para hablar con Kubernetes, en herramientas que permiten construir y distribuir imágenes sin depender de un demonio central, y en prácticas que hacen hincapié en seguridad, portabilidad y mínima superficie de ataque. Docker sigue siendo excelente como entorno de desarrollo, pero la operación moderna se ha diversificado hacia alternativas más ligeras y seguras que responden a las necesidades de clusters multiusuario, rootless y cloud-native.

En este contexto, Podman se ha vuelto un protagonista clave, junto a CRI-O y containerd, y complementado por Buildah y Skopeo. Por eso vale la pena detenerse en cada uno: entender qué problema resolvieron, qué los diferencia de Docker y cómo encajan en un ecosistema más amplio que no depende de una sola herramienta, sino de un conjunto de piezas interoperables.

---

## 1) Podman y rootless containers

**Podman** es, en apariencia, un reemplazo directo de Docker: los mismos comandos (`run`, `ps`, `stop`, `rm`), la misma lógica de imágenes y contenedores, incluso la posibilidad de usar `docker-compose` con complementos. Pero debajo de la superficie hay diferencias muy importantes.

La más notoria es que **Podman no usa un daemon central**. En Docker, todo pasa a través de `dockerd`, un proceso que corre como root, escucha en un socket y controla contenedores e imágenes. Podman rompe con eso: no hay daemon corriendo en segundo plano. Cada contenedor es un proceso hijo directo del usuario que lo lanzó, gestionado por systemd cuando corresponde. Esto cambia por completo el modelo de seguridad y de administración.

Esa diferencia se enlaza con otra revolución: **los contenedores rootless**. Con Docker, si quieres ejecutar contenedores como usuario normal, dependes de configuraciones adicionales y no todo está soportado. Podman, en cambio, nació para que un usuario sin privilegios pueda lanzar contenedores de manera segura. Esto se logra gracias a los **user namespaces** del kernel: dentro del contenedor pareces root, pero en el host eres un usuario común sin permisos especiales. Es decir, el contenedor tiene poder en su mundo, pero fuera de él no puede dañar el sistema. En entornos multiusuario (laboratorios, universidades, clusters compartidos), esto elimina una gran superficie de ataque que Docker dejaba abierta.

En la práctica, las diferencias se notan en varios puntos:

* **Modelo de procesos:** con Docker, los contenedores son hijos del daemon; con Podman, son hijos directos del usuario, lo que hace más claro rastrear procesos en el `ps` del host.
* **Seguridad:** Podman rootless evita que un fallo en un contenedor se traduzca en privilegios root sobre el host. Además, se integra de forma nativa con SELinux y cgroups v2.
* **Compatibilidad:** Podman entiende imágenes y comandos Docker, pero añade funciones propias, como la posibilidad de crear pods nativamente (grupos de contenedores con red compartida).

Ahora bien, el obstáculo cultural es lo que llamas “memoria muscular”. Después de años escribiendo `docker run`, cuesta recordar que el comando es `podman run`. La solución práctica que muchos adoptan es crear un **alias**:

```bash
alias docker=podman
```

Con este truco, puedes seguir escribiendo `docker ps`, `docker run` o `docker logs`, pero en realidad estarás usando Podman. Esto suaviza la curva de transición y permite que poco a poco te familiarices con Podman sin romper tu flujo de trabajo. Incluso Red Hat lo promueve en sus guías, porque sabe que el músculo “docker” sigue vivo en la comunidad.

En resumen, Podman no es solo “otro Docker”. Es un paso adelante hacia un modelo sin daemon, más seguro y apto para rootless. Es compatible con imágenes y comandos, lo que lo hace un sustituto natural, y además añade capacidades que lo acercan a Kubernetes (como los pods). Para alguien que ha usado Docker por años, la transición es casi invisible si usas el alias, pero el trasfondo es mucho más moderno y seguro.

---

## 2) Buildah y Skopeo

El ecosistema de contenedores no se limita a correr aplicaciones dentro de cajas aisladas: también implica **construir** esas cajas y **moverlas** de un lugar a otro de manera segura. Docker resolvió ambos problemas con un único demonio (`dockerd`), que servía a la vez como motor de ejecución, constructor de imágenes y gestor de distribución. Pero esta concentración de funciones en un solo proceso root trajo críticas: un daemon gordo y privilegiado que lo controla todo significa más superficie de ataque y menos flexibilidad.

Aquí entran en juego dos piezas clave del mundo Red Hat/OCI: **Buildah** y **Skopeo**. Ambas nacieron con un propósito: separar responsabilidades que antes estaban centralizadas en Docker, siguiendo la filosofía *Unix way* de “haz una cosa y hazla bien”.

---

### 2.1) Buildah: construcción sin demonio

**Buildah** es una herramienta especializada en la **construcción de imágenes de contenedores**, pero con una gran diferencia respecto a Docker: **no necesita un demonio corriendo en segundo plano**. En lugar de hablar con un `dockerd`, Buildah trabaja directamente con las bibliotecas de bajo nivel (`libpod` y `runc`/`crun`), creando y montando root filesystems para luego empaquetarlos como imágenes OCI.

Esto tiene varias consecuencias prácticas:

1. **Seguridad y simplicidad.** Al no depender de un demonio root, Buildah puede ejecutarse como usuario normal (rootless), reduciendo riesgos de seguridad. Cada construcción es un proceso independiente, sin necesidad de un servicio privilegiado que escuche en un socket.

2. **Flexibilidad.** Buildah no está limitado a usar Dockerfile. Puedes construir imágenes a partir de un Dockerfile/Containerfile estándar, pero también puedes usar comandos de bajo nivel para ir añadiendo capas paso a paso: crear una imagen desde cero (`scratch`), añadir archivos manualmente, ejecutar comandos en un contenedor temporal y luego comprometer los cambios en una capa. Esto lo hace ideal para escenarios donde quieres control absoluto sobre el resultado.

3. **Integración con Podman.** Buildah y Podman son hermanos: Podman corre contenedores, Buildah construye imágenes. De hecho, cuando haces `podman build`, internamente se apoya en Buildah. La idea es que en sistemas modernos ya no necesitas Docker para ninguna de las dos cosas: Podman + Buildah cubren la ejecución y la construcción de manera modular.

Ejemplo simple de uso con un Dockerfile:

```bash
buildah bud -t miapp:1.0 .
```

Ejemplo de construcción manual sin Dockerfile (build script estilo “artesanal”):

```bash
ctr=$(buildah from scratch)
mnt=$(buildah mount $ctr)
echo "Hola mundo" > $mnt/index.html
buildah config --cmd "cat /index.html" $ctr
buildah commit $ctr miapp:minimal
```

Aquí no hubo Dockerfile, ni daemon, ni dockerd. Solo un proceso que creó un rootfs, le añadió un archivo, definió un comando y lo empaquetó como imagen OCI.

---

### 2.2) Skopeo: copia y firma de imágenes

Si Buildah responde a la pregunta “¿cómo construyo imágenes?”, **Skopeo** responde a la otra gran pregunta: “¿cómo las muevo y valido de forma segura?”.

Skopeo es una herramienta para **inspeccionar, copiar y firmar imágenes** en registros sin necesidad de descargarlas o de tener un demonio local. Su punto fuerte es que puede interactuar directamente con registros remotos usando el estándar OCI Distribution.

Con Skopeo puedes:

* **Inspeccionar** una imagen en un registro sin bajarla:

```bash
skopeo inspect docker://docker.io/library/alpine:3.19
```

Esto devuelve el manifiesto (capas, digests, labels, arquitectura) sin necesidad de hacer un `pull`. Muy útil para validar antes de decidir si quieres descargar algo.

* **Copiar imágenes entre registros**:

```bash
skopeo copy docker://quay.io/miorg/app:1.0 docker://registry.local:5000/app:1.0
```

Aquí transfieres una imagen directamente de Quay.io a tu registro privado sin necesidad de descargarla localmente. Esto acelera pipelines y evita ocupar espacio en la máquina intermedia.

* **Firmar imágenes** y **verificar firmas**:
  Skopeo se integra con tecnologías como **cosign** y el proyecto **Notary v2**, permitiendo agregar firmas criptográficas a los manifiestos. Esto asegura que la imagen que vas a desplegar realmente fue publicada por quien dice haberla publicado, y que nadie la manipuló en tránsito. En tiempos de cadenas de suministro complejas, esta verificación es esencial.

* **Trabajar con múltiples transportes.** Skopeo entiende no solo registros Docker/OCI (`docker://`), sino también directorios (`dir://`), tarballs (`docker-archive://`), volúmenes de almacenamiento locales (`containers-storage://`). Esto lo convierte en una navaja suiza para mover imágenes entre distintos formatos y contextos.

---

### 2.3) La pareja Buildah + Skopeo

Juntas, estas dos herramientas marcan un cambio de paradigma respecto al “monolito Docker”:

* **Buildah** se centra en la construcción, sin daemon, con soporte rootless, flexible y reproducible.
* **Skopeo** se centra en el transporte y la seguridad, permitiendo mover imágenes de un registro a otro, inspeccionarlas y validarlas sin ensuciar el entorno local.

Ambas se integran naturalmente con **Podman**, formando un stack modular: **Podman corre contenedores, Buildah construye imágenes, Skopeo mueve y firma imágenes**. Este trío sustituye a lo que antes hacía `dockerd`, pero con menos superficie de ataque y siguiendo los estándares abiertos de OCI.

---

Buildah y Skopeo representan la maduración del ecosistema: el paso de un todo-en-uno centralizado a un conjunto de herramientas pequeñas, especializadas y seguras. Para un desarrollador que viene de Docker, al principio parecen “más complicadas”, porque implican aprender varias utilidades en vez de un solo comando mágico. Pero en la práctica ofrecen mayor control, cumplen con estándares abiertos y se integran mejor en entornos rootless y multiusuario.

Con Buildah aprendes a construir imágenes sin depender de un daemon privilegiado, y con Skopeo a moverlas e inspeccionarlas sin fricción. Con ambas en tu cinturón, entiendes que los contenedores modernos no giran alrededor de un único programa, sino de un ecosistema de piezas que encajan como Lego.

---

## 3) containerd y CRI-O

Cuando hablamos de Kubernetes, lo primero que hay que tener claro es que Kubernetes **no ejecuta contenedores directamente**. Kubernetes es un **orquestador**, un gran director de orquesta que dice qué debe correr, dónde y cómo, pero no es quien toca los instrumentos. El componente del nodo que sí se encarga de hablar con el kernel y arrancar los contenedores se llama **runtime de contenedores**. Para poder comunicarse con distintos runtimes, Kubernetes definió una interfaz estándar: la **Container Runtime Interface (CRI)**.

Aquí entran nuestros protagonistas: **containerd** y **CRI-O**. Ambos son implementaciones que cumplen la CRI y que, en última instancia, invocan a runtimes de bajo nivel como `runc` o `crun` para hablar con el kernel. Es decir, si Kubernetes es el director de orquesta, containerd y CRI-O son los intérpretes que traducen sus órdenes en procesos reales que viven en los nodos.

---

### 3.1) containerd: el motor generalista

**containerd** nació dentro de Docker como su componente interno para manejar la vida de los contenedores: descargar imágenes, gestionar snapshots, ejecutar, parar y eliminar. Con el tiempo se emancipó, se donó a la CNCF (Cloud Native Computing Foundation) y hoy es un **proyecto graduado**, estable y ampliamente usado.

Su filosofía es la de ser un **motor generalista**. No es una plataforma de usuario como Docker ni una pieza exclusiva de Kubernetes: es un demonio que puede ser embebido en múltiples sistemas. Docker lo usa bajo el capó (cuando corres `docker run`, en realidad Docker CLI → dockerd → containerd → runc). Kubernetes lo usa a través de la CRI (`kubelet` habla con containerd → containerd ejecuta los contenedores). Y otros proyectos, como Firecracker o Kata Containers, también lo integran.

Containerd, además, maneja todo el ciclo de imágenes: descarga desde registros, almacena en capas, administra snapshots (overlayfs, btrfs, zfs), gestiona volúmenes temporales y expone una API gRPC clara. Su modularidad le permite ser el “motor universal” del ecosistema cloud-native: ligero, confiable y con soporte tanto en Linux como en Windows.

Ejemplo práctico: en una instalación moderna de Kubernetes sin Docker, los nodos usan containerd como runtime. Si ejecutas `kubectl get pods`, detrás de bambalinas kubelet se comunica con containerd, este con runc, y finalmente el kernel crea los namespaces y arranca el proceso. El usuario nunca lo ve, pero containerd está en el corazón del flujo.

---

### 3.2) CRI-O: el especialista en Kubernetes

**CRI-O**, por otro lado, nació con un objetivo más enfocado: ser el **runtime de alto nivel diseñado específicamente para Kubernetes**. Su nombre lo dice todo: **CRI + Open**. A diferencia de containerd, CRI-O no busca ser un motor generalista que sirva para Docker y para otros sistemas. Su propósito es cumplir exactamente lo que pide Kubernetes, ni más ni menos.

Esto tiene varias implicaciones:

* **Simplicidad:** CRI-O no implementa funcionalidades que no estén en la CRI. Por ejemplo, no ofrece APIs extra para manejar imágenes fuera del contexto de Kubernetes. Todo lo que hace está alineado al kubelet.
* **Integración con Red Hat y OpenShift:** CRI-O es el runtime por defecto en OpenShift, donde se combina con Podman, Buildah y Skopeo para un stack completamente rootless, modular y seguro.
* **Seguridad:** al estar pensado para Kubernetes, CRI-O tiene un fuerte énfasis en políticas de seguridad, perfiles de seccomp, SELinux y AppArmor. Se integra con herramientas como Open Policy Agent y las **Security Context Constraints** de OpenShift.
* **Eficiencia:** al no cargar con extras, CRI-O es ligero y rápido para escenarios de clúster, donde se busca maximizar densidad de pods y minimizar overhead.

En resumen: **containerd es versátil y multipropósito**, mientras que **CRI-O es minimalista y enfocado en Kubernetes**. Ambos terminan delegando la ejecución a runtimes OCI (`runc`, `crun`), pero sus filosofías de diseño divergen: uno como motor universal, otro como engrane especializado de un engranaje mayor.

---

### 3.3) Diferencias de enfoque

La gran diferencia entre containerd y CRI-O es filosófica:

* **containerd** quiere ser el **motor estándar de la industria**, un bloque básico que se puede usar tanto en Docker, como en Kubernetes, como en otras plataformas. Su enfoque es generalista, modular y extensible.
* **CRI-O** quiere ser el **runtime puro para Kubernetes**, sin ambiciones más allá. Su enfoque es minimalista, seguro y alineado estrechamente con Red Hat y la comunidad K8s.

En la práctica, si instalas Kubernetes en la mayoría de distribuciones modernas (Ubuntu, Debian, Fedora, etc.), lo más común es encontrar **containerd** como runtime. Si instalas OpenShift o ecosistemas Red Hat, encontrarás **CRI-O**. Ambos son soportados oficialmente por Kubernetes.

---

Entender containerd y CRI-O es entender que **Docker ya no es el runtime de Kubernetes**. Desde la versión 1.24, Kubernetes retiró el soporte a “dockershim”, esa capa intermedia que permitía hablar con Docker Engine. Hoy, el kubelet solo habla con runtimes que cumplen CRI, y ahí los grandes protagonistas son containerd y CRI-O.

Containerd sigue siendo la opción más universal, adoptada por la mayoría de distribuciones y cloud providers. CRI-O es la opción más estricta y especializada, preferida en entornos Red Hat y OpenShift. Ambos, al final, comparten la misma base: runtimes OCI como runc o crun, que son los que realmente crean el proceso en el kernel.

Con esto cerramos el viaje del **ecosistema moderno**: partimos de Podman y la ejecución rootless, pasamos por Buildah y Skopeo para la construcción y movimiento de imágenes, y culminamos con containerd y CRI-O como los pilares de Kubernetes. El siguiente paso natural es adentrarnos en **Kubernetes mismo**, ya no como una caja negra, sino entendiendo cómo está construido sobre estas piezas y por qué necesita de ellas.
