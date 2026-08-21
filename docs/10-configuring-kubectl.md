# Configuración de kubectl para acceso remoto

En este laboratorio generarás un archivo kubeconfig para la utilidad de línea de comandos `kubectl`, basado en las credenciales del usuario `admin`.

> Ejecuta los comandos de este laboratorio desde la máquina `jumpbox`.

## El archivo de configuración de Kubernetes para admin

Cada kubeconfig necesita un servidor de la API de Kubernetes al cual conectarse.

Deberías poder acceder a `master.kubernetes.local` gracias a la entrada DNS de `/etc/hosts` creada en un laboratorio anterior.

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

Genera un archivo kubeconfig adecuado para autenticarse como el usuario `admin`:

```bash
{
  kubectl config set-cluster kubernetes-the-hard-way \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --master=https://master.kubernetes.local:6443

  kubectl config set-credentials admin \
    --client-certificate=admin.crt \
    --client-key=admin.key

  kubectl config set-context kubernetes-the-hard-way \
    --cluster=kubernetes-the-hard-way \
    --user=admin

  kubectl config use-context kubernetes-the-hard-way
}
```
El comando anterior debería crear un archivo kubeconfig en la ubicación predeterminada `~/.kube/config`, utilizada por la herramienta de línea de comandos `kubectl`. Esto también significa que puedes ejecutar el comando `kubectl` sin especificar una configuración.


## Verificación

Comprueba la versión del clúster remoto de Kubernetes:

```bash
kubectl version
```

```text
Client Version: v1.32.3
Kustomize Version: v5.5.0
Server Version: v1.32.3
```

Lista los nodos del clúster remoto de Kubernetes:

```bash
kubectl get nodes
```

```
NAME     STATUS   ROLES    AGE    VERSION
worker-0   Ready    <none>   10m   v1.32.3
worker-1   Ready    <none>   10m   v1.32.3
```

Siguiente: [aprovisionamiento de rutas de red de pods](11-pod-network-routes.md)
