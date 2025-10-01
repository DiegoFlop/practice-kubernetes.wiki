# Práctica 4: ConfigMap para configuración externa

**Nivel:** Básico

## Problema

Quieres separar la configuración del contenedor, montando un archivo `app.conf` sin rebuild de la imagen.

## Solución paso a paso

1. Crear el archivo `app.conf` con este contenido:

   ```nginx
   server {
       listen       80;
       server_name  localhost;

       # Ruta de los archivos estáticos
       location / {
           root   /usr/share/nginx/html;
           index  index.html index.htm;
       }

       # Bloque para manejar errores
       error_page  500 502 503 504  /50x.html;
       location = /50x.html {
           root   /usr/share/nginx/html;
       }
   }
   ```

2. Crear el ConfigMap desde el archivo:

```bash
kubectl create configmap nginx-config --from-file=app.conf
```

3. Actualizar el Deployment para montar el ConfigMap (`nginx-deployment.yaml`):

```yaml
spec:
   template:
      spec:
      volumes:
      - name: config-volume
         configMap:
            name: nginx-config
      containers:
      - name: nginx
         image: nginx:latest
         ports:
         - containerPort: 80
         volumeMounts:
         - name: config-volume
            mountPath: /etc/nginx/conf.d
```

4. Aplicar cambios:

```bash
kubectl apply -f nginx-deployment.yaml
```

5. Verificar montaje y contenido:

```bash
kubectl exec -it <nginx-pod> -- ls /etc/nginx/conf.d
kubectl exec -it <nginx-pod> -- cat /etc/nginx/conf.d/app.conf
```

[↑ Volver al Índice](./Home)
