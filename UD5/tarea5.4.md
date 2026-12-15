# 5.4. TAREA: DESPLIEGUE DE LA APLICACIÓN GUESTBOOK

---

## 1. Definición de `guestbook-deployment.yaml`

Revisamos el manifiesto [guestbook-deployment.yaml](/tareas/Modulo5-Deployment/tarea54/guestbook-deployment.yaml), que define el Deployment `guestbook` (`tier: frontend`) con `3` réplicas de la imagen `iesgn/guestbook` escuchando en el puerto `5000`:

![Manifiesto guestbook-deployment.yaml en nano](/img/5.4.1.png)

---

## 2. Despliegue de `guestbook` y comprobación de recursos

Aplicamos el manifiesto y comprobamos con `kubectl get all` la creación del Deployment `deployment.apps/guestbook`, su ReplicaSet `replicaset.apps/guestbook-7776dcbf9b` y los `3` Pods asociados:

```bash
kubectl apply -f guestbook-deployment.yaml
kubectl get all
```

![Despliegue de guestbook y comprobación con kubectl get all](/img/5.4.2.png)

---

## 3. Definición de `redis-deployment.yaml`

Revisamos el manifiesto [redis-deployment.yaml](/tareas/Modulo5-Deployment/tarea54/redis-deployment.yaml), que define el Deployment `redis` (`tier: backend`) con `1` réplica de la imagen `redis` escuchando en el puerto `6379`:

![Manifiesto redis-deployment.yaml en nano](/img/5.4.3.png)

---

## 4. Despliegue de `redis` y comprobación de todos los recursos

Aplicamos `redis-deployment.yaml` y verificamos con `kubectl get all` que tanto los `3` Pods de `guestbook` como el Pod de `redis` están en estado `Running`:

```bash
kubectl apply -f redis-deployment.yaml
kubectl get all
```

![Despliegue de redis y comprobación completa con kubectl get all](/img/5.4.4.png)

---

## 5. Acceso desde el navegador (`http://localhost:8080`)

Al acceder a la aplicación mediante `port-forward` en `http://localhost:8080`, vemos el mensaje **`Waiting for database connection...`**: **no se ha podido conectar con la base de datos porque falta el intermediario** (el recurso **Service** que permita la comunicación entre los Pods de `guestbook` y el Pod de `redis`).

![Acceso a Guestbook en localhost:8080 sin conexión a la base de datos](/img/5.4.5.png)
