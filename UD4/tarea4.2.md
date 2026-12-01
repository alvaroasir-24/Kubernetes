# 4.2. TRABAJANDO CON REPLICASET

En esta tarea se despliega un **ReplicaSet** con 3 réplicas de la imagen `iesgn/test_web:latest` y se realizan comprobaciones de creación, inspección detallada, tolerancia a fallos y escalabilidad dinámica.

---

## 1. Creación del fichero YAML del ReplicaSet

Creamos el manifiesto [tarea4.yaml](/UD4/contenido/tarea4.yaml) definiendo el ReplicaSet con:

- **Nombre del ReplicaSet:** `replicaset-tarea4-2`
- **Nombre del contenedor:** `contenedor-tarea4-2` (distinto al del ReplicaSet)
- **Réplicas:** `3`
- **Imagen:** `iesgn/test_web:latest`
- **Etiqueta y selector:** `app: tarea4-2` (coincidentes entre `spec.selector.matchLabels` y `spec.template.metadata.labels`)

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-tarea4-2
spec:
  replicas: 3
  selector:
    matchLabels:
      app: tarea4-2
  template:
    metadata:
      labels:
        app: tarea4-2
    spec:
      containers:
        - image: iesgn/test_web:latest
          name: contenedor-tarea4-2
```

![Fichero YAML tarea4.yaml](/img/4.2.1.png)

---

## 2. Creación del ReplicaSet y comprobación de los 3 Pods

Aplicamos el manifiesto `tarea4.yaml` y comprobamos con `kubectl get all` que se ha creado `replicaset.apps/replicaset-tarea4-2` junto con sus 3 Pods en estado `Running` (`4l8p9`, `sztsd` y `tll8z`):

```bash
kubectl apply -f tarea4.yaml
kubectl get all
```

![Creación del ReplicaSet replicaset-tarea4-2 y los 3 Pods en ejecución](/img/4.2.2.png)

---

## 3. Información detallada del ReplicaSet

Consultamos la descripción completa de `replicaset-tarea4-2`, donde se muestran el selector (`app=tarea4-2`), las 3 réplicas activas (`3 current / 3 desired`), la plantilla del contenedor (`contenedor-tarea4-2` con la imagen `iesgn/test_web:latest`) y los eventos de creación de los tres Pods:

```bash
kubectl describe replicaset.apps/replicaset-tarea4-2
```

![Información detallada del ReplicaSet replicaset-tarea4-2 con kubectl describe](/img/4.2.3.png)

---

## 4. Tolerancia a fallos (`kubectl delete pod`)

Eliminamos manualmente uno de los 3 Pods (`pod/replicaset-tarea4-2-4l8p9`) y comprobamos inmediatamente que el ReplicaSet crea un nuevo Pod (`pod/replicaset-tarea4-2-wk8mk`) para mantener siempre las 3 réplicas en estado `Running`:

```bash
kubectl delete pod/replicaset-tarea4-2-4l8p9
kubectl get all
```

![Tolerancia a fallos: eliminación de un Pod y recreación automática](/img/4.2.4.png)

---

## 5. Escalabilidad a 6 réplicas (`kubectl scale`)

Escalamos el ReplicaSet `replicaset-tarea4-2` de 3 a 6 réplicas. Kubernetes conserva los 3 Pods en ejecución y crea 3 Pods nuevos (`cgdwh`, `nns9g` y `xcm4z`) hasta alcanzar `DESIRED: 6` y `CURRENT: 6`:

```bash
kubectl scale rs replicaset-tarea4-2 --replicas=6
kubectl get all
```

![Escalado del ReplicaSet replicaset-tarea4-2 a 6 réplicas](/img/4.2.5.png)

---

## 6. Redirección de puertos (`kubectl port-forward`) y acceso web

Redirigimos el puerto local `8080` al puerto `80` del ReplicaSet `replicaset-tarea4-2` para comprobar la aplicación desplegada desde el navegador:

```bash
kubectl port-forward replicaset.apps/replicaset-tarea4-2 8080:80
```

![Redirección de puertos sobre replicaset-tarea4-2 con kubectl port-forward](/img/4.2.6.png)

Al abrir `http://localhost:8080`, verificamos que la web de `iesgn/test_web:latest` responde correctamente:

![Aplicación web iesgn/test_web:latest accesible en localhost:8080](/img/4.2.7.png)

---

## 7. Eliminación del ReplicaSet (`kubectl delete -f`)

Por último, eliminamos el ReplicaSet mediante el manifiesto `tarea4.yaml` y comprobamos con `kubectl get all` que todos los Pods asociados se han borrado correctamente, dejando el *namespace* `default` limpio:

```bash
kubectl delete -f tarea4.yaml
kubectl get all
```

![Eliminación del ReplicaSet replicaset-tarea4-2 y limpieza del clúster](/img/4.2.8.png)
