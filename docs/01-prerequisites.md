# Prerrequisitos

En este laboratorio revisarás los requisitos necesarios para seguir el tutorial y prepararás las máquinas virtuales que utilizarás para construir el clúster de Kubernetes.

## Forma de aprovisionamiento

Existen muchas formas de crear las máquinas necesarias para este laboratorio: hardware físico, máquinas virtuales administradas manualmente, proveedores de nube u otras herramientas de automatización.

Para esta adaptación utilizaremos [Vagrant](https://developer.hashicorp.com/vagrant) con [VirtualBox](https://www.virtualbox.org/), porque permite levantar las cuatro máquinas de forma rápida, repetible y con una configuración consistente. Esta elección facilita el laboratorio, pero no es un requisito de Kubernetes ni la única forma válida de realizarlo.

## Requisitos del equipo anfitrión

Antes de crear las máquinas, instala en tu equipo anfitrión:

- [VirtualBox](https://www.virtualbox.org/wiki/Downloads).
- [Vagrant](https://developer.hashicorp.com/vagrant/install).
- Git, para clonar el repositorio y administrar los archivos del laboratorio.
- Al menos 4 núcleos de CPU disponibles para las máquinas virtuales.
- Al menos 7 GB de memoria RAM disponibles para las máquinas virtuales.
- Al menos 70 GB de espacio libre para los discos virtuales y los archivos descargados.

Las versiones de Vagrant y VirtualBox deben ser compatibles entre sí. Consulta la documentación oficial si utilizas versiones distintas a las habituales en este laboratorio.

## Máquinas virtuales

El laboratorio requiere cuatro (4) máquinas virtuales AMD64 que ejecuten Debian 13 (trixie). La siguiente tabla muestra las máquinas y sus requisitos de CPU, memoria y almacenamiento.

| Nombre  | Descripción                  | CPU | RAM   | Almacenamiento |
|---------|------------------------------|-----|-------|----------------|
| jumpbox | Host de administración       | 1   | 512MB | 10GB           |
| master  | Servidor de Kubernetes       | 1   | 2GB   | 20GB           |
| worker-0  | Nodo de trabajo de Kubernetes | 1   | 2GB   | 20GB           |
| worker-1  | Nodo de trabajo de Kubernetes | 1   | 2GB   | 20GB           |

La arquitectura AMD64 es la utilizada por el manifiesto `downloads-amd64.txt` incluido en este repositorio. Si necesitas utilizar ARM64, deberás adaptar la imagen base, los binarios y el proceso de aprovisionamiento.

## Archivo Vagrantfile

El archivo `Vagrantfile` ya está incluido en el directorio raíz del repositorio, junto a `README.md`, `docs/`, `configs/` y `units/`. Cumple con los siguientes puntos:

- Definir las cuatro máquinas: `jumpbox`, `master`, `worker-0` y `worker-1`.
- Usar una imagen base compatible con Debian 13 (trixie) y arquitectura AMD64.
- Asignar a cada máquina la CPU, memoria y almacenamiento indicados en la tabla anterior.
- Configurar nombres de host que coincidan con los nombres de las máquinas.
- Configurar una red privada para que todas las máquinas puedan comunicarse entre sí.
- Habilitar el acceso SSH y permitir que Vagrant ejecute el aprovisionamiento inicial.
- Mantener una dirección IP privada estable para cada máquina.

La configuración usa la box `cloud-image/debian-13`. Esta box se publica en [Vagrant Cloud](https://app.vagrantup.com/cloud-image/boxes/debian-13), el catálogo desde el que Vagrant descarga automáticamente las imágenes cuando ejecutas `vagrant up`. Las boxes son imágenes base empaquetadas para Vagrant; en este caso, el proveedor `virtualbox` obtiene la variante compatible con VirtualBox y la arquitectura disponible.

Usaremos `cloud-image/debian-13` porque proporciona Debian 13 (trixie) en una imagen AMD64 preparada para entornos virtualizados. Esto se ajusta a las necesidades del laboratorio: los binarios descargados en `downloads-amd64.txt` requieren AMD64, y todos los nodos deben ejecutar el mismo sistema operativo para que los pasos de Kubernetes sean reproducibles. La box no instala Kubernetes ni sustituye los pasos del tutorial; únicamente proporciona el sistema operativo base.

El `Vagrantfile` configura los discos virtuales mediante el plugin `vagrant-disksize`: 10 GB para `jumpbox` y 20 GB para `master`, `worker-0` y `worker-1`. Instálalo antes de crear las máquinas:

```bash
vagrant plugin install vagrant-disksize
```

La box puede comenzar con un disco pequeño porque es una cloud image; el plugin amplía el disco raíz al tamaño requerido durante el arranque. Esta opción evita depender de una ruta interna concreta del archivo `.vdi` de VirtualBox.

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "cloud-image/debian-13"
  config.vm.box_check_update = false

  machines = {
    "jumpbox" => {
      ip: "192.168.56.10",
      memory: 512,
      cpus: 1,
      disk: 10
    },
    "master" => {
      ip: "192.168.56.11",
      memory: 2048,
      cpus: 1,
      disk: 20
    },
    "worker-0" => {
      ip: "192.168.56.12",
      memory: 2048,
      cpus: 1,
      disk: 20
    },
    "worker-1" => {
      ip: "192.168.56.13",
      memory: 2048,
      cpus: 1,
      disk: 20
    }
  }

  machines.each do |hostname, settings|
    config.vm.define hostname do |machine|
      machine.vm.hostname = hostname

      machine.vm.network "private_network",
        ip: settings[:ip]

      # Resize the primary/root disk using Vagrant's native disk support.
      machine.vm.disk :disk,
        size: "#{settings[:disk]}GB",
        primary: true

      machine.vm.provider "virtualbox" do |virtualbox|
        virtualbox.name = "kb-al-pelo-#{hostname}"
        virtualbox.memory = settings[:memory]
        virtualbox.cpus = settings[:cpus]

        virtualbox.customize [
          "modifyvm",
          :id,
          "--natdnshostresolver1",
          "on"
        ]
      end

      machine.vm.provision "shell", inline: <<-SHELL
        set -e

        apt-get update

        # Required packages.
        # cloud-guest-utils provides growpart.
        apt-get install -y \
          bash \
          cloud-guest-utils

        # Use Bash as the default shell for vagrant and root.
        chsh -s /bin/bash vagrant
        chsh -s /bin/bash root

        echo "=== Disk layout before resize ==="
        lsblk
        df -hT /

        # Expand the first partition to use the available disk space.
        if command -v growpart >/dev/null 2>&1; then
          growpart /dev/sda 1 || true
        fi

        # Expand the ext2/ext3/ext4 filesystem.
        if command -v resize2fs >/dev/null 2>&1; then
          resize2fs /dev/sda1 || true
        fi

        echo "=== Disk layout after resize ==="
        lsblk
        df -hT /
      SHELL
    end
  end
end
```

## Levantar las máquinas

Realiza las operaciones en este orden desde el directorio raíz del repositorio:

1. Verifica que Vagrant y VirtualBox estén instalados:

   ```bash
   vagrant --version
   VBoxManage --version
   ```

2. Revisa el `Vagrantfile` y confirma que usa `cloud-image/debian-13`.

3. Valida la configuración de Vagrant:

   ```bash
   vagrant validate
   ```

4. Levanta las cuatro máquinas:

   ```bash
   vagrant up
   ```

5. Comprueba el estado de las máquinas:

   ```bash
   vagrant status
   ```

6. Verifica el sistema operativo dentro de cada máquina. Por ejemplo:

   ```bash
   vagrant ssh jumpbox
   cat /etc/os-release
   exit
   ```

Repite la verificación para `master`, `worker-0` y `worker-1`. Debes encontrar una salida similar a la siguiente:

```text
PRETTY_NAME="Debian GNU/Linux 13 (trixie)"
NAME="Debian GNU/Linux"
VERSION_ID="13"
VERSION="13 (trixie)"
VERSION_CODENAME=trixie
ID=debian
```

Si necesitas levantar una sola máquina, puedes indicar su nombre:

```bash
vagrant up jumpbox
```

Cuando termines el laboratorio, puedes apagar las máquinas sin eliminarlas:

```bash
vagrant halt
```

La eliminación de las máquinas virtuales se explica en [Limpieza](13-cleanup.md).

Siguiente: [configuración del jumpbox](02-jumpbox.md)
