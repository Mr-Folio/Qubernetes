# 05. Deployments - MediaWiki (Actualizaciones y Rollback)

Documentación de la práctica de **Deployments** usando el manifiesto [mediawiki-deployment.yaml](mediawiki-deployment.yaml), incluyendo despliegues sucesivos, detección de fallo (`ImagePullBackOff`) y vuelta atrás (*rollback*) a una revisión específica.

---

## 1. Despliegue inicial de MediaWiki (`1.38.5`)

```bash
kubectl apply -f mediawiki-deployment.yaml
kubectl get all
```

**Explicación:**
- `kubectl apply -f mediawiki-deployment.yaml`: crea el `Deployment` `mediawiki` junto con su `ReplicaSet` y su `Pod` (`mediawiki:1.38.5`).
- En la primera comprobación el Pod aparece en `ContainerCreating` mientras descarga la imagen, y segundos después pasa a `Running` (`1/1`, `AVAILABLE 1`).

![Despliegue inicial (ContainerCreating)](capturas/01-despliegue-mediawiki.png)

![Despliegue activo (Running)](capturas/03-mediawiki-running.png)

---

## 2. Anotación del despliegue, historial y `port-forward` (`1.38.5`)

```bash
kubectl annotate deployment.apps/mediawiki kubernetes.io/change-cause="primer despliegue. Desplegamos la version 1.38.5"
kubectl rollout history deployment.apps/mediawiki
kubectl port-forward deployment.apps/mediawiki 8080:80
```

**Explicación:**
- `kubectl annotate ... kubernetes.io/change-cause="..."`: guarda una descripción legible para la revisión actual en el historial del Deployment.
- `kubectl rollout history`: muestra las revisiones registradas (`REVISION 1`).
- `kubectl port-forward deployment.apps/mediawiki 8080:80`: expone el puerto `80` del Deployment en `http://localhost:8080`, mostrando **MediaWiki 1.38.5**.

![Anotación y rollout history](capturas/02-anotacion-rollout.png)

![MediaWiki 1.38.5 en navegador](capturas/04-port-forward-1-38-5.png)

---

## 3. Actualización a MediaWiki `1.39.1` (`REVISION 2`)

Tras actualizar la imagen en [mediawiki-deployment.yaml](mediawiki-deployment.yaml) a `mediawiki:1.39.1`, aplicar y anotar:

```bash
kubectl rollout history deployment.apps/mediawiki
kubectl port-forward deployment.apps/mediawiki 8080:80
```

**Explicación:**
- `kubectl rollout history` ya muestra dos revisiones (`1` con `1.38.5` y `2` con `1.39.1`).
- Al acceder a `http://localhost:8080` se verifica que la aplicación se ha actualizado sin interrupción a **MediaWiki 1.39.1**.

![Historial con revisión 1 y 2](capturas/05-actualizacion-1-39-1-history.png)

![MediaWiki 1.39.1 en navegador](capturas/06-port-forward-1-39-1.png)

---

## 4. Tercer despliegue fallido (`version 2` → `ImagePullBackOff`)

```bash
nano mediawiki-deployment.yaml
kubectl apply -f mediawiki-deployment.yaml
kubectl annotate deployment.apps/mediawiki kubernetes.io/change-cause="tercer despliegue. Desplegamos la version 2"
kubectl rollout history deployment.apps/mediawiki
kubectl get all
```

**Explicación:**
- Al intentar desplegar una etiqueta inexistente (`mediawiki:2`), `kubectl get all` muestra el nuevo Pod en estado **`ImagePullBackOff`** (`0/1`).
- Gracias a la estrategia *RollingUpdate* del Deployment, Kubernetes **mantiene en `Running` el Pod de la versión `1.39.1`** (`AVAILABLE 1`), evitando que el servicio caiga.

![Historial con tercer despliegue](capturas/07-tercer-despliegue-v2.png)

![Error ImagePullBackOff manteniendo versión anterior](capturas/08-error-imagepullbackoff.png)

---

## 5. Rollback a la revisión `1` (`--to-revision=1`)

```bash
kubectl rollout undo deployment.apps/mediawiki --to-revision=1
kubectl rollout history deployment.apps/mediawiki
kubectl port-forward deployment.apps/mediawiki 8080:80
```

**Explicación:**
- `kubectl rollout undo deployment.apps/mediawiki --to-revision=1`: revierte el Deployment directamente a la **revisión 1** (`1.38.5`).
- En `kubectl rollout history`, la revisión `1` se convierte en la nueva revisión activa (`REVISION 5` con `primer despliegue. Desplegamos la version 1.38.5`).

![Rollback a revisión 1](capturas/09-rollback-revision-1.png)
