# Anexo: Despliegue de la aplicación Temperaturas

En este anexo se recoge el ejemplo completo de despliegue de la aplicación **Temperaturas**, formada por un **frontend** y un **backend** comunicados mediante Services e expuestos opcionalmente con Ingress.

> [!NOTE]
> El diagrama completo de la arquitectura puede consultarse en [Modulo6.-Temperaturas.drawio.pdf](/Anexo/contenido/Modulo6.-Temperaturas.drawio.pdf).

---

## Arquitectura del ejemplo

1. **Frontend (`temperaturas-frontend`):**
   - **Deployment** ([frontend-deployment.yaml](/Anexo/contenido/frontend-deployment.yaml)): `3` réplicas de `iesgn/temperaturas_frontend` escuchando en el puerto `3000` (`http-server`).
   - **Service** ([frontend-srv.yaml](/Anexo/contenido/frontend-srv.yaml)): tipo **`NodePort`**, expone el puerto `3000` hacia `targetPort: http-server` para permitir el acceso desde el exterior (`<IP-minikube>:<NodePort>`).

2. **Backend (`temperaturas-backend`):**
   - **Deployment** ([backend-deployment.yaml](/Anexo/contenido/backend-deployment.yaml)): `1` réplica de `iesgn/temperaturas_backend` escuchando en el puerto `5000` (`api-server`).
   - **Service** ([backend-srv.yaml](/Anexo/contenido/backend-srv.yaml)): tipo **`ClusterIP`**, expone el puerto `5000` hacia `targetPort: api-server` de forma interna para que los Pods del frontend puedan resolver `temperaturas-backend` por DNS.

3. **Ingress (opcional):**
   - **Ingress** ([ingress.1.yaml](/Anexo/contenido/ingress.1.yaml)): enruta las peticiones HTTP al host `www.temperaturas.org` hacia el Service `temperaturas-frontend` en el puerto `3000`.

---

## Despliegue paso a paso

```bash
# 1. Desplegar el frontend y su Service NodePort
kubectl apply -f Anexo/contenido/frontend-deployment.yaml
kubectl apply -f Anexo/contenido/frontend-srv.yaml

# 2. Desplegar el backend y su Service ClusterIP
kubectl apply -f Anexo/contenido/backend-deployment.yaml
kubectl apply -f Anexo/contenido/backend-srv.yaml

# 3. Comprobar recursos desplegados
kubectl get all
```

*(Opcionalmente, si hay un Ingress Controller habilitado en Minikube, se puede aplicar también `kubectl apply -f Anexo/contenido/ingress.1.yaml`).*

---

## Contenido en `Anexo/contenido/`

- [Modulo6.-Temperaturas.drawio.pdf](/Anexo/contenido/Modulo6.-Temperaturas.drawio.pdf)
- [frontend-deployment.yaml](/Anexo/contenido/frontend-deployment.yaml)
- [frontend-srv.yaml](/Anexo/contenido/frontend-srv.yaml)
- [backend-deployment.yaml](/Anexo/contenido/backend-deployment.yaml)
- [backend-srv.yaml](/Anexo/contenido/backend-srv.yaml)
- [ingress.1.yaml](/Anexo/contenido/ingress.1.yaml)
