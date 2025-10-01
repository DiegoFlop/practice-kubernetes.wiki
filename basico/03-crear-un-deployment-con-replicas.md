# Práctica 3: Crear un Deployment con réplicas

**Nivel:** Básico

## Problema

Necesitas alta disponibilidad para tu aplicación Nginx, con 3 réplicas y actualizaciones automáticas.

## Solución paso a paso

1. Crear el Deployment (`nginx-deployment.yaml`):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:latest
        ports:
        - containerPort: 80
```

2. Aplicar el Deployment:

```bash
kubectl apply -f nginx-deployment.yaml
```

3. Verificar réplicas:

```bash
kubectl get deployment nginx-deployment
kubectl get pods -l app=nginx
```

4. Actualizar la imagen:

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.21
```

[↑ Volver al Índice](./Home)
