# Limpieza

En este laboratorio eliminarás los recursos de cómputo creados durante este tutorial.

## Instancias de cómputo

Las versiones anteriores de esta guía utilizaban recursos de GCP para distintos aspectos del cómputo y la red. La versión actual es independiente del proveedor, y toda la configuración se realiza en el `jumpbox`, el `master` o los nodos.

La limpieza consiste en eliminar las máquinas virtuales y los archivos generados durante el laboratorio. Ejecuta todos los comandos desde el directorio raíz del repositorio.

## Secuencia de limpieza

1. Comprueba el estado actual de las máquinas:

   ```bash
   vagrant status
   ```

2. Apaga las máquinas que estén encendidas:

   ```bash
   vagrant halt
   ```

3. Elimina las cuatro máquinas virtuales y sus discos asociados:

   ```bash
   vagrant destroy -f
   ```

4. Verifica que Vagrant ya no tenga máquinas creadas para este proyecto:

   ```bash
   vagrant status
   ```

5. Elimina los artefactos generados localmente durante el laboratorio. Estos archivos pueden contener claves privadas, certificados y credenciales:

   ```bash
   rm -rf downloads/ \
     ca.conf ca.key ca.crt \
     *.csr *.key *.crt \
     *.kubeconfig \
     encryption-config.yaml \
     machines.txt hosts
   ```

6. Comprueba que el directorio de trabajo no conserve archivos generados:

   ```bash
   git status --short
   ```

El comando `vagrant destroy -f` elimina únicamente las máquinas administradas por este `Vagrantfile`; no elimina otras máquinas virtuales de VirtualBox. La limpieza no borra el propio `Vagrantfile`, la documentación, las configuraciones ni las unidades de `systemd` versionadas en este repositorio.

Siguiente: [comenzar de nuevo](../README.md)
