# Aprovisionamiento de recursos de cómputo

Kubernetes requiere un conjunto de máquinas para alojar el plano de control y los nodos de trabajo donde finalmente se ejecutan los contenedores. En este laboratorio aprovisionarás las máquinas necesarias para configurar un clúster de Kubernetes.

## Base de datos de máquinas

Este tutorial utilizará un archivo de texto como base de datos de máquinas para almacenar los distintos atributos que se usarán al configurar el plano de control y los nodos de trabajo de Kubernetes. El siguiente esquema representa las entradas de la base de datos, una por línea:

```text
IPV4_ADDRESS FQDN HOSTNAME POD_SUBNET
```

Cada columna corresponde a la dirección IP de una máquina (`IPV4_ADDRESS`), el nombre de dominio completo (`FQDN`), el nombre de host (`HOSTNAME`) y la subred IP (`POD_SUBNET`). Kubernetes asigna una dirección IP a cada `pod`, y `POD_SUBNET` representa el rango único de direcciones IP asignado a cada máquina del clúster para ese propósito.

Este es un ejemplo de una base de datos de máquinas similar a la utilizada para crear este tutorial. Observa que las direcciones IP están ocultas. Tus máquinas pueden recibir cualquier dirección IP, siempre que cada máquina sea accesible desde las demás y desde el `jumpbox`.

```bash
cat machines.txt
```

```text
XXX.XXX.XXX.XXX master.kubernetes.local master
XXX.XXX.XXX.XXX worker-0.kubernetes.local worker-0 10.200.0.0/24
XXX.XXX.XXX.XXX worker-1.kubernetes.local worker-1 10.200.1.0/24
```

Ahora es tu turno de crear un archivo `machines.txt` con los datos de las tres máquinas que utilizarás para crear tu clúster de Kubernetes. Usa como referencia la base de datos de ejemplo anterior y agrega los datos de tus máquinas.

## Configurar el acceso SSH

SSH se utilizará para configurar las máquinas del clúster. Verifica que tengas acceso SSH como `root` a cada máquina listada en la base de datos. Puede que necesites habilitar el acceso SSH de `root` en cada nodo actualizando el archivo `sshd_config` y reiniciando el servidor SSH.

### Habilitar el acceso SSH de root

Si el acceso SSH como `root` ya está habilitado en todas tus máquinas, puedes omitir esta sección.

De forma predeterminada, una instalación nueva de `debian` deshabilita el acceso SSH para el usuario `root`. Esto se hace por motivos de seguridad, ya que el usuario `root` tiene control administrativo total sobre los sistemas tipo Unix. Si se utiliza una contraseña débil en una máquina conectada a Internet, solo es cuestión de tiempo antes de que la máquina pase a manos de otra persona. Como se mencionó anteriormente, habilitaremos el acceso de `root` mediante SSH para simplificar los pasos de este tutorial. La seguridad implica tomar decisiones, y en este caso priorizamos la conveniencia. Inicia sesión en cada máquina mediante SSH con tu cuenta de usuario y luego cambia al usuario `root` con el comando `su`:

```bash
su - root
```

Edita el archivo de configuración del demonio SSH `/etc/ssh/sshd_config` y establece la opción `PermitRootLogin` en `yes`:

```bash
sed -i \
  's/^#*PermitRootLogin.*/PermitRootLogin yes/' \
  /etc/ssh/sshd_config
```

Reinicia el servidor SSH `sshd` para aplicar el archivo de configuración actualizado:

```bash
systemctl restart sshd
```

### Generar y distribuir claves SSH

En esta sección generarás y distribuirás un par de claves SSH a las máquinas `master`, `worker-0` y `worker-1`. Estas claves se utilizarán para ejecutar comandos en dichas máquinas durante el tutorial. Ejecuta los siguientes comandos desde la máquina `jumpbox`.

Genera una nueva clave SSH:

```bash
ssh-keygen
```

```text
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /root/.ssh/id_rsa
Your public key has been saved in /root/.ssh/id_rsa.pub
```

Copia la clave pública SSH a cada máquina:

