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
  "minor": "36",
  "emulationMajor": "1",
  "emulationMinor": "36",
  "minCompatibilityMajor": "1",
  "minCompatibilityMinor": "35",
  "gitVersion": "v1.36.3",
  "gitCommit": "0f29094e5b73085e3802ecc1298ecae13866bfe6",
  "gitTreeState": "clean",
  "buildDate": "2026-07-22T18:07:39Z",
  "goVersion": "go1.26.5",
  "compiler": "gc",
  "platform": "linux/amd64"
}
```

Genera un archivo kubeconfig adecuado para autenticarse como el usuario `admin`:

```bash
  kubectl config set-cluster kubernetes-al-pelo \
    --certificate-authority=ca.crt \
    --embed-certs=true \
    --server=https://master.kubernetes.local:6443

  kubectl config set-credentials admin \
    --client-certificate=admin.crt \
    --client-key=admin.key

  kubectl config set-context kubernetes-al-pelo \
    --cluster=kubernetes-al-pelo \
    --user=admin

  kubectl config use-context kubernetes-al-pelo
```
El comando anterior debería crear un archivo kubeconfig en la ubicación predeterminada `~/.kube/config`, utilizada por la herramienta de línea de comandos `kubectl`. Esto también significa que puedes ejecutar el comando `kubectl` sin especificar una configuración.


## Verificación

Comprueba la versión del clúster remoto de Kubernetes:

```bash
kubectl version
```

```text
Client Version: v1.36.3
Kustomize Version: v5.8.1
Server Version: v1.36.3
```

Lista los nodos del clúster remoto de Kubernetes:

```bash
kubectl get nodes
```

```
NAME     STATUS   ROLES    AGE    VERSION
worker-0   Ready    <none>   5m54s   v1.36.3
worker-1   Ready    <none>   3m47s   v1.36.3

```

Siguiente: [aprovisionamiento de rutas de red de pods](11-pod-network-routes.md)
