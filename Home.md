# Prácticas de Kubernetes y Helm (Niveles Básico e Intermedio)

Bienvenido a la colección de 20 prácticas, divididas en dos bloques:

* **Prácticas 1–10:** Kubernetes puro
* **Prácticas 11–20:** Uso de Helm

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
   ```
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

[[Volver al Índice](https://chatgpt.com/c/683874e1-c508-800c-a802-5d31195a1bde#%C3%ADndice)](#índice)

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

[[Volver al Índice](https://chatgpt.com/c/683874e1-c508-800c-a802-5d31195a1bde#%C3%ADndice)](#índice)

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

[[Volver al Índice](https://chatgpt.com/c/683874e1-c508-800c-a802-5d31195a1bde#%C3%ADndice)](#índice)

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

[[Volver al Índice](https://chatgpt.com/c/683874e1-c508-800c-a802-5d31195a1bde#%C3%ADndice)](#índice)