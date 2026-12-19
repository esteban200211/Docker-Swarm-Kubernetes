# Grafana + Redis en Kubernetes: Deployment y ReplicaSet

Este repositorio despliega **Grafana** (visualización y monitoreo) con un **Deployment** de 3 réplicas, y **Redis** (caché en memoria) con un **ReplicaSet** independiente. Con eso se ven los dos objetos y la diferencia entre ellos.

## Estructura

```
k8s/
├── 00-namespace.yaml          # Namespace "monitoreo"
├── 02-grafana-configmap.yaml  # Datasource + dashboard provisionados (ConfigMap)
├── 03-grafana-deployment.yaml # Deployment: 3 réplicas, RollingUpdate, probes
├── 04-grafana-service.yaml    # Service NodePort 30300 -> puerto 3000
└── 05-redis-replicaset.yaml   # ReplicaSet de Redis (3 réplicas) + Service ClusterIP
```

## Requisitos

- Un clúster de Kubernetes: Docker Desktop (Kubernetes activado), minikube o kind
- `kubectl`

## Despliegue

El Secret de Grafana no se incluye en el repositorio. Créalo en el clúster antes
de aplicar el resto de los manifiestos; sustituye el marcador por una contraseña
segura y no guardes ese valor en Git:

```bash
kubectl apply -f k8s/00-namespace.yaml
kubectl -n monitoreo create secret generic grafana-admin --from-literal=admin-user=admin --from-literal=admin-password='<tu-contraseña-segura>'
kubectl apply -f k8s/
kubectl -n monitoreo rollout status deployment/grafana
kubectl -n monitoreo get deploy,rs,pods,svc -o wide
```

## Acceso a Grafana

| Entorno | URL |
|---|---|
| Clúster con NodePort accesible (minikube, kubeadm, nodo real) | `http://<IP-del-nodo>:30300` (en minikube: `minikube service grafana -n monitoreo`) |
| Docker Desktop / kind (el NodePort no se publica al host) | `kubectl -n monitoreo port-forward svc/grafana 3000:80` y luego `http://localhost:3000` |

- Entrada anónima con rol **Viewer**: el dashboard *Demo Deployment + ReplicaSet* abre como página de inicio.
- Usuario administrador: `admin` y la contraseña que definiste al crear el Secret.

## Pruebas de Deployment y ReplicaSet

```bash
# Jerarquía: Deployment -> ReplicaSet -> Pods
kubectl -n monitoreo get rs -l app=grafana
kubectl -n monitoreo get pods -l app=grafana -o jsonpath='{range .items[*]}{.metadata.name} -> {.metadata.ownerReferences[0].name}{"\n"}{end}'

# Autorecuperación: se borra un Pod y el ReplicaSet crea otro
kubectl -n monitoreo delete pod <pod-de-grafana>
kubectl -n monitoreo get pods -w

# Escalado
kubectl -n monitoreo scale deployment grafana --replicas=5
kubectl -n monitoreo scale replicaset redis-cache --replicas=5

# Rolling update y rollback (solo con Deployment)
kubectl -n monitoreo set image deployment/grafana grafana=grafana/grafana:11.3.1
kubectl -n monitoreo rollout status deployment/grafana
kubectl -n monitoreo rollout history deployment/grafana
kubectl -n monitoreo rollout undo deployment/grafana

# Limitación del ReplicaSet solo: cambia el template, pero los Pods existentes no
kubectl -n monitoreo set image replicaset/redis-cache redis=redis:7.2-alpine
kubectl -n monitoreo get pods -l app=redis-cache -o custom-columns=POD:.metadata.name,IMAGEN:.spec.containers[0].image

# Probar Redis desde dentro del clúster
kubectl -n monitoreo run redis-cliente --rm -it --restart=Never --image=redis:7.4-alpine -- redis-cli -h redis-cache PING
```

## Deployment o ReplicaSet

| | ReplicaSet | Deployment |
|---|---|---|
| Mantiene N réplicas y reemplaza Pods caídos | Sí | Sí (a través de su ReplicaSet) |
| Escalado | Sí | Sí |
| Actualiza Pods al cambiar la imagen | No | Sí, con rolling update |
| Historial y rollback | No | Sí (`rollout history` / `rollout undo`) |
| Uso recomendado | Lo administra un Deployment | Aplicaciones sin estado en producción |

> **Importante sobre Redis:** las 3 réplicas del ReplicaSet son instancias independientes y el Service reparte las conexiones entre ellas. Si haces `SET` y luego `GET` a través del Service, a veces la clave aparece y a veces no. El ReplicaSet copia el *Pod*, no los *datos*. Esta configuración sirve como caché efímera. Para datos persistentes se usa un **StatefulSet** con replicación de Redis (o Redis Sentinel/Cluster).

## Limpieza

```bash
kubectl delete namespace monitoreo
```
