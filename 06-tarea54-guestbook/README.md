# 06. Tarea 5.4 - Despliegue de Guestbook y Redis

Documentación del despliegue de la aplicación **Guestbook** ([guestbook-deployment.yaml](guestbook-deployment.yaml)) y su base de datos **Redis** ([redis-deployment.yaml](redis-deployment.yaml)) mediante Deployments.

---

## 1. Despliegue del frontend (`guestbook`)

```bash
kubectl apply -f guestbook-deployment.yaml
kubectl get all
```

**Explicación:**
- Despliega `deployment.apps/guestbook` con `3` réplicas (`iesgn/guestbook`, puerto `5000`), todas en estado `Running` (`3/3`).

![Despliegue de Guestbook](capturas/01-guestbook-despliegue.png)

---

## 2. Despliegue del backend (`redis`)

```bash
kubectl apply -f redis-deployment.yaml
kubectl get all
```

**Explicación:**
- Despliega `deployment.apps/redis` con `1` réplica (`redis`, puerto `6379`) en estado `Running` (`1/1`).
- En la lista de servicios (`service/...`) sigue apareciendo únicamente `service/kubernetes`.

![Despliegue de Redis](capturas/02-redis-despliegue.png)

---

## 3. Acceso a Guestbook y motivo del error de conexión

Al exponer el Deployment `guestbook` (por ejemplo con `kubectl port-forward deployment.apps/guestbook 8080:5000`) y abrir `http://localhost:8080`, la web muestra el mensaje:

> **`Waiting for database connection...`**

![Guestbook esperando conexión a la base de datos](capturas/03-guestbook-waiting-db.png)

### ¿Por qué no se ha podido conectar con la base de datos?

1. **Falta el `Service` de Redis**: en Kubernetes, los Pods tienen IPs dinámicas y efímeras, por lo que `guestbook` intenta conectarse a Redis mediante su nombre de servicio DNS interno (por ejemplo `redis:6379`).
2. **Solo se han creado los `Deployments`**: como se observa en `kubectl get all`, no existe ningún `Service` para `redis` (únicamente aparece `service/kubernetes`).
3. **Solución**: crear un `Service` (tipo `ClusterIP`) que seleccione las etiquetas `app: redis, tier: backend` y exponga el puerto `6379` para que el DNS interno de Kubernetes resuelva el nombre `redis` y encamine el tráfico desde los Pods de `guestbook` hasta el Pod de `redis`.
