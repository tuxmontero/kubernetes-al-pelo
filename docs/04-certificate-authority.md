# Aprovisionamiento de una CA y generación de certificados TLS

En este laboratorio aprovisionarás una [infraestructura PKI](https://en.wikipedia.org/wiki/Public_key_infrastructure) usando openssl para inicializar una autoridad certificadora y generar certificados TLS para los siguientes componentes: kube-apiserver, kube-controller-manager, kube-scheduler, kubelet y kube-proxy. Los comandos de esta sección deben ejecutarse desde el `jumpbox`.

## Autoridad certificadora

En esta sección aprovisionarás una autoridad certificadora que puede utilizarse para generar certificados TLS adicionales para los demás componentes de Kubernetes. Configurar una CA y generar certificados con `openssl` puede tomar tiempo, especialmente la primera vez. Para simplificar este laboratorio, se incluye un archivo de configuración de openssl llamado `ca.conf`, que define todos los detalles necesarios para generar certificados para cada componente de Kubernetes.

Tómate un momento para revisar el archivo de configuración `ca.conf` que está en /vagrant/:

```bash
cat ca.conf
```

No necesitas entender todo lo que contiene el archivo `ca.conf` para completar este tutorial, pero puedes considerarlo un punto de partida para aprender sobre `openssl` y la configuración necesaria para administrar certificados a alto nivel.

Toda autoridad certificadora comienza con una clave privada y un certificado raíz. En esta sección crearemos una autoridad certificadora autofirmada. Aunque esto es todo lo que necesitamos para este tutorial, no deberías considerarlo apropiado para un entorno de producción real.

Genera el certificado y la clave privada de la CA:

```bash
openssl genrsa -out ca.key 4096
openssl req -x509 -new -sha512 -noenc \
-key ca.key -days 3653 \
-config /vagrant/ca.conf \
-out ca.crt
```

Resultado:

```txt
ca.crt ca.key
```

## Crear certificados de cliente y servidor

En esta sección generarás certificados de cliente y servidor para cada componente de Kubernetes, además de un certificado de cliente para el usuario `admin` de Kubernetes.

Genera los certificados y las claves privadas:

```bash
certs=(
  "admin" "worker-0" "worker-1"
  "kube-proxy" "kube-scheduler"
  "kube-controller-manager"
  "kube-apiserver"
  "service-accounts"
)
```

```bash
for i in ${certs[*]}; do
  openssl genrsa -out "${i}.key" 4096

  openssl req -new -key "${i}.key" -sha256 \
    -config "/vagrant/ca.conf" -section ${i} \
    -out "${i}.csr"

  openssl x509 -req -days 3653 -in "${i}.csr" \
    -copy_extensions copyall \
    -sha256 -CA "ca.crt" \
    -CAkey "ca.key" \
    -CAcreateserial \
    -out "${i}.crt"
done
```

El comando anterior generará una clave privada, una solicitud de certificado y un certificado SSL firmado para cada componente de Kubernetes. Puedes listar los archivos generados con el siguiente comando:

```bash
ls -1 *.crt *.key *.csr
```

## Distribuir los certificados de cliente y servidor

En esta sección copiarás los distintos certificados a cada máquina, en una ruta donde cada componente de Kubernetes buscará su par de certificados. En un entorno real, estos certificados deben tratarse como secretos confidenciales, ya que los componentes de Kubernetes los utilizan como credenciales para autenticarse entre sí.

Copia los certificados y las claves privadas correspondientes a las máquinas `worker-0` y `worker-1`:

```bash
for host in worker-0 worker-1; do

  # Create the kubelet directory.
  ssh vagrant@${host} \
    "sudo mkdir -p /var/lib/kubelet"

  # Copy the certificates to a temporary location.
  scp ca.crt \
    ${host}.crt \
    ${host}.key \
    vagrant@${host}:/tmp/

  # Install the certificates in the kubelet directory.
  ssh vagrant@${host} "
    sudo install -o root -g root -m 644 /tmp/ca.crt \
      /var/lib/kubelet/ca.crt

    sudo install -o root -g root -m 644 /tmp/${host}.crt \
      /var/lib/kubelet/kubelet.crt

    sudo install -o root -g root -m 600 /tmp/${host}.key \
      /var/lib/kubelet/kubelet.key

    rm -f /tmp/ca.crt \
      /tmp/${host}.crt \
      /tmp/${host}.key
  "

done
```

Copia los certificados y las claves privadas correspondientes a la máquina `master`:

```bash
scp \
  ca.key ca.crt \
  kube-apiserver.key kube-apiserver.crt \
  service-accounts.key service-accounts.crt \
  vagrant@master:~/
```

> Los certificados de cliente de `kube-proxy`, `kube-controller-manager`, `kube-scheduler` y `kubelet` se utilizarán para generar archivos de configuración de autenticación de clientes en el siguiente laboratorio.

Siguiente: [generación de archivos de configuración de Kubernetes para autenticación](05-kubernetes-configuration-files.md)
