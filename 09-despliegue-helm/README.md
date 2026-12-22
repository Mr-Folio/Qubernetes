# Despliegue de aplicaciones con Helm

**Helm** es el gestor de paquetes para **Kubernetes**. Permite instalar, actualizar y desinstalar aplicaciones complejas de forma reproducible mediante **Charts** (paquetes con plantillas YAML parametrizables) gestionados desde **repositorios**.

- **Chart:** paquete que agrupa los manifiestos de Kubernetes (`Deployment`, `Service`, `Secret`, `PVC`, etc.) y sus valores por defecto (`values.yaml`).
- **Repository:** catálogo remoto donde se alojan los *charts* (por ejemplo, **Bitnami**).
- **Release:** instancia concreta de un *chart* desplegada en el clúster.

---

## Tarea 10.2 — Instalación de WordPress con Helm

Basado en el enunciado `Modulo10/Tarea10.2.docx`.

### Paso 1 — Instalar la última versión de Helm

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

**Explicación:** Descargamos e instalamos Helm 3 y comprobamos con `helm version` que el binario está disponible y operativo en el equipo.

---

### Paso 2 — Añadir el repositorio de Bitnami y actualizar el índice

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

**Explicación:** Registramos el repositorio oficial de *charts* de **Bitnami** con el alias `bitnami` y actualizamos la caché local de paquetes disponibles.

---

### Paso 3 — Buscar el chart de WordPress (`pantallazo1.jpg`)

```bash
helm search repo bitnami/wordpress
```

**Explicación:** Buscamos el *chart* `bitnami/wordpress` en el repositorio añadido para comprobar su nombre exacto, versión del *chart* y versión de la aplicación WordPress.

> *Captura pendiente:* `pantallazo1.jpg` (búsqueda del chart con `helm`).

---

### Paso 4 — Consultar parámetros del chart (`service.type` y `wordpressBlogName`)

```bash
helm show values bitnami/wordpress | grep -E "wordpressBlogName|^\s*type:"
```

**Explicación:** Revisamos los parámetros configurables del *chart* de WordPress para personalizar:
- `service.type=NodePort`: expone WordPress mediante un puerto `NodePort` accesible desde fuera del clúster.
- `wordpressBlogName="Óscar Lavado"`: establece el título personalizado del blog.

---

### Paso 5 — Instalar WordPress con Helm (`pantallazo2.jpg`)

```bash
helm install mi-wordpress bitnami/wordpress \
  --set service.type=NodePort \
  --set wordpressBlogName="Óscar Lavado"

helm list
helm status mi-wordpress
```

**Explicación:** Desplegamos la *release* `mi-wordpress` a partir del *chart* `bitnami/wordpress` sobrescribiendo los valores deseados mediante `--set`. Con `helm list` y `helm status mi-wordpress` confirmamos que el despliegue está en estado `deployed` y vemos las instrucciones para obtener la contraseña de administrador y la URL de acceso.

> [!NOTE]
> Si el repositorio clásico de Bitnami devuelve aviso por migración a **OCI / Bitnami Legacy**, también puede comprobarse o usarse el *chart* equivalente `oci://registry-1.docker.io/bitnamicharts/wordpress`.

> *Captura pendiente:* `pantallazo2.jpg` (despliegue correcto con `helm`).

---

### Paso 6 — Comprobar los recursos creados en Kubernetes (`pantallazo3.jpg`)

```bash
kubectl get pods,rs,deploy,svc
```

**Explicación:** Verificamos todos los objetos creados automáticamente por el *chart* de Helm en el clúster: `Pods` (WordPress y MariaDB en estado `Running`), `ReplicaSets`, `Deployments`/`StatefulSets` y `Services` (incluyendo el `NodePort` de WordPress).

> *Captura pendiente:* `pantallazo3.jpg` (Pods, ReplicaSets, Deployments y Services creados).

---

### Paso 7 — Acceder al blog de WordPress (`pantallazo4.jpg`)

```bash
minikube service mi-wordpress --url
```

**Explicación:** Obtenemos la URL pública del servicio `NodePort` en Minikube y la abrimos en el navegador, verificando que carga la página principal de WordPress con **Óscar Lavado** como título del blog.

> *Captura pendiente:* `pantallazo4.jpg` (acceso al blog en el navegador mostrando tu nombre como título).

---

## Entrega de la Tarea 10.2

Una vez guardadas las 4 capturas en `/home/2asird/2asir/Proyecto/CUBERNETES/helm/capturas/`:
- `pantallazo1.jpg`
- `pantallazo2.jpg`
- `pantallazo3.jpg`
- `pantallazo4.jpg`

Se comprimen en el fichero:

```text
Tarea_10.2_Oscar_Lavado.zip
```
