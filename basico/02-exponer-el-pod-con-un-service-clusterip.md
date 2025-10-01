# Práctica 2: Exponer el Pod con un Service ClusterIP

**Nivel:** Básico

## Problema

El Pod Nginx está corriendo, pero no es accesible desde dentro del clúster. Necesitas un Service de tipo ClusterIP.

## Solución paso a paso

1. Crear el Service (`nginx-service.yaml`):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

2. Aplicar el Service:

```bash
kubectl apply -f nginx-service.yaml
```

3. Probar la conexión interna:

```bash
kubectl run -it --rm busybox --image=busybox -- /bin/sh
```

Dentro del pod:

```bash
wget -qO- http://nginx-service
```

[↑ Volver al Índice](./Home)
