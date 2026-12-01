# 4.2. TRABAJANDO CON REPLICASET

En esta tarea se despliega un **ReplicaSet** con 3 réplicas de la imagen `iesgn/test_web:latest` y se realizan comprobaciones de creación, inspección detallada, tolerancia a fallos y escalabilidad dinámica.

---

## 1. Creación del fichero YAML del ReplicaSet

Creamos el manifiesto [tarea4.yaml](/UD4/contenido/tarea4.yaml) definiendo el ReplicaSet con:

- **Nombre del ReplicaSet:** `replicaset-tarea4.2`
- **Nombre del contenedor:** `contenedor-tarea4.2` (distinto al del ReplicaSet)
- **Réplicas:** `3`
- **Imagen:** `iesgn/test_web:latest`
- **Etiqueta y selector:** `app: tarea4.2` (coincidentes entre `spec.selector.matchLabels` y `spec.template.metadata.labels`)

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: replicaset-tarea4.2
spec:
  replicas: 3
  selector:
    matchLabels:
      app: tarea4.2
  template:
    metadata:
      labels:
        app: tarea4.2
    spec:
      containers:
        - image: iesgn/test_web:latest
          name: contenedor-tarea4.2
```

![Fichero YAML tarea4.yaml](/img/4.2.1.png)
