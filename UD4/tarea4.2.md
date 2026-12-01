# 4.2. TRABAJANDO CON REPLICASET

En esta tarea se despliega un **ReplicaSet** con 3 réplicas de la imagen `iesgn/test_web:latest` y se realizan comprobaciones de creación, inspección detallada, tolerancia a fallos y escalabilidad dinámica.

---

## 1. Creación del fichero YAML del ReplicaSet

Creamos el manifiesto [tarea4.yaml](/UD4/contenido/tarea4.yaml) definiendo el ReplicaSet con:

- **Nombre del ReplicaSet:** distinto al del contenedor.
- **Réplicas:** `3`
- **Imagen:** `iesgn/test_web:latest`
- **Etiqueta y selector:** coincidentes entre `spec.selector.matchLabels` y `spec.template.metadata.labels`.
