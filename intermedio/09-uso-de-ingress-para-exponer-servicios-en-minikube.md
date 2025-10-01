# Práctica 9: Uso de Ingress para Exponer Servicios en Minikube

**Nivel:** Intermedio

> **Nota importante:** en Minikube debes habilitar el Ingress Controller integrado y usar la IP de Minikube para resolver tu host local.

## Problema

Tienes varios servicios (frontend y backend) en tu clúster de Minikube y deseas un único punto de entrada HTTP con rutas basadas en la URL.

## Solución paso a paso

1. Habilitar el addon de Ingress en Minikube:

```bash
minikube addons enable ingress
```

2. Verificar que el Ingress Controller esté corriendo:

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=ingress-nginx
```

3. Definir el recurso Ingress (`app-ingress.yaml`):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
   name: app-ingress
   annotations:
      nginx.ingress.kubernetes.io/rewrite-target: /
spec:
   rules:
   - host: ejemplo.minikube
      http:
      paths:
      - path: /frontend
         pathType: Prefix
         backend:
            service:
            name: frontend-service
            port:
               number: 80
      - path: /api
         pathType: Prefix
         backend:
            service:
            name: backend-service
            port:
               number: 80
```

4. Aplicar el Ingress:

```bash
kubectl apply -f app-ingress.yaml
```

5. Obtener la IP de Minikube:

```bash
minikube ip
```

6. Editar tu `/etc/hosts` local:

```bash
echo "$(minikube ip) ejemplo.minikube" | sudo tee -a /etc/hosts
```

7. Probar rutas desde tu máquina:

```bash
curl http://ejemplo.minikube/frontend
curl http://ejemplo.minikube/api
```

[↑ Volver al Índice](./Home)
