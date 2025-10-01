# Práctica 1: Desplegar un Pod Nginx
**Nivel:** Básico

## Problema
Quieres levantar un contenedor Nginx en tu clúster de Kubernetes para servir una página estática, pero no sabes cómo crear el manifiesto ni ejecutar el comando.

## Solución paso a paso


1. Crear el archivo del Pod (`nginx-pod.yaml`):

```yaml
apiVersion: v1
kind: Pod
metadata:
   name: nginx-pod
   labels:
      app: nginx
spec:
   containers:
   - name: nginx
     image: nginx:latest
     ports:
     - containerPort: 80
```

2. Aplicar el manifiesto:

```bash
kubectl apply -f nginx-pod.yaml
```

3. Verificar estado:

```bash
kubectl get pods
```

Asegúrate de que `nginx-pod` esté en estado `Running`.

4. Obtener logs (opcional):

```bash
kubectl logs nginx-pod
```

[↑ Volver al Índice](./Home)
