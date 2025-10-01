# Práctica 13: Instalar un chart local

**Nivel:** Básico

## Problema

Tienes tu chart en `./myapp` y quieres desplegarlo en tu clúster Kubernetes.

## Solución paso a paso

1. Instalar el chart:

```bash
helm install myapp-release ./myapp
```

2. Verificar el release:

```bash
helm list
kubectl get all -l app.kubernetes.io/instance=myapp-release
```

[↑ Volver al Índice](./Home)
