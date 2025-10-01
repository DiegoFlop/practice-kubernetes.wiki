# Práctica 15: Usar un archivo de valores separado

**Nivel:** Básico

## Problema

Necesitas mantener configuraciones separadas para staging y producción.

## Solución paso a paso

1. Crear `values-staging.yaml`:

```yaml
replicaCount: 2
image:
   tag: staging
```

2. Instalar usando el archivo:

```bash
helm install staging-release ./myapp -f values-staging.yaml
```

3. Revisar valores:

```bash
helm get values staging-release
```

[↑ Volver al Índice](./Home)
