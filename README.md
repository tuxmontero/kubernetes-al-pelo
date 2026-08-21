# Kubernetes The Hard Way en español

Adaptación en español latinoamericano neutral de la guía [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way).

Este proyecto busca facilitar el aprendizaje de los componentes fundamentales de Kubernetes mediante la construcción manual de un clúster. La guía prioriza la comprensión de cada pieza y de su integración, en lugar de automatizar el proceso con herramientas como `kubeadm`.

## Proyecto original

La referencia principal de este trabajo es el proyecto original de Kelsey Hightower:

<https://github.com/kelseyhightower/kubernetes-the-hard-way>

Consulta el repositorio original para acceder a la versión en inglés, conocer sus cambios más recientes y revisar el contexto completo de la guía.

## Contenido

La guía está organizada en documentos numerados dentro de `docs/`:

1. Prerrequisitos
2. Configuración del jumpbox
3. Recursos de cómputo
4. Autoridad certificadora
5. Archivos de configuración de Kubernetes
6. Claves de cifrado de datos
7. Inicialización de etcd
8. Inicialización de los controladores de Kubernetes
9. Inicialización de los nodos de trabajo
10. Configuración de `kubectl`
11. Rutas de red para los pods
12. Pruebas de funcionamiento
13. Limpieza

El directorio `configs/` contiene archivos de configuración y `units/` contiene las unidades de `systemd` utilizadas por los servicios del clúster.

## Requisitos generales

- Conocimientos básicos de Linux, redes, certificados TLS y Kubernetes.
- Cuatro máquinas virtuales Debian 13 (trixie): `jumpbox`, `master`, `worker-0` y `worker-1`.
- Vagrant y VirtualBox para levantar las máquinas rápidamente y de forma reproducible.
- Acceso administrativo mediante `sudo` o `root`.
- Conectividad de red y acceso SSH entre las máquinas.
- Arquitectura AMD64, de acuerdo con el manifiesto `downloads-amd64.txt`.

## Cómo usar esta guía

Sigue los documentos de `docs/` en orden. Ejecuta cada comando en la máquina indicada por la guía y verifica los resultados antes de continuar con el siguiente paso.

Esta adaptación es material educativo. Revisa siempre las versiones de Kubernetes, las instrucciones del proyecto original y las recomendaciones de seguridad antes de utilizarla en un entorno real.

## Licencia

Este proyecto se distribuye bajo la [Licencia Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0), igual que el proyecto original.

El contenido de la guía se distribuye también bajo la licencia [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), conforme al proyecto original. Debes conservar la atribución correspondiente y consultar los archivos de licencia aplicables antes de redistribuir o modificar el material.

Esta adaptación no es un proyecto oficial de Kubernetes ni de Kelsey Hightower.
