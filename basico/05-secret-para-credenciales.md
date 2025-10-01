# Práctica 5: Secret para credenciales

**Nivel:** Básico

## Problema

Tu aplicación necesita credenciales (usuario/contraseña) para conectarse a una base de datos sin exponerlas en texto claro.

## Solución paso a paso

1. Crear el Secret con las credenciales:

```bash
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password=S3cr3t
```

2. Montar las variables de entorno en el Deployment:

```yaml
spec:
  template:
    spec:
      containers:
      - name: app
        image: your-app-image
        env:
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: username
        - name: DB_PASS
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: password
```

3. Aplicar el Deployment actualizado:

```bash
kubectl apply -f your-deployment.yaml
```

4. Verificar las variables dentro del Pod:

```bash
kubectl exec -it <pod> -- printenv DB_USER DB_PASS
```

[↑ Volver al Índice](./Home)
