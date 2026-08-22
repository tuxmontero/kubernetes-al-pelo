# Inicialización del clúster de etcd

Los componentes de Kubernetes no tienen estado y almacenan el estado del clúster en [etcd](https://github.com/etcd-io/etcd). En este laboratorio inicializarás un clúster de etcd de un solo nodo.

## Prerrequisitos

Copia los binarios de `etcd` y los archivos de unidades de systemd a la máquina `master`:

```bash
scp \
  downloads/controller/etcd \
  downloads/client/etcdctl \
  units/etcd.service \
  vagrant@master:~/
```

Los comandos de este laboratorio deben ejecutarse en la máquina `master`. Inicia sesión en la máquina `master` usando el comando `ssh`. Ejemplo:

```bash
ssh vagrant@master
```

## Inicializar un clúster de etcd

### Instalar los binarios de etcd

Extrae e instala el servidor `etcd` y la utilidad de línea de comandos `etcdctl`:

```bash
sudo mv etcd etcdctl /usr/local/bin/
```

### Configurar el servidor de etcd

```bash
sudo mkdir -p /etc/etcd /var/lib/etcd
sudo chmod 700 /var/lib/etcd
sudo cp ca.crt kube-apiserver.key kube-apiserver.crt \
  /etc/etcd/
```

Cada miembro de etcd debe tener un nombre único dentro del clúster de etcd. Establece el nombre de etcd para que coincida con el nombre de host de la instancia de cómputo actual:

Crea el archivo de unidad de systemd `etcd.service`:

```bash
sudo mv etcd.service /etc/systemd/system/
```

### Iniciar el servidor de etcd

```bash
sudo systemctl daemon-reload
sudo systemctl enable etcd
sudo systemctl start etcd
```

## Verificación

Lista los miembros del clúster de etcd:

```bash
etcdctl member list
```

```text
6702b0a34e2cfd39, started, controller, http://127.0.0.1:2380, http://127.0.0.1:2379, false
```

Siguiente: [inicialización del plano de control de Kubernetes](08-bootstrapping-kubernetes-controllers.md)
