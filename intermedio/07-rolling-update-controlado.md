# Práctica 7: Rolling Update Controlado

**Nivel:** Intermedio

## Problema

Quieres controlar cuántos Pods se actualizan simultáneamente y asegurar la disponibilidad durante una actualización.

## Solución paso a paso

1. Configurar la estrategia en el Deployment:

```yaml
spec:
   strategy:
      type: RollingUpdate
      rollingUpdate:
      maxUnavailable: 1
      maxSurge: 2
```

2. Aplicar los cambios:

```bash
kubectl apply -f nginx-deployment.yaml
```

3. Realizar la actualización de la imagen:

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.22
```

4. Monitorear el progreso del rollout:

```bash
kubectl rollout status deployment/nginx-deployment
```

[↑ Volver al Índice](./Home)
