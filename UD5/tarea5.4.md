# 5.4. TAREA: DESPLIEGUE DE LA APLICACIÓN GUESTBOOK

En esta tarea desplegamos la aplicación web **GuestBook**, dividida en dos servicios independientes mediante sendos *Deployments*:

- **Frontend (`guestbook`):** aplicación web en Python (`iesgn/guestbook`) que escucha en el puerto `5000/TCP` con `3` réplicas, definida en [guestbook-deployment.yaml](/tareas/Modulo5-Deployment/tarea54/guestbook-deployment.yaml).
- **Backend (`redis`):** base de datos Redis (`redis`) que escucha en el puerto `6379/TCP` con `1` réplica, definida en [redis-deployment.yaml](/tareas/Modulo5-Deployment/tarea54/redis-deployment.yaml).

Separar ambos servicios en Deployments distintos permite escalarlos, actualizarlos y gestionar su almacenamiento de forma independiente.

---

## 1. Despliegue de los dos Deployments

Aplicamos los dos manifiestos YAML desde `tareas/Modulo5-Deployment/tarea54/`:

```bash
kubectl apply -f redis-deployment.yaml
kubectl apply -f guestbook-deployment.yaml
```

---

## 2. Comprobación de los recursos creados

Verificamos los Deployments, ReplicaSets y Pods creados (`3` Pods de `guestbook` y `1` Pod de `redis`):

```bash
kubectl get all
```

---

## 3. Redirección de puertos (`port-forward`) y acceso desde el navegador

Redirigimos el puerto local `5000` (u otro puerto local como `8080`) al puerto `5000` del Deployment `guestbook`:

```bash
kubectl port-forward deployment.apps/guestbook 5000:5000
```

Al acceder desde el navegador a `http://localhost:5000`, la aplicación carga pero muestra el mensaje **`Waiting for database connection...`**.

### Conclusiones

- `kubectl port-forward` actúa únicamente como un *proxy* temporal para pruebas, no como un mecanismo de acceso normal a las aplicaciones.
- Los Pods de `guestbook` aún no pueden comunicarse con el Pod de `redis` porque todavía no hemos creado los recursos **Service** (que proporcionan IP virtual y resolución DNS interna entre Deployments).
