# Glosario de conceptos básicos en contenedores y Linux

### **VM (Virtual Machine / Máquina Virtual)**

Un entorno completo que simula un sistema operativo entero sobre un hipervisor. Cada VM incluye su propio kernel, drivers y aplicaciones. Es más aislado, pero más pesado que un contenedor.

---

### **Kernel**

El “corazón” del sistema operativo Linux. Es la capa que se comunica directamente con el hardware y expone servicios básicos a los procesos: memoria, CPU, archivos, red. Todos los contenedores comparten el mismo kernel del host.

---

### **Proceso**

Una instancia en ejecución de un programa. Cada proceso tiene su propio espacio de memoria, identificador único (PID) y puede crear procesos hijos. En Linux, los contenedores no son más que procesos a los que el kernel aplica aislamiento.

---

### **PID (Process ID)**

El **identificador de proceso**. Cada proceso en Linux recibe un número único (PID). El PID `1` es especial: en un sistema normal es `systemd`, y en un contenedor puede ser tu aplicación o un init ligero.

---

### **Namespace**

Mecanismo del kernel de Linux que **aísla** un recurso del sistema. Cada namespace crea una vista independiente para los procesos que están dentro de él. Ejemplo: dos procesos en distintos *network namespaces* pueden usar el puerto 80 al mismo tiempo, porque cada uno “cree” que tiene su propia red.

---

### **Tipos de namespaces** (los más usados en contenedores)

* **mnt (Mount)**: aísla los puntos de montaje y el sistema de archivos.
* **pid (Process)**: aísla los procesos y su árbol de PIDs.
* **net (Network)**: aísla interfaces de red, IPs, tablas de rutas, puertos.
* **uts (UNIX Timesharing System)**: aísla el `hostname` y `domainname`.
* **ipc (Inter-Process Communication)**: aísla mecanismos de comunicación entre procesos (colas de mensajes, semáforos, memoria compartida).
* **user (User)**: aísla los identificadores de usuario y grupo (UID/GID), permite rootless containers.
* **cgroup**: aísla la vista de la jerarquía de cgroups.

---

### **IPC (Inter-Process Communication)**

Conjunto de mecanismos que permiten que procesos distintos se comuniquen entre sí: memoria compartida, colas de mensajes, semáforos. En contenedores, cada IPC namespace asegura que los procesos dentro de un contenedor no interfieran con otros.

---

### **cgroups (Control Groups)**

Subsistema del kernel que permite **limitar y contabilizar recursos** usados por procesos. Ejemplo: puedes decir que un grupo de procesos no use más del 25% de CPU o más de 512 MB de RAM. Los contenedores dependen de cgroups para no saturar el host.

---

### **runc / crun**

Implementaciones de runtimes de bajo nivel que crean contenedores según la especificación OCI. Son los que realmente llaman al kernel para aplicar namespaces y cgroups a un proceso.

---

### **OCI (Open Container Initiative)**

Organización que define los estándares de contenedores:

1. **OCI Image Spec** → cómo deben estar empaquetadas las imágenes.
2. **OCI Runtime Spec** → cómo ejecutar un contenedor a partir de esa imagen.

---

### **containerd / CRI-O**

Runtimes de nivel superior que implementan la API que Kubernetes entiende (CRI).

* **containerd**: heredado de Docker, genérico.
* **CRI-O**: creado por Red Hat, enfocado solo en Kubernetes.

---

### **Podman**

Herramienta compatible con Docker CLI, pero sin demonio root. Usa las mismas bases (namespaces + cgroups + runtimes) y es preferida en OpenShift por seguridad.

---

### **rootless container**

Contenedor ejecutado sin permisos de superusuario (root). Gracias al **user namespace**, dentro parece que eres root, pero en el host solo eres un usuario común. Esto reduce riesgos de seguridad.

---

### **UnionFS (Union File System)**

Tipo de sistema de archivos que permite **apilar capas** de solo lectura y una capa de escritura encima. Es lo que usan las imágenes de contenedor: tu contenedor parece un filesystem completo, pero en realidad son varias capas montadas una sobre otra.

---

### **OCI Bundle**

Directorio con un rootfs (sistema de archivos del contenedor) y un `config.json` que describe cómo debe ejecutarse. El runtime (runc, crun) usa ese bundle para crear el contenedor.

---
