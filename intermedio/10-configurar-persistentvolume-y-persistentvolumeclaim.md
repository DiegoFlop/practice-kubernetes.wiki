# Práctica 10: Configurar PersistentVolume y PersistentVolumeClaim

**Nivel:** Intermedio

## Problema

Tu aplicación requiere almacenamiento persistente que sobreviva al ciclo de vida de los Pods.

## Solución paso a paso

1. Crear PersistentVolume (`pv.yaml`):

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-data
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  hostPath:
    path: /mnt/data
```

2. Crear PersistentVolumeClaim (`pvc.yaml`):

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-data
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

3. Aplicar PV y PVC:

```bash
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
```

4. Montar el volumen en el Deployment (`nginx-deployment.yaml`):

```yaml
spec:
  template:
    spec:
      volumes:
      - name: data-volume
        persistentVolumeClaim:
          claimName: pvc-data
      containers:
      - name: app
        image: your-app-image
        volumeMounts:
        - mountPath: /usr/share/data
          name: data-volume
```

5. Verificar el uso:

```bash
kubectl describe pvc pvc-data
kubectl exec -it <pod> -- df -h /usr/share/data
```

[↑ Volver al Índice](./Home)
