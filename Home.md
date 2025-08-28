# Prácticas de Kubernetes y Helm 

## (Niveles Básico e Intermedio)

Bienvenido a la colección de 20 prácticas, divididas en dos bloques:

- **Prácticas 1–10:** Kubernetes  
- **Prácticas 11–20:** Uso de Helm  

Cada práctica incluye un **Problema**, una **Solución paso a paso**.

**NOTA**: Las prácticas se pueden hacer en [Minikube](https://minikube.sigs.k8s.io/docs/start/?arch=%2Flinux%2Fx86-64%2Fstable%2Fbinary+download) o bien en [Killercoda](https://killercoda.com/), pero en este último las prácticas de **Ingress** se debe usar **NodePort** y además en **Killercoda** la opción de **Traffic Port** ubicada en el menú de la hamburguesa al lado del contador, arriba a la derecha.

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
21. [Creación de un Usuario y Grupo en Kubernetes](#práctica-extra-creación-de-un-usuario-y-grupo-en-kubernetes) 

---

## Práctica 1: Desplegar un Pod Nginx  
**Nivel:** Básico  

### Problema  
Quieres levantar un contenedor Nginx en tu clúster de Kubernetes para servir una página estática, pero no sabes cómo crear el manifiesto ni ejecutar el comando.

### Solución paso a paso  

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 2: Exponer el Pod con un Service ClusterIP

**Nivel:** Básico

### Problema

El Pod Nginx está corriendo, pero no es accesible desde dentro del clúster. Necesitas un Service de tipo ClusterIP.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 3: Crear un Deployment con réplicas

**Nivel:** Básico

### Problema

Necesitas alta disponibilidad para tu aplicación Nginx, con 3 réplicas y actualizaciones automáticas.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 4: ConfigMap para configuración externa

**Nivel:** Básico

### Problema

Quieres separar la configuración del contenedor, montando un archivo `app.conf` sin rebuild de la imagen.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 5: Secret para credenciales

**Nivel:** Básico

### Problema

Tu aplicación necesita credenciales (usuario/contraseña) para conectarse a una base de datos sin exponerlas en texto claro.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 6: Autoescalado Horizontal de Pods (HPA)

**Nivel:** Intermedio

### Problema

El Deployment `nginx-deployment` debe escalar automáticamente basado en el uso de CPU.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 7: Rolling Update Controlado

**Nivel:** Intermedio

### Problema

Quieres controlar cuántos Pods se actualizan simultáneamente y asegurar la disponibilidad durante una actualización.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 8: Rolling Back de un Deployment

**Nivel:** Intermedio

### Problema

La última actualización generó errores; necesitas volver a la versión anterior del Deployment.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 9: Uso de Ingress para Exponer Servicios en Minikube

**Nivel:** Intermedio

> **Nota importante:** en Minikube debes habilitar el Ingress Controller integrado y usar la IP de Minikube para resolver tu host local.

### Problema

Tienes varios servicios (frontend y backend) en tu clúster de Minikube y deseas un único punto de entrada HTTP con rutas basadas en la URL.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 10: Configurar PersistentVolume y PersistentVolumeClaim

**Nivel:** Intermedio

### Problema

Tu aplicación requiere almacenamiento persistente que sobreviva al ciclo de vida de los Pods.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 11: Instalar y verificar la CLI de Helm

**Nivel:** Básico

### Problema

Quieres usar Helm para gestionar releases y charts, pero aún no tienes instalado el cliente en tu máquina. Sin la CLI de Helm, no podrás interactuar con repositories ni crear o actualizar tus deployments.

### Solución paso a paso

<details>

1. Descargar e instalar el binario de Helm:
   ```bash
   curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
   ```

2. Verificar la versión instalada:
   ```bash
   helm version
   ```

[↑ Volver al Índice](#índice)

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 13: Instalar un chart local

**Nivel:** Básico

### Problema

Tienes tu chart en `./myapp` y quieres desplegarlo en tu clúster Kubernetes.

### Solución paso a paso

<details>

1. Instalar el chart:
   ```bash
   helm install myapp-release ./myapp
   ```

2. Verificar el release:
   ```bash
   helm list
   kubectl get all -l app.kubernetes.io/instance=myapp-release
   ```

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 14: Pasar valores personalizados en la instalación

**Nivel:** Básico

### Problema

Quieres cambiar parámetros (por ejemplo, número de réplicas) sin editar el `values.yaml` original.

### Solución paso a paso

<details>

1. Instalar con override:
   ```bash
   helm install myapp-release ./myapp --set replicaCount=5
   ```

2. Verificar réplicas:
   ```bash
   kubectl get deployment myapp-release-myapp
   ```

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 15: Usar un archivo de valores separado

**Nivel:** Básico

### Problema

Necesitas mantener configuraciones separadas para staging y producción.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 16: Añadir dependencias en Chart.yaml

**Nivel:** Intermedio

### Problema

Tu aplicación depende de Redis como subchart.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 17: Upgrade y rollback de un release

**Nivel:** Intermedio

### Problema

Has actualizado la imagen y quieres poder revertir.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 18: Lint y test de tu chart

**Nivel:** Intermedio

### Problema

Necesitas validar tu chart antes de publicar.

### Solución paso a paso

<details>

1. Lint:
   ```bash
   helm lint ./myapp
   ```

2. Test:
   ```bash
   helm test myapp-release
   ```

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 19: Usar un repositorio de charts remoto

**Nivel:** Intermedio

### Problema

Quieres instalar Redis desde Bitnami sin clonar nada.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)

---

## Práctica 20: Desplegar un chart en Minikube con Ingress de Helm

**Nivel:** Intermedio

### Problema

Quieres exponer tu chart con Ingress en Minikube.

### Solución paso a paso

<details>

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

</details>

[↑ Volver al Índice](#índice)


---

## Práctica Extra: Creación de un Usuario y Grupo en Kubernetes 

**Nivel:** Intermedio

### Problema

Quieres crear un usuario y grupo en Kubernetes y asignar permisos.

### Solución paso a paso

<details>

Crear el **usuario dev-user** en el **grupo developers**

1. Generar la clave privada del usuario:

   ```bash
   openssl genrsa -out dev-user.key 2048
   ```

2. Crear el CSR:

   Aquí está la magia. Usamos el CN (Common Name) para el nombre de usuario y O (Organization) para el grupo.

   ```bash
   openssl req -new -key dev-user.key -out dev-user.csr -subj "/CN=dev-user/O=developers"
   ```
   > /CN=dev-user -> El username que verá Kubernetes.
   >
   > /O=developers -> El group al que pertenecerá.

3. Enviar y Aprobar el CSR:

   Crear el objeto CertificateSigningRequest en Kubernetes:
   
   - Necesitamos codificar el CSR en Base64 e insertarlo en un manifiesto YAML.

   ```bash
   cat <<EOF | kubectl apply -f -
   apiVersion: certificates.k8s.io/v1
   kind: CertificateSigningRequest
   metadata:
     name: dev-user-csr
   spec:
     request: $(cat dev-user.csr | base64 | tr -d '\n')
     signerName: kubernetes.io/kube-apiserver-client
     usages:
     - client auth
   EOF
   ```

4. Ver el estado del CSR (estará Pending):
   ```bash
   kubectl get csr
   ```

5. Aprobar el CSR (¡acción de administrador!):
   ```bash
   kubectl certificate approve dev-user-csr
   ```

   Ahora el estado pasará a **Approved**,**Issued**.

6. Obtener Certificado y Configurar:
   
   #Configurar el Acceso del Usuario#

   Extraer el certificado firmado:

   ```bash
   kubectl get csr dev-user-csr -o jsonpath='{.status.certificate}' | base64 --decode > dev-user.crt
   ```

   Ahora tenemos dev-user.key (clave privada) y dev-user.crt (certificado público firmado).

7. Configurar **kubeconfig** para **dev-user**:
   ```bash
   # Añadir las credenciales del nuevo usuario
   kubectl config set-credentials dev-user --client-certificate=dev-user.crt --client-key=dev-user.key --embed-certs=true

   # Crear un nuevo contexto que usa este usuario y un namespace específico
   kubectl config set-context dev-user-context --cluster=$(kubectl config current-context | cut -d/ -f2) --namespace=development --user=dev-user

   # El usuario puede ahora cambiar a su contexto
   kubectl config use-context dev-user-context
   ```

8. Probar el Acceso (y Fallar):
   
   ¿Qué puede hacer dev-user ahora?
   **¡Absolutamente nada!**

   Si el usuario intenta usar su nuevo contexto, obtendrá errores de permisos.
   ```bash
   # Cambia al nuevo contexto
   kubectl config use-context dev-user-context

   # Intenta listar pods...
   kubectl get pods

   # Salida esperada:
   # Error from server (Forbidden): pods is forbidden: User "dev-user" cannot list resource "pods" in API group "" in the namespace "development"
   ```

   **¿Por qué?**
   Porque solo hemos creado una identidad. No le hemos asignado ningún permiso. La política por defecto de Kubernetes es "denegar todo".

9. Dar permisos al **grupo developers**:

   Ahora conectamos todo con RBAC. Crearemos un Role y un RoleBinding para el grupo developers.

   **developer-role.yaml**

   ```yaml
   apiVersion: rbac.authorization.k8s.io/v1
   kind: Role
   metadata:
     namespace: development
     name: developer-access
   rules:
   - apiGroups: ["", "apps"]
     resources: ["pods", "deployments", "services"]
     verbs: ["get", "list", "watch"]
   - apiGroups: [""]
     resources: ["pods/log"]
     verbs: ["get", "list"]
   ```

   **developer-binding.yaml**

   ```yaml
   apiVersion: rbac.authorization.k8s.io/v1
   kind: RoleBinding
   metadata:
     name: developers-binding
     namespace: development
   subjects:
   - kind: Group
     name: developers # ¡Aquí está la conexión!
     apiGroup: rbac.authorization.k8s.io
   roleRef:
     kind: Role
     name: developer-access
     apiGroup: rbac.authorization.k8s.io
   ```

   Ahora lo aplicamos:
   
   ```bash
   # Como administrador...
   kubectl apply -f developer-role.yaml
   kubectl apply -f developer-binding.yaml
   ```

10. Volver a Probar:
   ```bash
   # Como dev-user...
   kubectl config use-context dev-user-context

   kubectl get pods
   # NAME                           READY   STATUS    RESTARTS   AGE
   # my-app-deployment-5f8b9...     1/1     Running   0          23h

   kubectl get deployments
   # NAME                READY   UP-TO-DATE   AVAILABLE   AGE
   # my-app-deployment   1/1     1            1           23h

   # Pero no puede borrar nada...
   kubectl delete deployment my-app-deployment
   # Error from server (Forbidden): ...
   ```

</details>

[↑ Volver al Índice](#índice)