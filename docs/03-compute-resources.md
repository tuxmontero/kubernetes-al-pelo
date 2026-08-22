# Aprovisionamiento de recursos de cómputo

Kubernetes requiere un conjunto de máquinas para alojar el plano de control y los nodos de trabajo donde finalmente se ejecutan los contenedores. En este laboratorio aprovisionarás las máquinas necesarias para configurar un clúster de Kubernetes.

## Base de datos de máquinas

Este tutorial utilizará un archivo de texto como base de datos de máquinas para almacenar los distintos atributos que se usarán al configurar el plano de control y los nodos de trabajo de Kubernetes. El siguiente esquema representa las entradas de la base de datos, una por línea:

```text
IPV4_ADDRESS FQDN HOSTNAME POD_SUBNET
```

Cada columna corresponde a la dirección IP de una máquina (`IPV4_ADDRESS`), el nombre de dominio completo (`FQDN`), el nombre de host (`HOSTNAME`) y la subred IP (`POD_SUBNET`). Kubernetes asigna una dirección IP a cada `pod`, y `POD_SUBNET` representa el rango único de direcciones IP asignado a cada máquina del clúster para ese propósito.

Crea el archivo `machines.txt` en el directorio de trabajo del `jumpbox` (`/home/vagrant/kubernetes-al-pelo`) con las direcciones IP privadas definidas en el `Vagrantfile`. El `jumpbox` no se incluye porque no forma parte del clúster de Kubernetes.

```bash
cat > machines.txt <<'EOF'
192.168.56.11 master.kubernetes.local master
192.168.56.12 worker-0.kubernetes.local worker-0 10.200.0.0/24
192.168.56.13 worker-1.kubernetes.local worker-1 10.200.1.0/24
EOF
```

Revisa el archivo:

```bash
cat machines.txt
```

```text
192.168.56.11 master.kubernetes.local master
192.168.56.12 worker-0.kubernetes.local worker-0 10.200.0.0/24
192.168.56.13 worker-1.kubernetes.local worker-1 10.200.1.0/24
```

Luego enviamos esto a /etc/hosts

```bash
cat machines.txt >> /etc/hosts
```

```bash
cat /etc/hosts
....
...
..
.
192.168.56.11 master.kubernetes.local master
192.168.56.12 worker-0.kubernetes.local worker-0 10.200.0.0/24
192.168.56.13 worker-1.kubernetes.local worker-1 10.200.1.0/24

```

## Configurar el acceso SSH

Durante el resto del laboratorio, el jumpbox funcionará como estación de administración del clúster. Desde esta máquina se copiarán archivos, se instalarán componentes y se ejecutarán comandos de configuración en `master`, `worker-0` y `worker-1`.

Por este motivo, es necesario que el usuario vagrant del `jumpbox` pueda conectarse mediante SSH a cada una de las máquinas del clúster sin tener que introducir una contraseña manualmente.

Todas las máquinas creadas por Vagrant utilizan el usuario vagrant. Este usuario también dispone de acceso a sudo, por lo que no es necesario habilitar conexiones SSH directas como root.

### Generar y distribuir claves SSH

En esta sección generarás y distribuirás un par de claves SSH a las máquinas `master`, `worker-0` y `worker-1`. Estas claves se utilizarán para ejecutar comandos en dichas máquinas durante el tutorial. Ejecuta los siguientes comandos desde la máquina `jumpbox`.

Genera una clave SSH ed25519 sin interacción en `jumpbox`:

```bash
ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519
```

```text
Generating public/private ed25519 key pair.
Your identification has been saved in /home/vagrant/.ssh/id_ed25519
Your public key has been saved in /home/vagrant/.ssh/id_ed25519.pub
```

Las boxes de Vagrant no aceptan contraseña ni la clave nueva del `jumpbox`. Copia la clave pública al directorio sincronizado `/vagrant`, que es el mismo repositorio en el equipo anfitrión:

```bash
cp ~/.ssh/id_ed25519.pub /vagrant/jumpbox.pub
```

Desde el equipo anfitrión (laptop o PC), no desde el `jumpbox`, inyecta esa clave en `master`, `worker-0` y `worker-1` usando `vagrant ssh`, que ya tiene acceso:

```bash
for host in master worker-0 worker-1; do
  vagrant ssh "$host" -c "cat /vagrant/jumpbox.pub >> ~/.ssh/authorized_keys"
done
```

Vuelve al `jumpbox` y verifica que el acceso SSH como `vagrant` funcione:

```bash
while read IP FQDN HOST SUBNET; do
  ssh -n -o StrictHostKeyChecking=accept-new vagrant@${IP} hostname
done < machines.txt
```

```text
master
worker-0
worker-1
```

## Nombres de host

En esta sección asignarás nombres de host a las máquinas `master`, `worker-0` y `worker-1`. El nombre de host se utilizará al ejecutar comandos desde el `jumpbox` hacia cada máquina. También cumple un papel importante dentro del clúster. En lugar de utilizar una dirección IP para enviar comandos al servidor de la API de Kubernetes, los clientes usarán el nombre de host `master`. Los nombres de host también son utilizados por las máquinas de trabajo `worker-0` y `worker-1` al registrarse en un clúster de Kubernetes.

Para configurar el nombre de host de cada máquina, ejecuta los siguientes comandos en el `jumpbox`.

Establece el nombre de host en cada máquina listada en el archivo `machines.txt`:

```bash
while read IP FQDN HOST SUBNET; do
    CMD="sudo sed -i 's/^127.0.1.1.*/127.0.1.1\t${FQDN} ${HOST}/' /etc/hosts"
    ssh -n vagrant@${IP} "$CMD"
    ssh -n vagrant@${IP} sudo hostnamectl set-hostname ${HOST}
    ssh -n vagrant@${IP} sudo systemctl restart systemd-hostnamed
done < /vagrant/machines.txt
```

Verifica que el nombre de host esté configurado en cada máquina:

```bash
while read IP FQDN HOST SUBNET; do
  ssh -n vagrant@${IP} hostname --fqdn
done < /vagrant/machines.txt
```

```text
master.kubernetes.local
worker-0.kubernetes.local
worker-1.kubernetes.local
```

En este punto, puedes utilizar nombres de host al conectarte a las máquinas desde el `jumpbox` o desde cualquiera de las tres máquinas del clúster de Kubernetes. En lugar de direcciones IP, ahora puedes conectarte usando nombres de host como `master`, `worker-0` o `worker-1`.

Siguiente: [aprovisionamiento de una CA y generación de certificados TLS](04-certificate-authority.md)
