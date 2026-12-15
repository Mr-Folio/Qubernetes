# Tarea - ReplicaSet (`replicaset-tarea4`)

Documentación de la tarea de **ReplicaSet** usando el manifiesto [nginx-rs.yaml](nginx-rs.yaml), ordenada cronológicamente con cada comando explicado y su captura correspondiente.

## Manifiesto utilizado ([nginx-rs.yaml](nginx-rs.yaml))

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-tarea4
spec:
  replicas: 3
  selector:
    matchLabels:
      app: tarea4
  template:
    metadata:
      labels:
        app: tarea4
    spec:
      containers:
        - image: iesgn/test_web:latest
          name: contenedor-tarea4
```

**Explicación:**
- Define un `ReplicaSet` llamado `replicaset-tarea4` con `3` réplicas, selector `app: tarea4` y el contenedor `contenedor-tarea4` basado en la imagen `iesgn/test_web:latest`.

---

## 1. Despliegue y comprobación inicial

```bash
kubectl apply -f capturas/ReplicaSet/Tarea/nginx-rs.yaml
kubectl get all
```

**Explicación:**
- `kubectl apply -f ...`: Crea el recurso `replicaset.apps/replicaset-tarea4` a partir del manifiesto YAML.
- `kubectl get all`: Comprueba que el ReplicaSet tiene `DESIRED 3`, `CURRENT 3`, `READY 3` y que los tres Pods (`2qs8z`, `nlscg` y `rh4c6`) están en estado `Running`.

![Despliegue de replicaset-tarea4](Despliegue.png)

---

## 2. Información extendida y redirección de puertos (`port-forward`)

```bash
kubectl get all -o wide
kubectl port-forward replicaset.apps/replicaset-nginx 8080:80
kubectl port-forward replicaset.apps/replicaset-tarea4 8080:80
```

**Explicación:**
- `kubectl get all -o wide`: Muestra información extendida de los Pods (IPs `10.244.0.31`–`10.244.0.33`, nodo `minikube`) y del ReplicaSet (contenedor `contenedor-tarea4` e imagen `iesgn/test_web:latest`).
- `kubectl port-forward replicaset.apps/replicaset-nginx 8080:80`: Primer intento fallido (`NotFound`), ya que el ReplicaSet de la práctica anterior había sido eliminado.
- `kubectl port-forward replicaset.apps/replicaset-tarea4 8080:80`: Redirige el puerto local `8080` al puerto `80` del ReplicaSet `replicaset-tarea4`, permitiendo ver la página web **Curso kubernetes (Imagen iesgn/test_web:latest)** en `http://localhost:8080`.

![Port-forward de replicaset-tarea4](portforwarding.png)

---

## 3. Prueba de tolerancia a fallos (eliminación de un Pod)

```bash
kubectl delete pod/replicaset-tarea4-2qs8z && kubectl get all
```

**Explicación:**
- `kubectl delete pod/replicaset-tarea4-2qs8z`: Elimina manualmente uno de los Pods del ReplicaSet.
- `&& kubectl get all`: Muestra que el controlador del ReplicaSet ha creado automáticamente el Pod de reemplazo `pod/replicaset-tarea4-vfn2q` (`Running`), manteniendo las `3` réplicas deseadas.

![Intento de eliminación de un Pod](intento-eliminacion.png)

---

## 4. Escalado a 15 réplicas

```bash
kubectl scale replicaset.apps/replicaset-tarea4 --replicas=15 && kubectl get all
```

**Explicación:**
- `kubectl scale replicaset.apps/replicaset-tarea4 --replicas=15`: Escala el ReplicaSet de `3` a `15` réplicas.
- `&& kubectl get all`: Muestra `DESIRED 15` y `CURRENT 15`, con los 3 Pods anteriores en `Running` y los 12 nuevos en `ContainerCreating` y `Pending`.

![Escalado a 15 réplicas](escalado.png)

---

## 5. Eliminación del ReplicaSet

```bash
kubectl delete replicaset.apps/replicaset-tarea4
kubectl get all
```

**Explicación:**
- `kubectl delete replicaset.apps/replicaset-tarea4`: Elimina el ReplicaSet `replicaset-tarea4` junto con todos sus Pods asociados.
- `kubectl get all`: Confirma que ya no queda ningún Pod ni el ReplicaSet en el namespace `default`, permaneciendo únicamente `service/kubernetes`.

![Eliminación de replicaset-tarea4](eliminado-replicaset.png)
