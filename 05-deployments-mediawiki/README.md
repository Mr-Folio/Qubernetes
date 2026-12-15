# 05. Deployments - MediaWiki

Documentación de la práctica de **Deployments** usando el manifiesto [mediawiki-deployment.yaml](mediawiki-deployment.yaml), con cada comando explicado y su captura correspondiente.

---

## 1. Despliegue de MediaWiki (`kubectl apply` y `kubectl get all`)

Manifiesto utilizado: [mediawiki-deployment.yaml](mediawiki-deployment.yaml) (`kind: Deployment`, `replicas: 1`, imagen `mediawiki:1.38.5`, puerto `80`).

```bash
kubectl apply -f mediawiki-deployment.yaml
kubectl get all
```

**Explicación:**
- `kubectl apply -f mediawiki-deployment.yaml`: crea el `Deployment` llamado `mediawiki`.
- `kubectl get all`: muestra la jerarquía creada automáticamente por Kubernetes:
  - `deployment.apps/mediawiki` (`UP-TO-DATE 1`)
  - `replicaset.apps/mediawiki-b5b4f6796` (`DESIRED 1`, `CURRENT 1`)
  - `pod/mediawiki-b5b4f6796-t76s9` (en estado `ContainerCreating` mientras descarga e inicia `mediawiki:1.38.5`).

![Despliegue inicial de MediaWiki](capturas/01-despliegue-mediawiki.png)

---

## 2. Anotación del cambio e historial de despliegues (`annotate` y `rollout history`)

```bash
kubectl annotate deployment.apps/mediawiki kubernetes.io/change-cause="Primer despliegue. Desplegamos 1.38.5"
kubectl rollout history deployment.apps/mediawiki
```

**Explicación:**
- `kubectl annotate ... kubernetes.io/change-cause="..."`: añade una anotación descriptiva al Deployment para registrar el motivo de la revisión actual.
- `kubectl rollout history deployment.apps/mediawiki`: muestra el historial de revisiones del Deployment, apareciendo `REVISION 1` con `CHANGE-CAUSE: Primer despliegue. Desplegamos 1.38.5`.

![Anotación y rollout history de MediaWiki](capturas/02-anotacion-rollout.png)
