# Despliegue de aplicaciones con Helm

**Helm** es el gestor de paquetes para **Kubernetes**. Permite instalar, actualizar y desinstalar aplicaciones complejas de forma reproducible mediante **Charts** (paquetes con plantillas YAML parametrizables) gestionados desde **repositorios**.

- **Chart:** paquete que agrupa los manifiestos de Kubernetes (`Deployment`, `Service`, `Secret`, `PVC`, etc.) y sus valores por defecto (`values.yaml`).
- **Repository:** catálogo remoto donde se alojan los *charts* (por ejemplo, **Bitnami**).
- **Release:** instancia concreta de un *chart* desplegada en el clúster.

Documentación oficial: https://helm.sh/docs/

---

## Práctica: Instalación de Helm 4 y Despliegue de WordPress

Basado en el enunciado `Practica_Helm_WordPress.pdf`.

### 1. Instalación en Windows *(referencia)*

```powershell
winget install Helm.Helm
helm version
```

**Explicación:** En Windows puede instalarse desde PowerShell con `winget` y verificar la versión tras reabrir la terminal.

---

### 2. Instalación de Helm 4 en Linux (Ubuntu/Debian)

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
less get_helm.sh
./get_helm.sh
helm version
```

**Explicación:** Descargamos el script oficial de **Helm 4**, le asignamos permisos de ejecución (`chmod 700`), revisamos su contenido con `less` (`q` para salir), lo ejecutamos y comprobamos la versión instalada con `helm version`.

---

### 3. Comprobación de acceso al clúster de Kubernetes

```bash
kubectl get nodes
helm list -A
```

**Explicación:** Validamos que tanto `kubectl` como `helm` se comunican correctamente con nuestro clúster de Minikube y consultamos las *releases* existentes en todos los *namespaces* (`-A`).

---

### 4. Gestión de repositorios de Charts (Bitnami)

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo list
helm repo update
```

**Explicación:** Añadimos el repositorio de **Bitnami**, comprobamos la lista de repositorios registrados y actualizamos sus índices locales. *(Para eliminarlo al finalizar la práctica: `helm repo remove bitnami`).*

---

### 5. Buscar e instalar WordPress

```bash
helm search repo wordpress
helm show chart bitnami/wordpress
```

**Explicación:** Buscamos el *chart* de WordPress disponible en el repositorio y consultamos sus metadatos (versión del *chart*, versión de la app y descripción).

```bash
helm install mi-wordpress bitnami/wordpress \
  --set wordpressUsername=admin \
  --set wordpressPassword=Practica123 \
  --set service.type=NodePort
```

**Explicación:** Desplegamos la *release* `mi-wordpress` indicando el usuario (`admin`), contraseña de laboratorio (`Practica123`) y tipo de servicio `NodePort` para permitir el acceso externo al clúster.

```bash
helm list
kubectl get all
kubectl get pvc
kubectl get pods -w
```

**Explicación:** Comprobamos la *release* desplegada, los `Pods`, `ReplicaSets`, `Deployments`/`StatefulSets`, `Services` y volúmenes persistentes (`PVC`), y supervisamos con `-w` hasta que ambos Pods (WordPress y MariaDB) estén `1/1 Running` (`Ctrl+C` para salir).

> [!NOTE]
> Si la práctica se entrega también como **Tarea 10.2** (`Tarea10.2.docx`), puede añadirse el parámetro `--set wordpressBlogName="Óscar Lavado"` para personalizar el título del blog.

---

### 6. Acceder a WordPress (`/wp-admin`)

```bash
minikube ip
kubectl get svc mi-wordpress
```

**Explicación:** Obtenemos la IP de Minikube y el puerto `NodePort` HTTP asignado (puerto `80`), y accedemos desde el navegador a `http://<IP_MINIKUBE>:<NODEPORT>/wp-admin` con las credenciales de laboratorio (`admin` / `Practica123`).

---

### 7. Desinstalar WordPress y limpiar el PVC

```bash
helm uninstall mi-wordpress
kubectl get pvc
kubectl delete pvc data-mi-wordpress-mariadb-0
```

**Explicación:** Desinstalamos la *release* con `helm uninstall mi-wordpress`. Como los volúmenes persistentes (`PVC`) no se borran automáticamente para evitar pérdida accidental de datos, comprobamos con `kubectl get pvc` y, si queremos empezar desde cero, eliminamos `data-mi-wordpress-mariadb-0`.

---

## Capturas de la práctica

> **Estado:** A la espera de las capturas en `/home/2asird/2asir/Proyecto/CUBERNETES/helm/capturas/`. En cuanto se añadan, se irán documentando aquí una por una con sus comandos y explicación.
