# Tema 4 - ReplicaSet en Kubernetes

Documentación de la práctica de **ReplicaSet** usando el manifiesto [nginx-rs.yaml](nginx-rs.yaml), ordenada exactamente según la secuencia de comandos ejecutados, con su explicación y captura correspondiente.

---

## 1. Creación y comprobación del ReplicaSet

```bash
kubectl aplly -f nginx-rs.yaml
kubectl apply -f nginx-rs.yaml
kubectl get all
```

**Explicación:**
- `kubectl aplly -f nginx-rs.yaml`: Error tipográfico en el subcomando (`aplly` en lugar de `apply`); `kubectl` sugiere `apply`.
- `kubectl apply -f nginx-rs.yaml`: Aplica el manifiesto [nginx-rs.yaml](nginx-rs.yaml) creando `replicaset.apps/replicaset-nginx` con `replicas: 2`.
- `kubectl get all`: Lista los recursos activos en el namespace `default`, mostrando `replicaset.apps/replicaset-nginx` (`DESIRED 2`, `CURRENT 2`, `READY 2`) y los dos Pods creados automáticamente (`pod/replicaset-nginx-fdf2x` y `pod/replicaset-nginx-xq7cg`).

![Creación del ReplicaSet](capturas/replica-nginx.png)

---

## 2. Redirección de puertos (`port-forward`)

```bash
kubectl port-forward replicaset.apps/replicaset-nginx 8080:80
```

**Explicación:**
- `kubectl port-forward replicaset.apps/replicaset-nginx 8080:80`: Crea un túnel desde el puerto local `8080` hacia el puerto `80` de uno de los Pods gestionados por `replicaset-nginx`, permitiendo acceder al servidor Nginx en `http://localhost:8080`.

![Port-forward del ReplicaSet](capturas/port-forwarding.png)

---

## 3. Inspección de etiquetas y detalles (`describe`)

```bash
kubectl describe replicaset.apps/replicaset-nginx
```

**Explicación:**
- `kubectl describe replicaset.apps/replicaset-nginx`: Muestra la configuración completa del ReplicaSet:
  - `Selector: app=nginx` (etiqueta con la que identifica los Pods bajo su control).
  - `Replicas: 2 current / 2 desired` y `Pods Status: 2 Running`.
  - `Pod Template`: plantilla usada para crear nuevos Pods (`Labels: app=nginx`, imagen `nginx`, contenedor `contenedor-nginx`).
  - `Events`: registro de creación (`SuccessfulCreate`) de los Pods `replicaset-nginx-fdf2x` y `replicaset-nginx-xq7cg`.

![Descripción y etiquetas del ReplicaSet](capturas/etiquetas.png)

---

## 4. Prueba de tolerancia a fallos (eliminación de un Pod)

```bash
kubectl get all
kubectl delete pod/replicaset-nginx-xq7cg && kubectl get all
```

**Explicación:**
- `kubectl delete pod/replicaset-nginx-xq7cg`: Elimina manualmente uno de los dos Pods del ReplicaSet para simular un fallo.
- `&& kubectl get all`: Al comprobar inmediatamente los recursos, se observa que el controlador del ReplicaSet ha detectado que solo quedaba 1 Pod y ha creado automáticamente uno nuevo (`pod/replicaset-nginx-rrv7k` en estado `ContainerCreating`) para mantener `DESIRED 2`.

![Prueba de tolerancia a fallos](capturas/prueba_de_fallo.png)

---

## 5. Escalado a 5 réplicas

```bash
kubectl scale replicaset.apps/replicaset-nginx --replicas=5 && kubectl get all
```

**Explicación:**
- `kubectl scale replicaset.apps/replicaset-nginx --replicas=5`: Modifica el número de réplicas deseadas de `2` a `5`.
- `&& kubectl get all`: Muestra `DESIRED 5`, `CURRENT 5`, con 2 Pods en `Running` y 3 nuevos Pods en estado `ContainerCreating`.

![Escalado a 5 réplicas](capturas/replicas.png)

---

## 6. Reducción a 3 réplicas y nueva prueba de fallo

```bash
kubectl scale replicaset.apps/replicaset-nginx --replicas=3 && kubectl get all
kubectl delete pod/replicaset-nginx-fdf2x && kubectl get all
```

**Explicación:**
- `kubectl scale replicaset.apps/replicaset-nginx --replicas=3`: Reduce el número de réplicas deseadas de `5` a `3`.
- `kubectl delete pod/replicaset-nginx-fdf2x && kubectl get all`: Elimina `pod/replicaset-nginx-fdf2x` y comprueba al instante que el ReplicaSet crea un nuevo Pod de reemplazo (`pod/replicaset-nginx-l2hv7` en `ContainerCreating`) para mantener `DESIRED 3` y `CURRENT 3`.

![Prueba de fallo con 3 réplicas](capturas/fallo-1.png)

---

## 7. Escalado a 20 réplicas

```bash
kubectl scale replicaset.apps/replicaset-nginx --replicas=20 && kubectl get all
```

**Explicación:**
- `kubectl scale replicaset.apps/replicaset-nginx --replicas=20`: Escala el ReplicaSet a `20` réplicas.
- `&& kubectl get all`: Muestra los 20 Pods creados (`DESIRED 20`, `CURRENT 20`, `READY 3`), distribuidos entre `Running`, `ContainerCreating` y `Pending` mientras el clúster los va arrancando.

![Escalado a 20 réplicas](capturas/escala-20.png)

---

## 8. Reaplicación del manifiesto y eliminación del ReplicaSet

```bash
kubectl apply -f nginx-rs.yaml
kubectl get all
kubectl delete replicaset.apps/replicaset-nginx
kubectl get all
```

**Explicación:**
- `kubectl apply -f nginx-rs.yaml`: Vuelve a aplicar el manifiesto original (2 réplicas).
- `kubectl delete replicaset.apps/replicaset-nginx`: Elimina el ReplicaSet `replicaset-nginx` y, en cascada, todos los Pods gestionados por él.
- `kubectl get all` (tras un intento previo sin escribir `kubectl`): Confirma que ya no quedan Pods ni el ReplicaSet, quedando únicamente `service/kubernetes`.

![Borrado del ReplicaSet](capturas/borrado-replicaset.png)

---

## Tarea

- Manifiesto de la tarea en [Tarea/nginx-rs.yaml](Tarea/nginx-rs.yaml) y documentación en [Tarea/README.md](Tarea/README.md).
