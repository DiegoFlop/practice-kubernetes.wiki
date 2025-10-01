# Práctica 19: Usar un repositorio de charts remoto

**Nivel:** Intermedio

## Problema

Quieres instalar Redis desde Bitnami sin clonar nada.

## Solución paso a paso

1. Agregar repo:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

2. Buscar chart:

```bash
helm search repo bitnami/redis
```

3. Instalar Redis:

```bash
helm install redis bitnami/redis
```

[↑ Volver al Índice](./Home)
