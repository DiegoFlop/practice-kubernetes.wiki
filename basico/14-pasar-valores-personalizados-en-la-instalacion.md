# Práctica 14: Pasar valores personalizados en la instalación

**Nivel:** Básico

## Problema

Quieres cambiar parámetros (por ejemplo, número de réplicas) sin editar el `values.yaml` original.

## Solución paso a paso

1. Instalar con override:

```bash
helm install myapp-release ./myapp --set replicaCount=5
```

2. Verificar réplicas:

```bash
kubectl get deployment myapp-release-myapp
```

[↑ Volver al Índice](./Home)
