# Práctica 17: Upgrade y rollback de un release

**Nivel:** Intermedio

## Problema

Has actualizado la imagen y quieres poder revertir.

## Solución paso a paso

1. Upgrade:

```bash
helm upgrade myapp-release ./myapp --set image.tag=v1.1.0
```

2. Historial:

```bash
helm history myapp-release
```

3. Rollback (por ejemplo, a revisión 1):

```bash
helm rollback myapp-release 1
```

4. Verificar estado:

```bash
helm status myapp-release
```

[↑ Volver al Índice](./Home)
