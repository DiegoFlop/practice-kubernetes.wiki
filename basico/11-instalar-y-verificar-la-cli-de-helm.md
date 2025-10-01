# Práctica 11: Instalar y verificar la CLI de Helm

**Nivel:** Básico

## Problema

Quieres usar Helm para gestionar releases y charts, pero aún no tienes instalado el cliente en tu máquina. Sin la CLI de Helm, no podrás interactuar con repositories ni crear o actualizar tus deployments.

## Solución paso a paso

1. Descargar e instalar el binario de Helm:

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

2. Verificar la versión instalada:

```bash
helm version
```

[↑ Volver al Índice](./Home)