```bash
while read IP FQDN HOST SUBNET; do
  ssh-copy-id root@${IP}
done < machines.txt
```

Una vez agregada cada clave, verifica que el acceso mediante clave pública SSH funcione:

```bash
while read IP FQDN HOST SUBNET; do
  ssh -n root@${IP} hostname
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
    CMD="sed -i 's/^127.0.1.1.*/127.0.1.1\t${FQDN} ${HOST}/' /etc/hosts"
    ssh -n root@${IP} "$CMD"
    ssh -n root@${IP} hostnamectl set-hostname ${HOST}
    ssh -n root@${IP} systemctl restart systemd-hostnamed
done < machines.txt
```

Verifica que el nombre de host esté configurado en cada máquina:

```bash
while read IP FQDN HOST SUBNET; do
  ssh -n root@${IP} hostname --fqdn
done < machines.txt
```

```text
master.kubernetes.local
worker-0.kubernetes.local
worker-1.kubernetes.local
```

## Tabla de resolución de hosts

En esta sección generarás un archivo `hosts` que se agregará al archivo `/etc/hosts` del `jumpbox` y a los archivos `/etc/hosts` de los tres miembros del clúster utilizados en este tutorial. Esto permitirá acceder a cada máquina mediante nombres de host como `master`, `worker-0` o `worker-1`.

Crea un archivo `hosts` nuevo y agrega un encabezado para identificar las máquinas que se añadirán:

```bash
echo "" > hosts
echo "# Kubernetes The Hard Way" >> hosts
```

Genera una entrada de host para cada máquina del archivo `machines.txt` y agrégala al archivo `hosts`:

```bash
while read IP FQDN HOST SUBNET; do
    ENTRY="${IP} ${FQDN} ${HOST}"
    echo $ENTRY >> hosts
done < machines.txt
```

Revisa las entradas de host del archivo `hosts`:

```bash
cat hosts
```

```text

# Kubernetes The Hard Way
XXX.XXX.XXX.XXX master.kubernetes.local master
XXX.XXX.XXX.XXX worker-0.kubernetes.local worker-0
XXX.XXX.XXX.XXX worker-1.kubernetes.local worker-1
```

## Agregar entradas a `/etc/hosts` en una máquina local

En esta sección agregarás las entradas DNS del archivo `hosts` al archivo `/etc/hosts` local de tu máquina `jumpbox`.

Agrega las entradas DNS de `hosts` a `/etc/hosts`:

```bash
cat hosts >> /etc/hosts
```

Verifica que el archivo `/etc/hosts` se haya actualizado:

```bash
cat /etc/hosts
```

```text
127.0.0.1       localhost
127.0.1.1       jumpbox

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters

# Kubernetes The Hard Way
XXX.XXX.XXX.XXX master.kubernetes.local master
XXX.XXX.XXX.XXX worker-0.kubernetes.local worker-0
XXX.XXX.XXX.XXX worker-1.kubernetes.local worker-1
```

En este punto deberías poder conectarte mediante SSH a cada máquina listada en el archivo `machines.txt` usando un nombre de host.

```bash
for host in master worker-0 worker-1
   do ssh root@${host} hostname
done
```

```text
master
worker-0
worker-1
```

## Agregar entradas a `/etc/hosts` en las máquinas remotas

En esta sección agregarás las entradas de host de `hosts` a `/etc/hosts` en cada máquina listada en el archivo de texto `machines.txt`.

Copia el archivo `hosts` a cada máquina y agrega su contenido a `/etc/hosts`:

```bash
while read IP FQDN HOST SUBNET; do
  scp hosts root@${HOST}:~/
  ssh -n \
    root@${HOST} "cat hosts >> /etc/hosts"
done < machines.txt
```

En este punto, puedes utilizar nombres de host al conectarte a las máquinas desde el `jumpbox` o desde cualquiera de las tres máquinas del clúster de Kubernetes. En lugar de direcciones IP, ahora puedes conectarte usando nombres de host como `master`, `worker-0` o `worker-1`.

Siguiente: [aprovisionamiento de una CA y generación de certificados TLS](04-certificate-authority.md)
