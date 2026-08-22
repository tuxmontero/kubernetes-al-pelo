# Inicialización de los nodos de trabajo de Kubernetes

En este laboratorio inicializarás dos nodos de trabajo de Kubernetes. Se instalarán los siguientes componentes: [runc](https://github.com/opencontainers/runc), [complementos de red de contenedores](https://github.com/containernetworking/cni), [containerd](https://github.com/containerd/containerd), [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet) y [kube-proxy](https://kubernetes.io/docs/concepts/cluster-administration/proxies).

## Prerrequisitos

Los comandos de esta sección deben ejecutarse desde el `jumpbox`.

Copia los binarios de Kubernetes y los archivos de unidades de systemd a cada instancia de trabajo:

```bash
for HOST in worker-0 worker-1; do
  SUBNET=$(grep ${HOST} machines.txt | cut -d " " -f 4)
  sed "s|SUBNET|$SUBNET|g" \
    configs/10-bridge.conf > 10-bridge.conf

  sed "s|SUBNET|$SUBNET|g" \
    configs/kubelet-config.yaml > kubelet-config.yaml

  scp 10-bridge.conf kubelet-config.yaml \
  vagrant@${HOST}:~/
done
```

```bash
for HOST in worker-0 worker-1; do
  scp \
    downloads/worker/* \
    downloads/client/kubectl \
    configs/99-loopback.conf \
    configs/containerd-config.toml \
    configs/kube-proxy-config.yaml \
    units/containerd.service \
    units/kubelet.service \
    units/kube-proxy.service \
    vagrant@${HOST}:~/
done
```

```bash
for HOST in worker-0 worker-1; do
  scp \
    downloads/cni-plugins/* \
    vagrant@${HOST}:~/cni-plugins/
done
```

Los comandos de la siguiente sección deben ejecutarse en cada instancia de trabajo: `worker-0` y `worker-1`. Inicia sesión en la instancia de trabajo usando el comando `ssh`. Ejemplo:

```bash
ssh vagrant@worker-0
```

## Aprovisionar un nodo de trabajo de Kubernetes

Instala las dependencias del sistema operativo:

```bash
sudo apt update
sudo apt -y install socat conntrack ipset kmod
```

> El binario `socat` habilita la compatibilidad con el comando `kubectl port-forward`.

Deshabilitar el intercambio (swap)

Kubernetes ofrece compatibilidad limitada con el uso de memoria de intercambio, ya que es difícil proporcionar garantías y contabilizar el uso de memoria de los pods cuando interviene el intercambio.

Verifica si el intercambio está deshabilitado:

```bash
swapon --show
```

Si la salida está vacía, el intercambio está deshabilitado. Si está habilitado, ejecuta el siguiente comando para deshabilitarlo de inmediato:

```bash
swapoff -a
```

> Para asegurarte de que el intercambio permanezca deshabilitado después de reiniciar, consulta la documentación de tu distribución de Linux.

Crea los directorios de instalación:

```bash
sudo mkdir -p \
  /etc/cni/net.d \
  /opt/cni/bin \
  /var/lib/kubelet \
  /var/lib/kube-proxy \
  /var/lib/kubernetes \
  /var/run/kubernetes
```

Instala los binarios del nodo de trabajo:

```bash
sudo mv crictl kube-proxy kubelet runc \
  /usr/local/bin/
sudo mv containerd containerd-shim-runc-v2 containerd-stress /bin/
sudo mv cni-plugins/* /opt/cni/bin/
```

### Configurar la red CNI

Crea el archivo de configuración de red `bridge`:

```bash
sudo mv 10-bridge.conf 99-loopback.conf /etc/cni/net.d/
```

Para asegurarte de que el tráfico de red que atraviesa la red CNI `bridge` sea procesado por `iptables`, carga y configura el módulo del kernel `br-netfilter`:

```bash
sudo modprobe br-netfilter
echo "br-netfilter" | sudo tee -a /etc/modules-load.d/modules.conf
```

```bash
echo "net.bridge.bridge-nf-call-iptables = 1" \
  | sudo tee -a /etc/sysctl.d/kubernetes.conf > /dev/null

echo "net.bridge.bridge-nf-call-ip6tables = 1" \
  | sudo tee -a /etc/sysctl.d/kubernetes.conf > /dev/null

sudo sysctl -p /etc/sysctl.d/kubernetes.conf
```

### Configurar containerd

Instala los archivos de configuración de `containerd`:

```bash
sudo mkdir -p /etc/containerd/
sudo mv containerd-config.toml /etc/containerd/config.toml
sudo mv containerd.service /etc/systemd/system/
```

### Configurar Kubelet

Crea el archivo de configuración `kubelet-config.yaml`:

```bash
sudo mv kubelet-config.yaml /var/lib/kubelet/
sudo mv kubelet.service /etc/systemd/system/
```

### Configurar el proxy de Kubernetes

```bash
sudo mv kube-proxy-config.yaml /var/lib/kube-proxy/
sudo mv kube-proxy.service /etc/systemd/system/
```

### Iniciar los servicios del nodo de trabajo

```bash
sudo systemctl daemon-reload
sudo systemctl enable containerd kubelet kube-proxy
sudo systemctl start containerd kubelet kube-proxy
```

Comprueba si el servicio kubelet está funcionando:

```bash
systemctl is-active kubelet
```

```text
active
```

Asegúrate de completar los pasos de esta sección en cada nodo de trabajo, `worker-0` y `worker-1`, antes de continuar con la siguiente sección.

## Verificación

Ejecuta los siguientes comandos desde la máquina `jumpbox`.

Lista los nodos de Kubernetes registrados:

```bash
ssh vagrant@master \
  "kubectl get nodes \
  --kubeconfig admin.kubeconfig"
```

```
NAME       STATUS   ROLES    AGE     VERSION
worker-0   Ready    <none>   2m34s   v1.36.3
worker-1   Ready    <none>   27s     v1.36.3
```

Siguiente: [configuración de kubectl para acceso remoto](10-configuring-kubectl.md)
