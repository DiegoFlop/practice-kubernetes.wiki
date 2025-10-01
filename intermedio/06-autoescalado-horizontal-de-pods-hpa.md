# Práctica 6: Autoescalado Horizontal de Pods (HPA)

**Nivel:** Intermedio

## Problema

El Deployment `nginx-deployment` debe escalar automáticamente basado en el uso de CPU.

## Solución paso a paso

1. Verificar que Metrics Server esté instalado:

```bash
kubectl get deployment metrics-server -n kube-system
```

2. Crear el HPA:

```bash
kubectl autoscale deployment nginx-deployment --cpu-percent=50 --min=2 --max=5
```

3. Verificar el estado del HPA:

```bash
kubectl get hpa
```

4. Probar escalado generando carga de CPU:

```bash
kubectl run -it loadgen --image=busybox -- /bin/sh
```

Dentro del pod:

```bash
while true; do md5sum /dev/zero; done
```

[↑ Volver al Índice](./Home)
