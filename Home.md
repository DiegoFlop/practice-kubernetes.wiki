He preparado el documento completo con las 20 prácticas en formato Markdown para GitHub Wiki. Puedes desplegarlo aquí, y descargar el archivo al final:

<details>
<summary><strong>Mostrar contenido completo (haz clic)</strong></summary>

````markdown
# Prácticas de Kubernetes y Helm (Niveles Básico e Intermedio)

Bienvenido a la colección de 20 prácticas, divididas en dos bloques:

- **Prácticas 1–10:** Kubernetes puro  
- **Prácticas 11–20:** Uso de Helm  

Cada práctica incluye un **Problema**, una **Solución paso a paso** y un enlace para volver al índice.

---

## Índice

1. [Desplegar un Pod Nginx](#práctica-1-desplegar-un-pod-nginx)  
2. [Exponer el Pod con un Service ClusterIP](#práctica-2-exponer-el-pod-con-un-service-clusterip)  
3. [Crear un Deployment con réplicas](#práctica-3-crear-un-deployment-con-réplicas)  
4. [ConfigMap para configuración externa](#práctica-4-configmap-para-configuración-externa)  
5. [Secret para credenciales](#práctica-5-secret-para-credenciales)  
6. [Autoescalado Horizontal de Pods (HPA)](#práctica-6-autoescalado-horizontal-de-pods-hpa)  
7. [Rolling Update Controlado](#práctica-7-rolling-update-controlado)  
8. [Rolling Back de un Deployment](#práctica-8-rolling-back-de-un-deployment)  
9. [Uso de Ingress para Exponer Servicios en Minikube](#práctica-9-uso-de-ingress-para-exponer-servicios-en-minikube)  
10. [Configurar PersistentVolume y PersistentVolumeClaim](#práctica-10-configurar-persistentvolume-y-persistentvolumeclaim)  
11. [Instalar y verificar la CLI de Helm](#práctica-11-instalar-y-verificar-la-cli-de-helm)  
12. [Crear el esqueleto de un chart](#práctica-12-crear-el-esqueleto-de-un-chart)  
13. [Instalar un chart local](#práctica-13-instalar-un-chart-local)  
14. [Pasar valores personalizados en la instalación](#práctica-14-pasar-valores-personalizados-en-la-instalación)  
15. [Usar un archivo de valores separado](#práctica-15-usar-un-archivo-de-valores-separado)  
16. [Añadir dependencias en Chart.yaml](#práctica-16-añadir-dependencias-en-chartyaml)  
17. [Upgrade y rollback de un release](#práctica-17-upgrade-y-rollback-de-un-release)  
18. [Lint y test de tu chart](#práctica-18-lint-y-test-de-tu-chart)  
19. [Usar un repositorio de charts remoto](#práctica-19-usar-un-repositorio-de-charts-remoto)  
20. [Desplegar un chart en Minikube con Ingress de Helm](#práctica-20-desplegar-un-chart-en-minikube-con-ingress-de-helm)  

---

## Práctica 1: Desplegar un Pod Nginx  
**Nivel:** Básico  

### Problema  
Quieres levantar un contenedor Nginx en tu clúster de Kubernetes para servir una página estática, pero no sabes cómo crear el manifiesto ni ejecutar el comando.

### Solución paso a paso  
1. Crear el archivo del Pod (`nginx-pod.yaml`):  
   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: nginx-pod
     labels:
       app: nginx
   spec:
     containers:
     - name: nginx
       image: nginx:latest
       ports:
       - containerPort: 80
````

2. Aplicar el manifiesto:

   ```bash
   kubectl apply -f nginx-pod.yaml
   ```
3. Verificar estado:

   ```bash
   kubectl get pods
   ```

   Asegúrate de que `nginx-pod` esté en estado `Running`.
4. Obtener logs (opcional):

   ```bash
   kubectl logs nginx-pod
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 2: Exponer el Pod con un Service ClusterIP

**Nivel:** Básico

### Problema

El Pod Nginx está corriendo, pero no es accesible desde dentro del clúster. Necesitas un Service de tipo ClusterIP.

### Solución paso a paso

1. Crear el Service (`nginx-service.yaml`):

   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: nginx-service
   spec:
     selector:
       app: nginx
     ports:
     - protocol: TCP
       port: 80
       targetPort: 80
   ```
2. Aplicar el Service:

   ```bash
   kubectl apply -f nginx-service.yaml
   ```
3. Probar la conexión interna:

   ```bash
   kubectl run -it --rm busybox --image=busybox -- /bin/sh
   wget -qO- http://nginx-service
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 3: Crear un Deployment con réplicas

**Nivel:** Básico

### Problema

Necesitas alta disponibilidad para tu aplicación Nginx, con 3 réplicas y actualizaciones automáticas.

### Solución paso a paso

1. Crear el Deployment (`nginx-deployment.yaml`):

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: nginx-deployment
   spec:
     replicas: 3
     selector:
       matchLabels:
         app: nginx
     template:
       metadata:
         labels:
           app: nginx
       spec:
         containers:
         - name: nginx
           image: nginx:latest
           ports:
           - containerPort: 80
   ```
2. Aplicar el Deployment:

   ```bash
   kubectl apply -f nginx-deployment.yaml
   ```
3. Verificar réplicas:

   ```bash
   kubectl get deployment nginx-deployment
   kubectl get pods -l app=nginx
   ```
4. Actualizar la imagen:

   ```bash
   kubectl set image deployment/nginx-deployment nginx=nginx:1.21
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 4: ConfigMap para configuración externa

**Nivel:** Básico

### Problema

Quieres separar la configuración del contenedor, montando un archivo `app.conf` sin rebuild de la imagen.

### Solución paso a paso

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

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 5: Secret para credenciales

**Nivel:** Básico

### Problema

Tu aplicación necesita credenciales (usuario/contraseña) para conectarse a una base de datos sin exponerlas en texto claro.

### Solución paso a paso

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

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 6: Autoescalado Horizontal de Pods (HPA)

**Nivel:** Intermedio

### Problema

El Deployment `nginx-deployment` debe escalar automáticamente basado en el uso de CPU.

### Solución paso a paso

1. Verificar que Metrics Server esté instalado:

   ```bash
   kubectl get deployment metrics-server -n kube-system
   ```
2. Crear el HPA:

   ```bash
   kubectl autoscale deployment nginx-deployment \
     --cpu-percent=50 --min=2 --max=5
   ```
3. Verificar el estado del HPA:

   ```bash
   kubectl get hpa
   ```
4. Probar escalado generando carga de CPU:

   ```bash
   kubectl run -it loadgen --image=busybox -- /bin/sh
   # Dentro del Pod:
   while true; do md5sum /dev/zero; done
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 7: Rolling Update Controlado

**Nivel:** Intermedio

### Problema

Quieres controlar cuántos Pods se actualizan simultáneamente y asegurar la disponibilidad durante una actualización.

### Solución paso a paso

1. Configurar la estrategia en el Deployment:

   ```yaml
   spec:
     strategy:
       type: RollingUpdate
       rollingUpdate:
         maxUnavailable: 1
         maxSurge: 2
   ```
2. Aplicar los cambios:

   ```bash
   kubectl apply -f nginx-deployment.yaml
   ```
3. Realizar la actualización de la imagen:

   ```bash
   kubectl set image deployment/nginx-deployment nginx=nginx:1.22
   ```
4. Monitorear el progreso del rollout:

   ```bash
   kubectl rollout status deployment/nginx-deployment
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 8: Rolling Back de un Deployment

**Nivel:** Intermedio

### Problema

La última actualización generó errores; necesitas volver a la versión anterior del Deployment.

### Solución paso a paso

1. Consultar el historial de revisiones:

   ```bash
   kubectl rollout history deployment/nginx-deployment
   ```
2. Hacer rollback a la revisión previa:

   ```bash
   kubectl rollout undo deployment/nginx-deployment
   ```
3. (Opcional) Especificar una revisión concreta:

   ```bash
   kubectl rollout undo deployment/nginx-deployment --to-revision=2
   ```
4. Verificar el estado final:

   ```bash
   kubectl rollout status deployment/nginx-deployment
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 9: Uso de Ingress para Exponer Servicios en Minikube

**Nivel:** Intermedio

> **Nota importante:** en Minikube debes habilitar el Ingress Controller integrado y usar la IP de Minikube para resolver tu host local.

### Problema

Tienes varios servicios (frontend y backend) en tu clúster de Minikube y deseas un único punto de entrada HTTP con rutas basadas en la URL.

### Solución paso a paso

1. Habilitar el addon de Ingress en Minikube:

   ```bash
   minikube addons enable ingress
   ```
2. Verificar que el Ingress Controller esté corriendo:

   ```bash
   kubectl get pods -n kube-system -l app.kubernetes.io/name=ingress-nginx
   ```
3. Definir el recurso Ingress (`app-ingress.yaml`):

   ```yaml
   apiVersion: networking.k8s.io/v1
   kind: Ingress
   metadata:
     name: app-ingress
     annotations:
       nginx.ingress.kubernetes.io/rewrite-target: /
   spec:
     rules:
     - host: ejemplo.minikube
       http:
         paths:
         - path: /frontend
           pathType: Prefix
           backend:
             service:
               name: frontend-service
               port:
                 number: 80
         - path: /api
           pathType: Prefix
           backend:
             service:
               name: backend-service
               port:
                 number: 80
   ```
4. Aplicar el Ingress:

   ```bash
   kubectl apply -f app-ingress.yaml
   ```
5. Obtener la IP de Minikube:

   ```bash
   minikube ip
   ```
6. Editar tu `/etc/hosts` local:

   ```bash
   echo "$(minikube ip) ejemplo.minikube" | sudo tee -a /etc/hosts
   ```
7. Probar rutas desde tu máquina:

   ```bash
   curl http://ejemplo.minikube/frontend
   curl http://ejemplo.minikube/api
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 10: Configurar PersistentVolume y PersistentVolumeClaim

**Nivel:** Intermedio

### Problema

Tu aplicación requiere almacenamiento persistente que sobreviva al ciclo de vida de los Pods.

### Solución paso a paso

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

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 11: Instalar y verificar la CLI de Helm

**Nivel:** Básico

### Problema

Quieres usar Helm para gestionar releases y charts, pero aún no tienes instalado el cliente en tu máquina. Sin la CLI de Helm, no podrás interactuar con repositories ni crear o actualizar tus deployments.

### Solución paso a paso

1. Descargar e instalar el binario de Helm:

   ```bash
   curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
   ```
2. Verificar la versión instalada:

   ```bash
   helm version
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 12: Crear el esqueleto de un chart

**Nivel:** Básico

### Problema

Necesitas comenzar un nuevo chart para tu aplicación, pero no conoces la estructura mínima de directorios y archivos.

### Solución paso a paso

1. Scaffold del chart con `helm create`:

   ```bash
   helm create myapp
   ```
2. Inspeccionar la estructura generada:

   ```bash
   tree myapp
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 13: Instalar un chart local

**Nivel:** Básico

### Problema

Tienes tu chart en `./myapp` y quieres desplegarlo en tu clúster Kubernetes.

### Solución paso a paso

1. Instalar el chart:

   ```bash
   helm install myapp-release ./myapp
   ```
2. Verificar el release:

   ```bash
   helm list
   kubectl get all -l app.kubernetes.io/instance=myapp-release
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 14: Pasar valores personalizados en la instalación

**Nivel:** Básico

### Problema

Quieres cambiar parámetros (por ejemplo, número de réplicas) sin editar el `values.yaml` original.

### Solución paso a paso

1. Instalar con override:

   ```bash
   helm install myapp-release ./myapp --set replicaCount=5
   ```
2. Verificar réplicas:

   ```bash
   kubectl get deployment myapp-release-myapp
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 15: Usar un archivo de valores separado

**Nivel:** Básico

### Problema

Necesitas mantener configuraciones separadas para staging y producción.

### Solución paso a paso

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

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 16: Añadir dependencias en Chart.yaml

**Nivel:** Intermedio

### Problema

Tu aplicación depende de Redis como subchart.

### Solución paso a paso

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

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 17: Upgrade y rollback de un release

**Nivel:** Intermedio

### Problema

Has actualizado la imagen y quieres poder revertir.

### Solución paso a paso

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

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 18: Lint y test de tu chart

**Nivel:** Intermedio

### Problema

Necesitas validar tu chart antes de publicar.

### Solución paso a paso

1. Lint:

   ```bash
   helm lint ./myapp
   ```
2. Test:

   ```bash
   helm test myapp-release
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 19: Usar un repositorio de charts remoto

**Nivel:** Intermedio

### Problema

Quieres instalar Redis desde Bitnami sin clonar nada.

### Solución paso a paso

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

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---

## Práctica 20: Desplegar un chart en Minikube con Ingress de Helm

**Nivel:** Intermedio

### Problema

Quieres exponer tu chart con Ingress en Minikube.

### Solución paso a paso

1. Habilitar Ingress en Minikube:

   ```bash
   minikube addons enable ingress
   ```
2. Instalar el chart con Ingress activado:

   ```bash
   helm install myapp-release ./myapp \
     --set ingress.enabled=true \
     --set ingress.hosts[0].host=ejemplo.minikube
   ```
3. Actualizar `/etc/hosts`:

   ```bash
   echo "$(minikube ip) ejemplo.minikube" | sudo tee -a /etc/hosts
   ```
4. Probar acceso:

   ```bash
   curl http://ejemplo.minikube/
   ```

[[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

```

</details>
