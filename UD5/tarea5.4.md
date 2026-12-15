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
