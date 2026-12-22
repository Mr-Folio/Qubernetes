# Despliegue de una aplicación: Temperatura

Práctica de despliegue multicapa en **Kubernetes** (2º ASIR) compuesta por un **frontend** web (3 réplicas), un **backend** API (1 réplica), sus **Services** (`NodePort` y `ClusterIP`) y una regla **Ingress** para el dominio `www.temperaturas.org`.

---

## Arquitectura de la aplicación

![Esquema gráfico de arquitectura: Temperatura](./capturas/esquema_arquitectura_temperatura.png)

> También disponible en formato vectorial: [esquema_arquitectura_temperatura.svg](./capturas/esquema_arquitectura_temperatura.svg)

```mermaid
flowchart LR
    U["Usuario (http://www.temperaturas.org)"] --> ING["Ingress: temperaturas (path /)"]
    ING --> FSRV["Service NodePort: temperaturas-frontend (:3000)"]
    FSRV --> FDEP["Deployment: temperaturas-frontend (3 réplicas · iesgn/temperaturas_frontend)"]
    FDEP --> BSRV["Service ClusterIP: temperaturas-backend (:5000)"]
    BSRV --> BDEP["Deployment: temperaturas-backend (1 réplica · iesgn/temperaturas_backend)"]
```

---

## Manifiestos YAML

| Archivo | Tipo (`kind`) | Nombre | Resumen técnico |
| :--- | :--- | :--- | :--- |
| [backend-deployment.yaml](./yaml/backend-deployment.yaml) | `Deployment` | `temperaturas-backend` | 1 réplica con imagen `iesgn/temperaturas_backend`, puerto `5000` (`api-server`) |
| [backend-srv.yaml](./yaml/backend-srv.yaml) | `Service` (`ClusterIP`) | `temperaturas-backend` | Expone internamente el puerto `5000` hacia `targetPort: api-server` |
| [frontend-deployment.yaml](./yaml/frontend-deployment.yaml) | `Deployment` | `temperaturas-frontend` | 3 réplicas con imagen `iesgn/temperaturas_frontend`, puerto `3000` (`http-server`) |
| [frontend-srv.yaml](./yaml/frontend-srv.yaml) | `Service` (`NodePort`) | `temperaturas-frontend` | Expone el frontend en el puerto `3000` (`targetPort: http-server`) |
| [ingress.1.yaml](./yaml/ingress.1.yaml) | `Ingress` | `temperaturas` | Enruta `http://www.temperaturas.org/` hacia `temperaturas-frontend:3000` |

### 1. Deployment Backend (`yaml/backend-deployment.yaml`)
Despliega **1 réplica** del contenedor de la API (`iesgn/temperaturas_backend`) etiquetado con `app: temperaturas` y `tier: backend`. Expone el puerto `5000` nombrado como `api-server`.

### 2. Service Backend (`yaml/backend-srv.yaml`)
Crea un servicio interno **`ClusterIP`** llamado `temperaturas-backend` que selecciona los pods `app: temperaturas, tier: backend` y redirige el tráfico del puerto `5000` al puerto nombrado `api-server` del contenedor. Solo es accesible desde dentro del clúster.

### 3. Deployment Frontend (`yaml/frontend-deployment.yaml`)
Despliega **3 réplicas** de la interfaz web (`iesgn/temperaturas_frontend`) con las etiquetas `app: temperaturas` y `tier: frontend`. Expone el puerto `3000` nombrado como `http-server`.

### 4. Service Frontend (`yaml/frontend-srv.yaml`)
Crea un servicio de tipo **`NodePort`** llamado `temperaturas-frontend` que balancea las peticiones entre las 3 réplicas del frontend, redirigiendo el puerto `3000` hacia `targetPort: http-server`.

### 5. Ingress (`yaml/ingress.1.yaml`)
Publica el acceso HTTP mediante el nombre `www.temperaturas.org` (`path: /`, `pathType: Prefix`), enviando las peticiones al servicio `temperaturas-frontend` en el puerto `3000`.

---

## Despliegue y capturas paso a paso

### Paso 1 — Despliegue del Deployment Frontend (`frontend-deployment.yaml`)

```bash
kubectl apply -f frontend-deployment.yaml
kubectl get all
```

**Qué se hace en esta captura:** Tras aplicar el despliegue del frontend, ejecutamos `kubectl get all` y verificamos que `deployment.apps/temperaturas-frontend` (`3/3`) y su `replicaset.apps/temperaturas-frontend-6dc64b9769` (`DESIRED: 3`, `CURRENT: 3`, `READY: 3`) han levantado correctamente los **3 Pods en estado `Running`** (`24k9j`, `csxfp` y `vrwjx`).

![Paso 1: Despliegue del frontend verificado con kubectl get all](./capturas/01_despliegue_frontend_get_all.png)

---

### Paso 2 — Despliegue del Service Frontend (`frontend-srv.yaml`) y Deployment Backend (`backend-deployment.yaml`)

```bash
kubectl apply -f frontend-srv.yaml
kubectl apply -f backend-deployment.yaml
kubectl get all
```

**Qué se hace en esta captura:** Comprobamos con `kubectl get all` que ya están activos `service/temperaturas-frontend` (`NodePort`, `10.104.239.195`, puerto `3000:32142/TCP`) y el despliegue `deployment.apps/temperaturas-backend` (`1/1`) con su pod `temperaturas-backend-55fb5c9c67-wlddh` en estado `Running`.

> **Incidencia detectada y solucionada:** En esta captura todavía faltaba aplicar `backend-srv.yaml`, por lo que `service/temperaturas-backend` aún no existía y el frontend mostraba el mensaje *"No puedo conectar con el servidor de temperaturas..."* al intentar resolver el nombre DNS interno `temperaturas-backend:5000`.

![Paso 2: Service frontend NodePort y Deployment backend activos antes de crear el Service backend](./capturas/02_despliegue_backend_y_service_frontend.png)

---

### Paso 3 — Despliegue del Service Backend (`backend-srv.yaml`) y comprobación en navegador

```bash
kubectl apply -f backend-srv.yaml
kubectl get all
```

**Qué se hace en esta captura:** Una vez creado `service/temperaturas-backend` (`ClusterIP`, puerto `5000/TCP`), abrimos en el navegador `http://192.168.49.2:32142` y verificamos que la aplicación **Temperaturas** carga correctamente lista para buscar municipios de España, atendida por el pod `temperaturas-frontend-6dc64b9769-24k9j`.

![Paso 3: Aplicación web Temperaturas funcionando en 192.168.49.2:32142](./capturas/03_navegador_temperaturas_funcionando.png)
