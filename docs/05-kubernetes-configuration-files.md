# Generación de archivos de configuración de Kubernetes para autenticación

En este laboratorio generarás [archivos de configuración de clientes de Kubernetes](https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/), normalmente llamados kubeconfigs, que configuran a los clientes de Kubernetes para conectarse y autenticarse en los servidores de la API de Kubernetes.

## Configuraciones de autenticación de clientes

En esta sección generarás archivos kubeconfig para `kubelet` y para el usuario `admin`.

### Archivo de configuración de Kubernetes para kubelet

Al generar archivos kubeconfig para los Kubelets, debes utilizar el certificado de cliente que coincida con el nombre del nodo del Kubelet. Esto garantiza que los Kubelets sean autorizados correctamente por el [autorizador de nodos](https://kubernetes.io/docs/reference/access-authn-authz/node/) de Kubernetes.

> Los siguientes comandos deben ejecutarse en el mismo directorio utilizado para generar los certificados SSL durante el laboratorio de [generación de certificados TLS](04-certificate-authority.md).

Genera un archivo kubeconfig para los nodos de trabajo `worker-0` y `worker-1`:

```bash
for host in worker-0 worker-1; do
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --master=https://master.kubernetes.local:6443 \
    --kubeconfig=${host}.kubeconfig

  kubectl config set-credentials system:node:${host} \
    --client-certificate=${host}.crt \
    --client-key=${host}.key \
    --embed-certs=true \
    --kubeconfig=${host}.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=system:node:${host} \
    --kubeconfig=${host}.kubeconfig

  kubectl config use-context default \
    --kubeconfig=${host}.kubeconfig
done
```

Resultado:

```text
worker-0.kubeconfig
worker-1.kubeconfig
```

### Archivo de configuración de Kubernetes para kube-proxy

Genera un archivo kubeconfig para el servicio `kube-proxy`:

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --master=https://master.kubernetes.local:6443 \
    --kubeconfig=kube-proxy.kubeconfig

  kubectl config set-credentials system:kube-proxy \
    --client-certificate=kube-proxy.crt \
    --client-key=kube-proxy.key \
    --embed-certs=true \
    --kubeconfig=kube-proxy.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=system:kube-proxy \
    --kubeconfig=kube-proxy.kubeconfig

  kubectl config use-context default \
    --kubeconfig=kube-proxy.kubeconfig
}
```

Resultado:

```text
kube-proxy.kubeconfig
```

### Archivo de configuración de Kubernetes para kube-controller-manager

Genera un archivo kubeconfig para el servicio `kube-controller-manager`:

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --master=https://master.kubernetes.local:6443 \
    --kubeconfig=kube-controller-manager.kubeconfig

  kubectl config set-credentials system:kube-controller-manager \
    --client-certificate=kube-controller-manager.crt \
    --client-key=kube-controller-manager.key \
    --embed-certs=true \
    --kubeconfig=kube-controller-manager.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=system:kube-controller-manager \
    --kubeconfig=kube-controller-manager.kubeconfig

  kubectl config use-context default \
    --kubeconfig=kube-controller-manager.kubeconfig
}
```

Resultado:

```text
kube-controller-manager.kubeconfig
```


### Archivo de configuración de Kubernetes para kube-scheduler

Genera un archivo kubeconfig para el servicio `kube-scheduler`:

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --master=https://master.kubernetes.local:6443 \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config set-credentials system:kube-scheduler \
    --client-certificate=kube-scheduler.crt \
    --client-key=kube-scheduler.key \
    --embed-certs=true \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=system:kube-scheduler \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config use-context default \
    --kubeconfig=kube-scheduler.kubeconfig
}
```

Resultado:

```text
kube-scheduler.kubeconfig
```

### Archivo de configuración de Kubernetes para admin

Genera un archivo kubeconfig para el usuario `admin`:

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --master=https://127.0.0.1:6443 \
    --kubeconfig=admin.kubeconfig

  kubectl config set-credentials admin \
    --client-certificate=admin.crt \
    --client-key=admin.key \
    --embed-certs=true \
    --kubeconfig=admin.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-the-hard-way \
    --user=admin \
    --kubeconfig=admin.kubeconfig

  kubectl config use-context default \
    --kubeconfig=admin.kubeconfig
}
```

Resultado:

```text
admin.kubeconfig
```

## Distribuir los archivos de configuración de Kubernetes

Copia los archivos kubeconfig de `kubelet` y `kube-proxy` a las máquinas `worker-0` y `worker-1`:

```bash
for host in worker-0 worker-1; do
  ssh root@${host} "mkdir -p /var/lib/{kube-proxy,kubelet}"

  scp kube-proxy.kubeconfig \
    root@${host}:/var/lib/kube-proxy/kubeconfig \

  scp ${host}.kubeconfig \
    root@${host}:/var/lib/kubelet/kubeconfig
done
```

Copia los archivos kubeconfig de `kube-controller-manager` y `kube-scheduler` a la máquina `master`:

```bash
scp admin.kubeconfig \
  kube-controller-manager.kubeconfig \
  kube-scheduler.kubeconfig \
  root@master:~/
```

Siguiente: [generación de la configuración y clave de cifrado de datos](06-data-encryption-keys.md)
