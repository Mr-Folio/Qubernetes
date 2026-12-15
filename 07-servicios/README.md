# Módulo 6 - Servicios en Kubernetes

Documentación, manifiestos YAML, comandos explicados y capturas de las prácticas sobre **Services** en Kubernetes.

---

## ¿Qué es un Service en Kubernetes?

Un **Service** en Kubernetes es un objeto de red que proporciona una **IP fija y un nombre DNS estable** para acceder a un conjunto de Pods (cuyas IPs cambian si se reinician o escalan), repartiendo el tráfico entre ellos mediante **etiquetas (`selector`)**.

---

## Diferencia entre `ClusterIP`, `NodePort` y `LoadBalancer`

- **`ClusterIP`** (por defecto): expone el servicio **solo dentro del clúster** con una IP interna. Sirve para que unos Pods se comuniquen con otros (por ejemplo, `guestbook` → `redis`).
- **`NodePort`**: además de tener una `ClusterIP` interna, abre un **puerto estático (`30000–32767`) en todos los nodos** del clúster para poder acceder a la aplicación **desde fuera** usando `<IP_nodo>:<NodePort>`.
- **`LoadBalancer`**: expone el servicio externamente mediante un balanceador de carga (en Minikube se prueba con `minikube service`).

---

*(Pendiente de añadir los manifiestos `.yaml`, comandos y capturas de la práctica.)*
