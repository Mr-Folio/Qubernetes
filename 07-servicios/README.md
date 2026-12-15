# Módulo 6 - Servicios en Kubernetes

Documentación, manifiestos YAML, comandos explicados y capturas de las prácticas sobre **Services** en Kubernetes (`ClusterIP`, `NodePort`, `LoadBalancer`).

---

## Conceptos básicos

- **`ClusterIP`** (por defecto): expone el servicio en una IP interna del clúster accesible solo desde dentro (ideal para comunicar Pods entre sí, por ejemplo `guestbook` → `redis`).
- **`NodePort`**: expone el servicio en un puerto estático (`30000–32767`) de cada nodo del clúster.
- **`LoadBalancer`**: expone el servicio externamente mediante un balanceador de carga (en Minikube se prueba con `minikube service`).

---

*(Pendiente de añadir los manifiestos `.yaml`, comandos y capturas de la práctica.)*
