# Módulo 6 - Servicios en Kubernetes

Documentación, manifiestos YAML, comandos explicados y capturas de las prácticas sobre **Services** en Kubernetes.

---

## ¿Qué es un Service en Kubernetes?

Un **Service** en Kubernetes es un objeto de red que proporciona una **IP fija y un nombre DNS estable** para acceder a un conjunto de Pods (cuyas IPs cambian si se reinician o escalan), repartiendo el tráfico entre ellos mediante **etiquetas (`selector`)**.

Sus funciones principales son:
1. **Hacer de intermediario entre los distintos Deployments** (por ejemplo, comunicando un frontend con su base de datos mediante DNS interno).
2. **Permitir acceder desde fuera al Deployment** (exponiendo la aplicación hacia el exterior con `NodePort` o `LoadBalancer`).
3. **Balancear la carga entre los distintos Pods** asociados al Deployment.

---

## Diferencia entre `ClusterIP`, `NodePort` y `LoadBalancer`

- **`ClusterIP`** (por defecto): expone el servicio **solo dentro del clúster** con una IP interna. Sirve para que unos Pods se comuniquen con otros (por ejemplo, `guestbook` → `redis`, o una web → `mariadb`).
- **`NodePort`**: además de tener una `ClusterIP` interna, abre un **puerto estático (`30000–32767`) en todos los nodos** del clúster para poder acceder a la aplicación **desde fuera** usando `<IP_nodo>:<NodePort>`.
- **`LoadBalancer`**: expone el servicio externamente mediante un balanceador de carga (en Minikube se prueba con `minikube service`).

---

## 1. Servicio `ClusterIP` para MariaDB (`mariadb-srv.yaml`)

Manifiestos utilizados: [mariadb-deployment.yaml](mariadb-deployment.yaml) y [mariadb-srv.yaml](mariadb-srv.yaml).

**Explicación de `targetPort` y `selector`:**
- **`targetPort` (`db-port`)**: indica el puerto (o nombre de puerto) **dentro del contenedor del Pod** al que el `Service` redirige el tráfico que entra por `port: 3306`. Al usar el nombre `db-port`, coincide directamente con `ports[].name: db-port` (`containerPort: 3306`) definido en [mariadb-deployment.yaml](mariadb-deployment.yaml).
- **`selector` (`app: mariadb`)**: indica **a qué Pods debe enviar el tráfico** este `Service`. Selecciona únicamente los Pods que tengan exactamente esa misma etiqueta (`labels: app: mariadb`) en su plantilla del Deployment.

![targetPort marcado en mariadb-srv.yaml](capturas/01-mariadb-srv-targetport.png)

---

## 2. Servicio `NodePort` para Nginx (`nginx-srv.yaml`)

Manifiestos utilizados: [nginx-deployment.yaml](nginx-deployment.yaml) y [nginx-srv.yaml](nginx-srv.yaml).

- `nginx-srv.yaml` crea un servicio `nginx` de tipo **`NodePort`** en el puerto `80` apuntando a `targetPort: http` (`containerPort: 80` en `deployment-nginx`).

---

*(Pendiente de añadir las capturas de despliegue y pruebas que se dejen en `modulo6`.)*
