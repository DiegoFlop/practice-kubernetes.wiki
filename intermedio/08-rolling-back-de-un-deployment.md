# Práctica 8: Rolling Back de un Deployment

**Nivel:** Intermedio

## Problema

La última actualización generó errores; necesitas volver a la versión anterior del Deployment.

## Solución paso a paso

1. Consultar el historial de revisiones:

```bash
kubectl rollout history deployment/nginx-deployment
```

2. Hacer rollback a la revisión previa:

```bash
kubectl rollout undo deployment/nginx-deployment
```

3. (Opcional) Especificar una revisión concreta:

```bash
kubectl rollout undo deployment/nginx-deployment --to-revision=2
```

4. Verificar el estado final:

```bash
kubectl rollout status deployment/nginx-deployment
```

[↑ Volver al Índice](./Home)
