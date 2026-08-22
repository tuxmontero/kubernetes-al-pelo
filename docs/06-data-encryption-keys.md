# Generación de la configuración y clave de cifrado de datos

Kubernetes almacena distintos tipos de datos, incluido el estado del clúster, las configuraciones de las aplicaciones y los secretos. Kubernetes permite [cifrar](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data) los datos del clúster en reposo.

En este laboratorio generarás una clave de cifrado y una [configuración de cifrado](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/#understanding-the-encryption-at-rest-configuration) adecuada para cifrar secretos de Kubernetes.

## La clave de cifrado

Genera una clave de cifrado:

```bash
export ENCRYPTION_KEY=$(head -c 32 /dev/urandom | base64)
```

## El archivo de configuración de cifrado

Crea el archivo de configuración de cifrado `encryption-config.yaml`:

```bash
envsubst < configs/encryption-config.yaml \
  > encryption-config.yaml
```

Copia el archivo de configuración de cifrado `encryption-config.yaml` a cada instancia del controlador:

```bash
scp encryption-config.yaml vagrant@master:~/
```

Siguiente: [inicialización del clúster de etcd](07-bootstrapping-etcd.md)
