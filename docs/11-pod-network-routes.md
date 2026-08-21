# Aprovisionamiento de rutas de red de pods

Los pods programados en un nodo reciben una dirección IP del rango CIDR de pods del nodo. En este punto, los pods no pueden comunicarse con otros pods que se ejecutan en nodos diferentes debido a la falta de [rutas](https://cloud.google.com/compute/docs/vpc/routes) de red.

En este laboratorio crearás una ruta para cada nodo de trabajo que asocie el rango CIDR de pods del nodo con su dirección IP interna.

> Existen [otras formas](https://kubernetes.io/docs/concepts/cluster-administration/networking/#how-to-achieve-this) de implementar el modelo de red de Kubernetes.

## La tabla de enrutamiento

En esta sección recopilarás la información necesaria para crear rutas en la red VPC `kubernetes-the-hard-way`.

Muestra la dirección IP interna y el rango CIDR de pods de cada instancia de trabajo:

```bash
{
  SERVER_IP=$(grep master machines.txt | cut -d " " -f 1)
  NODE_0_IP=$(grep worker-0 machines.txt | cut -d " " -f 1)
  NODE_0_SUBNET=$(grep worker-0 machines.txt | cut -d " " -f 4)
  NODE_1_IP=$(grep worker-1 machines.txt | cut -d " " -f 1)
  NODE_1_SUBNET=$(grep worker-1 machines.txt | cut -d " " -f 4)
}
```

```bash
ssh root@master <<EOF
  ip route add ${NODE_0_SUBNET} via ${NODE_0_IP}
  ip route add ${NODE_1_SUBNET} via ${NODE_1_IP}
EOF
```

```bash
ssh root@worker-0 <<EOF
  ip route add ${NODE_1_SUBNET} via ${NODE_1_IP}
EOF
```

```bash
ssh root@worker-1 <<EOF
  ip route add ${NODE_0_SUBNET} via ${NODE_0_IP}
EOF
```

## Verificación

```bash
ssh root@master ip route
```

```text
default via XXX.XXX.XXX.XXX dev ens160 
10.200.0.0/24 via XXX.XXX.XXX.XXX dev ens160 
10.200.1.0/24 via XXX.XXX.XXX.XXX dev ens160 
XXX.XXX.XXX.0/24 dev ens160 proto kernel scope link src XXX.XXX.XXX.XXX 
```

```bash
ssh root@worker-0 ip route
```

```text
default via XXX.XXX.XXX.XXX dev ens160 
10.200.1.0/24 via XXX.XXX.XXX.XXX dev ens160 
XXX.XXX.XXX.0/24 dev ens160 proto kernel scope link src XXX.XXX.XXX.XXX 
```

```bash
ssh root@worker-1 ip route
```

```text
default via XXX.XXX.XXX.XXX dev ens160 
10.200.0.0/24 via XXX.XXX.XXX.XXX dev ens160 
XXX.XXX.XXX.0/24 dev ens160 proto kernel scope link src XXX.XXX.XXX.XXX 
```


Siguiente: [prueba de funcionamiento](12-smoke-test.md)
