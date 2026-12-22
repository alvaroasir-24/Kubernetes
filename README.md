<div align="center">

![Kubernetes Banner](/img/banner-kubernetes.png)

# ☸️ Kubernetes

**Apuntes, prácticas paso a paso y tareas de orquestación de contenedores con Kubernetes, Minikube y `kubectl`.**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Minikube](https://img.shields.io/badge/Minikube-1A73E8?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Licencia GPLv3](https://img.shields.io/badge/Licencia-GPLv3-blue?style=for-the-badge)

</div>

---

## 📚 Índice de unidades

| Unidad | Contenido |
| :---: | :--- |
| **UD1** | [1. Introducción](/UD1/1.md) |
| **UD2** | [2. Instalación](/UD2/2.md) *(Minikube, `kubectl` y autocompletado)* |
| **UD3** | [3. PODs](/UD3/3.md)<br>↳ [3.2. Tarea: Trabajando con Pods](/UD3/tarea3.2.md)<br>↳ [3.3. Tarea: Trabajando con un Pod multicontenedor](/UD3/tarea3.3.md) |
| **UD4** | [4. Replica sets](/UD4/4.md)<br>↳ [4.2. Tarea: Trabajando con ReplicaSet](/UD4/tarea4.2.md) |
| **UD5** | [5. Deployment](/UD5/5.md)<br>↳ [5.4. Tarea: Despliegue de la aplicación GuestBook](/UD5/tarea5.4.md) |
| **UD6** | [6. Acceso a las aplicaciones: Services](/UD6/6.md) |
| **UD7** | [7. Helm: Despliegue de WordPress](/UD7/7.md) |
| **Anexo** | [Anexo: Despliegue de la aplicación Temperaturas](/Anexo/anexo.md) |

---

## 📁 Estructura del repositorio

```text
Kubernetes/
├── README.md
├── img/            # Capturas de pantalla y recursos gráficos
├── UD1/            # 1.md (Introducción)
├── UD2/            # 2.md (Instalación) + contenido/ (PDFs y ODTs)
├── UD3/            # 3.md, tarea3.2.md, tarea3.3.md + contenido/ (PDFs y YAMLs)
├── UD4/            # 4.md (Replica sets) + contenido/ (PDF y YAML)
├── UD5/            # 5.md (Deployment)
├── UD6/            # 6.md (Services) + contenido/ (temario, YAMLs y Temperaturas.zip)
├── UD7/            # 7.md (Helm y WordPress) + contenido/ (PDF)
└── Anexo/          # anexo.md (Ejemplo Temperaturas) + contenido/ (PDF y YAMLs)
```

---

## 🛠️ Entorno utilizado

- **Sistema operativo:** Ubuntu Linux
- **Clúster local:** Minikube (`containerd` / Docker / VirtualBox)
- **CLI:** `kubectl` con autocompletado en Bash
