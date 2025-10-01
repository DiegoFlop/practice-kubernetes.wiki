# Práctica 16: Añadir dependencias en Chart.yaml

**Nivel:** Intermedio

## Problema

Tu aplicación depende de Redis como subchart.

## Solución paso a paso

1. Editar `Chart.yaml`:

```yaml
dependencies:
- name: redis
   version: 17.0.7
   repository: https://charts.bitnami.com/bitnami
```

2. Actualizar dependencias:

```bash
helm dependency update ./myapp
```

3. Verificar `charts/redis-*.tgz`.

[↑ Volver al Índice](./Home)
