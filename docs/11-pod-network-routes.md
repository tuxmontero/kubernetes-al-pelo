# Aprovisionamiento de rutas de red de pods

Los pods programados en un nodo reciben una dirección IP del rango CIDR de pods del nodo. En este punto, los pods no pueden comunicarse con otros pods que se ejecutan en nodos diferentes debido a la falta de [rutas](https://cloud.google.com/compute/docs/vpc/routes) de red.

En este laboratorio crearás una ruta para cada nodo de trabajo que asocie el rango CIDR de pods del nodo con su dirección IP interna.

> Existen [otras formas](https://kubernetes.io/docs/concepts/cluster-administration/networking/#how-to-achieve-this) de implementar el modelo de red de Kubernetes.

## La tabla de enrutamiento

En esta sección recopilarás la información necesaria para crear rutas en la red VPC `kubernetes-al-pelo`.

Muestra la dirección IP interna y el rango CIDR de pods de cada instancia de trabajo:

```bash
  SERVER_IP=$(grep master machines.txt | cut -d " " -f 1)
  NODE_0_IP=$(grep worker-0 machines.txt | cut -d " " -f 1)
  NODE_0_SUBNET=$(grep worker-0 machines.txt | cut -d " " -f 4)
  NODE_1_IP=$(grep worker-1 machines.txt | cut -d " " -f 1)
  NODE_1_SUBNET=$(grep worker-1 machines.txt | cut -d " " -f 4)
```

```bash
ssh vagrant@master <<EOF
sudo ip route add ${NODE_0_SUBNET} via ${NODE_0_IP}
sudo ip route add ${NODE_1_SUBNET} via ${NODE_1_IP}
EOF
```

```bash
ssh vagrant@worker-0 <<EOF
sudo ip route add ${NODE_1_SUBNET} via ${NODE_1_IP}
EOF
```

```bash
ssh vagrant@worker-1 <<EOF
sudo ip route add ${NODE_0_SUBNET} via ${NODE_0_IP}
EOF
```

## Verificación

```bash
ssh vagrant@master ip route
```

```text
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100 
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100 
10.0.2.2 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100 
10.0.2.3 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100 
10.200.0.0/24 via 192.168.56.12 dev enp0s8 
10.200.1.0/24 via 192.168.56.13 dev enp0s8 
192.168.56.0/24 dev enp0s8 proto kernel scope link src 192.168.56.11 
```

```bash
ssh vagrant@worker-0 ip route
```

```text
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100 
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100 
10.0.2.2 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100 
10.0.2.3 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100 
10.200.1.0/24 via 192.168.56.13 dev enp0s8 
192.168.56.0/24 dev enp0s8 proto kernel scope link src 192.168.56.12  
```

```bash
ssh vagrant@worker-1 ip route
```

```text
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100 
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100 
10.0.2.2 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100 
10.0.2.3 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100 
10.200.0.0/24 via 192.168.56.12 dev enp0s8 
192.168.56.0/24 dev enp0s8 proto kernel scope link src 192.168.56.13
```


Siguiente: [prueba de funcionamiento](12-smoke-test.md)
