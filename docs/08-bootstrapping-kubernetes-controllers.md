# Inicialización del plano de control de Kubernetes

En este laboratorio inicializarás el plano de control de Kubernetes. Los siguientes componentes se instalarán en la máquina `master`: servidor de la API de Kubernetes, Scheduler y Controller Manager.

## Prerrequisitos

Conéctate al `jumpbox` y copia los binarios de Kubernetes y los archivos de unidades de systemd a la máquina `master`:

```bash
scp \
  downloads/controller/kube-apiserver \
  downloads/controller/kube-controller-manager \
  downloads/controller/kube-scheduler \
  downloads/client/kubectl \
  units/kube-apiserver.service \
  units/kube-controller-manager.service \
  units/kube-scheduler.service \
  configs/kube-scheduler.yaml \
  configs/kube-apiserver-to-kubelet.yaml \
  root@master:~/
```

Los comandos de este laboratorio deben ejecutarse en la máquina `master`. Inicia sesión en la máquina `master` usando el comando `ssh`. Ejemplo:

```bash
ssh root@master
```

## Aprovisionar el plano de control de Kubernetes

Crea el directorio de configuración de Kubernetes:

```bash
mkdir -p /etc/kubernetes/config
```

### Instalar los binarios de los controladores de Kubernetes

Instala los binarios de Kubernetes:

```bash
{
  mv kube-apiserver \
    kube-controller-manager \
    kube-scheduler kubectl \
    /usr/local/bin/
}
```

### Configurar el servidor de la API de Kubernetes

```bash
{
  mkdir -p /var/lib/kubernetes/

  mv ca.crt ca.key \
    kube-apiserver.key kube-apiserver.crt \
    service-accounts.key service-accounts.crt \
    encryption-config.yaml \
    /var/lib/kubernetes/
}
```

Crea el archivo de unidad de systemd `kube-apiserver.service`:

```bash
mv kube-apiserver.service \
  /etc/systemd/system/kube-apiserver.service
```

### Configurar el Controller Manager de Kubernetes

Coloca el kubeconfig de `kube-controller-manager` en su ubicación:

```bash
mv kube-controller-manager.kubeconfig /var/lib/kubernetes/
```

Crea el archivo de unidad de systemd `kube-controller-manager.service`:

```bash
mv kube-controller-manager.service /etc/systemd/system/
```

### Configurar el Scheduler de Kubernetes

Coloca el kubeconfig de `kube-scheduler` en su ubicación:

```bash
mv kube-scheduler.kubeconfig /var/lib/kubernetes/
```

Crea el archivo de configuración `kube-scheduler.yaml`:

```bash
mv kube-scheduler.yaml /etc/kubernetes/config/
```

Crea el archivo de unidad de systemd `kube-scheduler.service`:

```bash
mv kube-scheduler.service /etc/systemd/system/
```

### Iniciar los servicios de los controladores

```bash
{
  systemctl daemon-reload

  systemctl enable kube-apiserver \
    kube-controller-manager kube-scheduler

  systemctl start kube-apiserver \
    kube-controller-manager kube-scheduler
}
```

> Espera hasta 10 segundos para que el servidor de la API de Kubernetes se inicialice por completo.

Puedes comprobar si alguno de los componentes del plano de control está activo usando el comando `systemctl`. Por ejemplo, para comprobar si `kube-apiserver` se inicializó por completo y está activo, ejecuta el siguiente comando:

```bash
systemctl is-active kube-apiserver
```

Para obtener un estado más detallado, que incluya información adicional del proceso y mensajes de registro, usa el comando `systemctl status`:

```bash
systemctl status kube-apiserver
```

Si encuentras errores o quieres consultar los registros de cualquiera de los componentes del plano de control, usa el comando `journalctl`. Por ejemplo, para consultar los registros de `kube-apiserver`, ejecuta el siguiente comando:

```bash
journalctl -u kube-apiserver
```

### Verificación

En este punto, los componentes del plano de control de Kubernetes deberían estar funcionando. Verifícalo usando la herramienta de línea de comandos `kubectl`:

```bash
kubectl cluster-info \
  --kubeconfig admin.kubeconfig
```

```text
Kubernetes control plane is running at https://127.0.0.1:6443
```

## RBAC para la autorización de Kubelet

En esta sección configurarás permisos RBAC para permitir que el servidor de la API de Kubernetes acceda a la API de Kubelet en cada nodo de trabajo. El acceso a la API de Kubelet es necesario para obtener métricas y registros, y para ejecutar comandos en los pods.

> Este tutorial establece la opción `--authorization-mode` de Kubelet en `Webhook`. El modo Webhook utiliza la API [SubjectAccessReview](https://kubernetes.io/docs/reference/access-authn-authz/authorization/#checking-api-access) para determinar la autorización.

Los comandos de esta sección afectan a todo el clúster y solo deben ejecutarse en la máquina `master`.

```bash
ssh root@master
```

Crea el [ClusterRole](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#role-and-clusterrole) `system:kube-apiserver-to-kubelet` con permisos para acceder a la API de Kubelet y realizar las tareas más comunes asociadas con la administración de pods:

```bash
kubectl apply -f kube-apiserver-to-kubelet.yaml \
  --kubeconfig admin.kubeconfig
```

### Verificación

En este punto, el plano de control de Kubernetes está funcionando. Ejecuta los siguientes comandos desde la máquina `jumpbox` para verificar que funcione:

Realiza una solicitud HTTP para obtener información sobre la versión de Kubernetes:

```bash
curl --cacert ca.crt \
  https://master.kubernetes.local:6443/version
```

```text
{
  "major": "1",
  "minor": "32",
  "gitVersion": "v1.32.3",
  "gitCommit": "32cc146f75aad04beaaa245a7157eb35063a9f99",
  "gitTreeState": "clean",
  "buildDate": "2025-03-11T19:52:21Z",
  "goVersion": "go1.23.6",
  "compiler": "gc",
  "platform": "linux/arm64"
}
```

Siguiente: [inicialización de los nodos de trabajo de Kubernetes](09-bootstrapping-kubernetes-workers.md)
