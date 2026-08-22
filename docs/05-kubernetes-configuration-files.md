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
  kubectl config set-cluster kubernetes-al-pelo \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://master.kubernetes.local:6443 \
    --kubeconfig=${host}.kubeconfig

  kubectl config set-credentials system:node:${host} \
    --client-certificate=${host}.crt \
    --client-key=${host}.key \
    --embed-certs=true \
    --kubeconfig=${host}.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-al-pelo \
    --user=system:node:${host} \
    --kubeconfig=${host}.kubeconfig

  kubectl config use-context default \
    --kubeconfig=${host}.kubeconfig
done
```

Resultado:

```text
Cluster "kubernetes-al-pelo" set.
User "system:node:worker-0" set.
Context "default" created.
Switched to context "default".
Cluster "kubernetes-al-pelo" set.
User "system:node:worker-1" set.
Context "default" created.
Switched to context "default".
```

### Archivo de configuración de Kubernetes para kube-proxy

Genera un archivo kubeconfig para el servicio `kube-proxy`:

```bash
  kubectl config set-cluster kubernetes-al-pelo \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://master.kubernetes.local:6443 \
    --kubeconfig=kube-proxy.kubeconfig

  kubectl config set-credentials system:kube-proxy \
    --client-certificate=kube-proxy.crt \
    --client-key=kube-proxy.key \
    --embed-certs=true \
    --kubeconfig=kube-proxy.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-al-pelo \
    --user=system:kube-proxy \
    --kubeconfig=kube-proxy.kubeconfig

  kubectl config use-context default \
    --kubeconfig=kube-proxy.kubeconfig
```

Resultado:

```text
Cluster "kubernetes-al-pelo" set.
User "system:kube-proxy" set.
Context "default" created.
Switched to context "default".
```

### Archivo de configuración de Kubernetes para kube-controller-manager

Genera un archivo kubeconfig para el servicio `kube-controller-manager`:

```bash
  kubectl config set-cluster kubernetes-al-pelo \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://master.kubernetes.local:6443 \
    --kubeconfig=kube-controller-manager.kubeconfig

  kubectl config set-credentials system:kube-controller-manager \
    --client-certificate=kube-controller-manager.crt \
    --client-key=kube-controller-manager.key \
    --embed-certs=true \
    --kubeconfig=kube-controller-manager.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-al-pelo \
    --user=system:kube-controller-manager \
    --kubeconfig=kube-controller-manager.kubeconfig

  kubectl config use-context default \
    --kubeconfig=kube-controller-manager.kubeconfig
```

Resultado:

```text
Cluster "kubernetes-al-pelo" set.
User "system:kube-controller-manager" set.
Context "default" created.
Switched to context "default".
```


### Archivo de configuración de Kubernetes para kube-scheduler

Genera un archivo kubeconfig para el servicio `kube-scheduler`:

```bash
  kubectl config set-cluster kubernetes-al-pelo \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://master.kubernetes.local:6443 \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config set-credentials system:kube-scheduler \
    --client-certificate=kube-scheduler.crt \
    --client-key=kube-scheduler.key \
    --embed-certs=true \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-al-pelo \
    --user=system:kube-scheduler \
    --kubeconfig=kube-scheduler.kubeconfig

  kubectl config use-context default \
    --kubeconfig=kube-scheduler.kubeconfig
```

Resultado:

```text
Cluster "kubernetes-al-pelo" set.
User "system:kube-scheduler" set.
Context "default" created.
Switched to context "default".
```

### Archivo de configuración de Kubernetes para admin

Genera un archivo kubeconfig para el usuario `admin`:

```bash
  kubectl config set-cluster kubernetes-al-pelo \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://127.0.0.1:6443 \
    --kubeconfig=admin.kubeconfig

  kubectl config set-credentials admin \
    --client-certificate=admin.crt \
    --client-key=admin.key \
    --embed-certs=true \
    --kubeconfig=admin.kubeconfig

  kubectl config set-context default \
    --cluster=kubernetes-al-pelo \
    --user=admin \
    --kubeconfig=admin.kubeconfig

  kubectl config use-context default \
    --kubeconfig=admin.kubeconfig
```

Resultado:

```text
Cluster "kubernetes-al-pelo" set.
User "admin" set.
Context "default" created.
Switched to context "default".
```

## Distribuir los archivos de configuración de Kubernetes

Copia los archivos kubeconfig de `kubelet` y `kube-proxy` a las máquinas `worker-0` y `worker-1`:

```bash
for host in worker-0 worker-1; do

  # Create the required directories.
  ssh vagrant@${host} \
    "sudo mkdir -p /var/lib/kube-proxy /var/lib/kubelet"

  # Copy kubeconfig files to a temporary location.
  scp kube-proxy.kubeconfig \
    ${host}.kubeconfig \
    vagrant@${host}:/tmp/

  # Install the kubeconfig files in their final locations.
  ssh vagrant@${host} "
    sudo install -o root -g root -m 600 \
      /tmp/kube-proxy.kubeconfig \
      /var/lib/kube-proxy/kubeconfig

    sudo install -o root -g root -m 600 \
      /tmp/${host}.kubeconfig \
      /var/lib/kubelet/kubeconfig

    rm -f \
      /tmp/kube-proxy.kubeconfig \
      /tmp/${host}.kubeconfig
  "

done
```

Copia los archivos kubeconfig de `kube-controller-manager` y `kube-scheduler` a la máquina `master`:

```bash
scp admin.kubeconfig \
  kube-controller-manager.kubeconfig \
  kube-scheduler.kubeconfig \
  vagrant@master:~/
```

Siguiente: [generación de la configuración y clave de cifrado de datos](06-data-encryption-keys.md)
