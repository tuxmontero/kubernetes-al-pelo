# Configuración del jumpbox

En este laboratorio configurarás una de las cuatro máquinas como `jumpbox`. Esta máquina se utilizará para ejecutar comandos durante todo el tutorial. Aunque se utiliza una máquina dedicada para garantizar la consistencia, estos comandos también pueden ejecutarse desde prácticamente cualquier máquina, incluida tu estación de trabajo personal con macOS o Linux.

Piensa en el `jumpbox` como la máquina de administración que usarás como base para configurar tu clúster de Kubernetes desde cero. Antes de comenzar, necesitamos instalar algunas utilidades de línea de comandos y clonar este repositorio adaptado, que contiene los archivos de configuración y las plantillas utilizadas durante el tutorial.

Inicia sesión en el `jumpbox`:

```bash
ssh root@jumpbox
```

Todos los comandos se ejecutarán como el usuario `root`. Esto se hace por conveniencia y ayuda a reducir la cantidad de comandos necesarios para configurar todo.

### Instalar utilidades de línea de comandos

Ahora que has iniciado sesión en el `jumpbox` como usuario `root`, instalarás las utilidades de línea de comandos que se utilizarán para realizar varias tareas durante el tutorial.

```bash
{
  apt-get update
  apt-get -y install wget curl vim openssl git
}
```

### Sincronizar el repositorio de GitHub

Ahora descarga una copia de este tutorial adaptado. Clona el repositorio git con el comando `git`:

```bash
git clone --depth 1 \
  https://github.com/tuxmontero/kubernetes-al-pelo.git
```

Cambia al directorio `kubernetes-al-pelo`:

```bash
cd kubernetes-al-pelo
```

Este será el directorio de trabajo para el resto del tutorial. Si alguna vez te pierdes, ejecuta el comando `pwd` para verificar que estás en el directorio correcto al ejecutar comandos en el `jumpbox`:

```bash
pwd
```

```text
/root/kubernetes-al-pelo
```

### Descargar binarios

En esta sección descargarás los binarios de los distintos componentes de Kubernetes. Los binarios se almacenarán en el directorio `downloads` del `jumpbox`, lo que reducirá el ancho de banda de Internet necesario para completar este tutorial, ya que evitaremos descargarlos varias veces para cada máquina del clúster de Kubernetes.

Los binarios que se descargarán aparecen en el archivo `downloads-amd64.txt` o `downloads-arm64.txt`, según la arquitectura de tu hardware. Puedes revisar el archivo con el comando `cat`:

```bash
cat downloads-$(dpkg --print-architecture).txt
```

Descarga los binarios en un directorio llamado `downloads` usando el comando `wget`:

```bash
wget -q --show-progress \
  --https-only \
  --timestamping \
  -P downloads \
  -i downloads-$(dpkg --print-architecture).txt
```

Según la velocidad de tu conexión a Internet, la descarga de más de `500` megabytes de binarios puede tardar un tiempo. Cuando termine la descarga, puedes listarlos con el comando `ls`:

```bash
ls -oh downloads
```

Extrae los binarios de los componentes desde los archivos de la versión y organízalos dentro del directorio `downloads`.

```bash
{
  ARCH=$(dpkg --print-architecture)
  mkdir -p downloads/{client,cni-plugins,controller,worker}
  tar -xvf downloads/crictl-v1.32.0-linux-${ARCH}.tar.gz \
    -C downloads/worker/
  tar -xvf downloads/containerd-2.1.0-beta.0-linux-${ARCH}.tar.gz \
    --strip-components 1 \
    -C downloads/worker/
  tar -xvf downloads/cni-plugins-linux-${ARCH}-v1.6.2.tgz \
    -C downloads/cni-plugins/
  tar -xvf downloads/etcd-v3.6.0-rc.3-linux-${ARCH}.tar.gz \
    -C downloads/ \
    --strip-components 1 \
    etcd-v3.6.0-rc.3-linux-${ARCH}/etcdctl \
    etcd-v3.6.0-rc.3-linux-${ARCH}/etcd
  mv downloads/{etcdctl,kubectl} downloads/client/
  mv downloads/{etcd,kube-apiserver,kube-controller-manager,kube-scheduler} \
    downloads/controller/
  mv downloads/{kubelet,kube-proxy} downloads/worker/
  mv downloads/runc.${ARCH} downloads/worker/runc
}
```

```bash
rm -rf downloads/*gz
```

Haz que los binarios sean ejecutables.

```bash
{
  chmod +x downloads/{client,cni-plugins,controller,worker}/*
}
```

### Instalar kubectl

En esta sección instalarás `kubectl`, la herramienta oficial de línea de comandos del cliente de Kubernetes, en la máquina `jumpbox`. `kubectl` se utilizará para interactuar con el plano de control de Kubernetes una vez aprovisionado el clúster más adelante en este tutorial.

Usa el comando `chmod` para hacer ejecutable el binario `kubectl` y muévelo al directorio `/usr/local/bin/`:

```bash
{
  cp downloads/client/kubectl /usr/local/bin/
}
```

En este punto `kubectl` está instalado. Puedes verificarlo ejecutando el comando `kubectl`:

```bash
kubectl version --client
```

```text
Client Version: v1.32.3
Kustomize Version: v5.5.0
```

En este punto, el `jumpbox` está configurado con todas las herramientas y utilidades de línea de comandos necesarias para completar los laboratorios de este tutorial.

Siguiente: [aprovisionamiento de recursos de cómputo](03-compute-resources.md)
