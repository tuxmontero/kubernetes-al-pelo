# Prueba de funcionamiento

En este laboratorio completarás una serie de tareas para asegurarte de que tu clúster de Kubernetes funciona correctamente.

## Cifrado de datos

En esta sección verificarás la capacidad de [cifrar datos secretos en reposo](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/#verifying-that-data-is-encrypted).

Crea un secreto genérico:

```bash
kubectl create secret generic kubernetes-al-pelo \
  --from-literal="mykey=mydata"
```

Muestra un volcado hexadecimal del secreto `kubernetes-al-pelo` almacenado en etcd:

```bash
ssh vagrant@master \
    'etcdctl get /registry/secrets/default/kubernetes-al-pelo | hexdump -C'
```

```text
00000000  2f 72 65 67 69 73 74 72  79 2f 73 65 63 72 65 74  |/registry/secret|
00000010  73 2f 64 65 66 61 75 6c  74 2f 6b 75 62 65 72 6e  |s/default/kubern|
00000020  65 74 65 73 2d 61 6c 2d  70 65 6c 6f 0a 6b 38 73  |etes-al-pelo.k8s|
00000030  3a 65 6e 63 3a 61 65 73  63 62 63 3a 76 31 3a 6b  |:enc:aescbc:v1:k|
00000040  65 79 31 3a c5 26 87 90  8f 11 96 d3 e1 11 c4 c5  |ey1:.&..........|
00000050  2e df c2 3f 73 ae 1d 79  66 78 7e ce 1f 04 95 25  |...?s..yfx~....%|
00000060  0a 7f 31 61 71 40 7e c6  96 86 22 47 3d 8a c0 b9  |..1aq@~..."G=...|
00000070  cd 94 a5 56 28 d3 2d 9c  dd 87 00 5a 76 d5 35 89  |...V(.-....Zv.5.|
00000080  93 38 72 ea 30 c2 f8 57  af df 76 11 71 59 b5 6e  |.8r.0..W..v.qY.n|
00000090  19 53 49 4d ee f3 36 b6  e8 23 80 68 fe 74 ad 14  |.SIM..6..#.h.t..|
000000a0  df d1 59 a9 2b 77 d4 86  7c d7 71 03 95 a2 11 2e  |..Y.+w..|.q.....|
000000b0  b2 a7 41 4d 77 93 ae 52  4a a8 a8 2c eb 3e 3e b6  |..AMw..RJ..,.>>.|
000000c0  23 5c 4f 1c 05 96 d3 f9  e9 b0 6e 6b 73 15 37 ca  |#\O.......nks.7.|
000000d0  d8 26 28 e2 79 9e d8 5f  26 a2 f5 c8 a5 36 aa 5f  |.&(.y.._&....6._|
000000e0  66 62 d5 2b ba 05 b7 37  41 2a 5f fe a7 36 75 5a  |fb.+...7A*_..6uZ|
000000f0  fe c0 2b 6e 77 aa b5 83  ea 7f 89 ee aa dc fb 3b  |..+nw..........;|
00000100  2c 1e 98 4e 95 3c c4 38  77 f4 ca 27 38 76 2a 4b  |,..N.<.8w..'8v*K|
00000110  09 b2 23 2c 80 c1 73 a7  e7 ca 92 fd e8 68 05 79  |..#,..s......h.y|
00000120  44 d6 f0 38 2e 4c 89 5f  66 28 ff 3e 81 98 1a 34  |D..8.L._f(.>...4|
00000130  7c 1d d4 99 a6 97 6b c9  9d f4 27 60 2f 07 8c e7  ||.....k...'`/...|
00000140  bb 20 34 e1 0a                                    |. 4..|
00000145
```

La clave de etcd debe tener el prefijo `k8s:enc:aescbc:v1:key1`, lo que indica que el proveedor `aescbc` se utilizó para cifrar los datos con la clave de cifrado `key1`.

## Deployments

En esta sección verificarás la capacidad de crear y administrar [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/).

Crea un deployment para el servidor web [nginx](https://nginx.org/en/):

```bash
kubectl create deployment nginx \
  --image=nginx:latest
```

Lista el pod creado por el deployment `nginx`:

```bash
kubectl get pods -l app=nginx
```

```bash
NAME                    READY   STATUS    RESTARTS   AGE
nginx-6797d5487-97pl5   1/1     Running   0          11s
```

### Reenvío de puertos

En esta sección verificarás la capacidad de acceder a aplicaciones de forma remota mediante el [reenvío de puertos](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/).

Obtén el nombre completo del pod `nginx`:

```bash
POD_NAME=$(kubectl get pods -l app=nginx \
  -o jsonpath="{.items[0].metadata.name}")
```

Reenvía el puerto `8080` de tu máquina local al puerto `80` del pod `nginx`:

```bash
kubectl port-forward $POD_NAME 8080:80
```

```text
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```

En una terminal nueva, realiza una solicitud HTTP usando la dirección reenviada:

```bash
curl --head http://127.0.0.1:8080
```

```text
HTTP/1.1 200 OK
Server: nginx/1.31.4
Date: Sat, 22 Aug 2026 22:25:28 GMT
Content-Type: text/html
Content-Length: 896
Last-Modified: Tue, 11 Aug 2026 20:02:04 GMT
Connection: keep-alive
ETag: "6a7b7fbc-380"
Accept-Ranges: bytes

```

Regresa a la terminal anterior y detén el reenvío de puertos hacia el pod `nginx`:

```text
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
Handling connection for 8080
^C
```

### Registros

En esta sección verificarás la capacidad de [obtener los registros de un contenedor](https://kubernetes.io/docs/concepts/cluster-administration/logging/).

Muestra los registros del pod `nginx`:

```bash
kubectl logs $POD_NAME
```

```text
...
127.0.0.1 - - [22/Aug/2026:22:25:28 +0000] "HEAD / HTTP/1.1" 200 0 "-" "curl/8.14.1" "-"
```

### Ejecución de comandos

En esta sección verificarás la capacidad de [ejecutar comandos en un contenedor](https://kubernetes.io/docs/tasks/debug-application-cluster/get-shell-running-container/#running-individual-commands-in-a-container).

Muestra la versión de nginx ejecutando el comando `nginx -v` en el contenedor `nginx`:

```bash
kubectl exec -ti $POD_NAME -- nginx -v
```

```text
nginx version: nginx/1.31.4
```

## Servicios

En esta sección verificarás la capacidad de exponer aplicaciones mediante un [Service](https://kubernetes.io/docs/concepts/services-networking/service/).

Expón el deployment `nginx` usando un servicio [NodePort](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport):

```bash
kubectl expose deployment nginx \
  --port 80 --type NodePort
```

> No se puede utilizar el tipo de servicio LoadBalancer porque tu clúster no está configurado con [integración de proveedor de nube](https://kubernetes.io/docs/getting-started-guides/scratch/#cloud-provider). Configurar esta integración está fuera del alcance de este tutorial.

Obtén el puerto del nodo asignado al servicio `nginx`:

```bash
NODE_PORT=$(kubectl get svc nginx \
  --output=jsonpath='{range .spec.ports[0]}{.nodePort}')
```

Obtén el nombre de host del nodo que ejecuta el pod `nginx`:

```bash
NODE_NAME=$(kubectl get pods \
  -l app=nginx \
  -o jsonpath="{.items[0].spec.nodeName}")
```

Realiza una solicitud HTTP usando la dirección IP y el puerto del nodo de `nginx`:

```bash
curl -I http://${NODE_NAME}:${NODE_PORT}
```

```text
HTTP/1.1 200 OK
Server: nginx/1.31.4
Date: Sat, 22 Aug 2026 22:28:11 GMT
Content-Type: text/html
Content-Length: 896
Last-Modified: Tue, 11 Aug 2026 20:02:04 GMT
Connection: keep-alive
ETag: "6a7b7fbc-380"
Accept-Ranges: bytes
```

Siguiente: [limpieza](13-cleanup.md)
