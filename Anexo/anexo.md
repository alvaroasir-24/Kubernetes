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

### 1. Despliegue del frontend (`frontend-deployment.yaml`)

Creamos el Deployment del frontend (`3` réplicas) y comprobamos los recursos creados:

```bash
kubectl apply -f frontend-deployment.yaml
kubectl get all
```

![Despliegue de temperaturas-frontend con kubectl apply](/img/anexo.1.png)

### 2. Exposición del frontend con Service `NodePort` (`frontend-srv.yaml`)

Creamos el Service `temperaturas-frontend` de tipo `NodePort` (que asigna el puerto externo `31950` mapeado al `3000`):

```bash
kubectl apply -f frontend-srv.yaml
kubectl get all
```

![Creación del Service NodePort temperaturas-frontend](/img/anexo.2.png)

### 3. Consulta de la IP de Minikube y acceso desde el navegador

Obtenemos la IP del nodo de Minikube (`192.168.59.102`):

```bash
minikube ip
```

![Consulta de la IP de Minikube](/img/anexo.3.png)

Al acceder desde el navegador a `http://192.168.59.102:31950`, la aplicación web carga correctamente (mostrando el `hostname` del Pod que atiende la petición), pero indica **"No puedo conectar con el servidor de temperaturas..."** porque todavía falta desplegar el backend y su Service `ClusterIP`:

![Acceso a Temperaturas en 192.168.59.102:31950 sin backend](/img/anexo.4.png)

### 4. Despliegue del backend (`backend-deployment.yaml`)

Desplegamos el Deployment `temperaturas-backend` (`1` réplica) y comprobamos su estado:

```bash
kubectl apply -f backend-deployment.yaml
kubectl get all
```

![Despliegue de temperaturas-backend con kubectl apply](/img/anexo.5.png)

### 5. Exposición interna del backend con Service `ClusterIP` (`backend-srv.yaml`)

Creamos el Service interno `temperaturas-backend` (`ClusterIP`, puerto `5000/TCP`) para que los Pods del frontend puedan resolverlo y comunicarse con él:

```bash
kubectl apply -f backend-srv.yaml
kubectl get all
```

![Creación del Service ClusterIP temperaturas-backend](/img/anexo.6.png)

---

## Contenido en `Anexo/contenido/`

- [Modulo6.-Temperaturas.drawio.pdf](/Anexo/contenido/Modulo6.-Temperaturas.drawio.pdf)
- [frontend-deployment.yaml](/Anexo/contenido/frontend-deployment.yaml)
- [frontend-srv.yaml](/Anexo/contenido/frontend-srv.yaml)
- [backend-deployment.yaml](/Anexo/contenido/backend-deployment.yaml)
- [backend-srv.yaml](/Anexo/contenido/backend-srv.yaml)
- [ingress.1.yaml](/Anexo/contenido/ingress.1.yaml)
