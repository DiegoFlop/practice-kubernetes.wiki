### Práctica No. 11 - Kubernetes

En esta práctica se muestra cómo empaquetar una aplicación web en una imagen de contenedor de Docker y ejecutar esa imagen en un clúster de Google Kubernetes Engine (GKE).

1. Lo primero que haremos es abrir el Cloud Shell para trabajar desde allí, recordar que está ubicado en la barra a la derecha.

2. Ahora descarga el código fuente de hello-app y el Dockerfile mediante la ejecución de los siguientes comandos:

`git clone https://github.com/GoogleCloudPlatform/kubernetes-engine-samples`

`cd kubernetes-engine-samples/hello-app`

3. Configura la variable de entorno PROJECT_ID como el ID de tu proyecto de Google Cloud (project-id). La variable PROJECT_ID asocia la imagen de contenedor con el Container Registry de tu proyecto.

`export PROJECT_ID=project-id`

4. Confirma que la variable de entorno **PROJECT_ID** tenga el valor correcto:

`echo $PROJECT_ID`

5. Compila y etiqueta la imagen de Docker para hello-app:

`docker build -t gcr.io/${PROJECT_ID}/hello-app:v1 .`

6. Con este comando, se le indica a Docker que compile la imagen mediante el **Dockerfile** en el directorio actual y que la etiquete con un nombre, como **gcr.io/my-project/hello-app:v1**.

El prefijo **gcr.io** se refiere a Container Registry, donde se aloja la imagen. Ejecutar este comando no subirá la imagen.

7. Ejecuta el comando docker images a fin de verificar que la compilación se realizó de forma correcta:
 
`docker images`

8. Prueba tu imagen de contenedor mediante el motor de Docker local:

`docker run --rm -p 8080:8080 gcr.io/${PROJECT_ID}/hello-app:v1`

9. Abre una pestaña de Cloud Shell y ejecuta el siguiente comando para verificar que el contenedor funcione y responda a las solicitudes con “Hello, World!”:
 
`curl http://localhost:8080`

10. Habilita la API de Container Registry para el proyecto de Google Cloud en el que trabajas:

`gcloud services enable containerregistry.googleapis.com`


11. Configura la herramienta de línea de comandos de Docker para que se autentique en Container Registry:
 
`gcloud auth configure-docker`


12. Envía la imagen de Docker que acabas de compilar a Container Registry:
 
`docker push gcr.io/${PROJECT_ID}/hello-app:v1`

13. Ahora que la imagen de Docker está almacenada en Container Registry, crea un clúster de GKE para ejecutar hello-app.
 
_Un clúster de GKE consiste en un grupo de instancias de VM de Compute Engine que ejecutan Kubernetes, el sistema de organización de clústeres de código abierto que se usa en GKE._

12. Establece la opción de tu ID del proyecto para la herramienta de gcloud:


`gcloud config set project $PROJECT_ID`


13. Configuramos la zona a **europe-west1-b**:


`gcloud config set compute/zone europe-west1-b`


14. Crea un clúster llamado hello-cluster:


`gcloud container clusters create hello-cluster`


15. Una vez que se complete el comando, ejecuta el siguiente comando para ver las tres instancias de VM de trabajador del clúster:

`gcloud compute instances list`


16. Crea una implementación de Kubernetes para la imagen de Docker de hello-app:

`kubectl create deployment hello-app --image=gcr.io/${PROJECT_ID}/hello-app:v1`


17. Establece en 3 el número del modelo de referencia de las réplicas de la implementación:

`kubectl scale deployment hello-app --replicas=3`


18. Crea un recurso HorizontalPodAutoscaler para la implementación:

`kubectl autoscale deployment hello-app --cpu-percent=80 --min=1 --max=5`


19. Para ver los Pods creados, ejecuta el siguiente comando:

`kubectl get pods`


20. Usa el comando kubectl expose a fin de generar un servicio de Kubernetes para la implementación de hello-app:


`kubectl expose deployment hello-app --name=hello-app-service --type=LoadBalancer --port 80 --target-port 8080`


Aquí, la marca **--port** especifica el número de puerto configurado en el balanceador de cargas y la marca **--target-port** especifica el número de puerto en el que escucha el contenedor de hello-app.


21. Ejecuta el siguiente comando con el fin de obtener los detalles del servicio para hello-app-service:

`kubectl get service`

22. Copia la dirección **EXTERNAL_IP** en el portapapeles.

23. Regresa a Cloud Shell, donde clonaste el código fuente de hello-app y el Dockerfile. Actualiza la función hello() en el archivo main.go para informar la versión nueva 2.0.0..
 
24. Compila y etiqueta una nueva imagen de Docker de hello-app:

`docker build -t gcr.io/${PROJECT_ID}/hello-app:v2 .`


25. Envía la imagen a Container Registry:

`docker push gcr.io/${PROJECT_ID}/hello-app:v2`


26. Aplica una actualización progresiva a la implementación existente con una actualización de imagen:

`kubectl set image deployment/hello-app hello-app=gcr.io/${PROJECT_ID}/hello-app:v2`


27. Mira cómo finalizan los Pods en ejecución que ejecutan la imagen v1 y cómo inician los Pods nuevos que ejecutan la imagen v2:

`watch -n 1 kubectl get pods`


28. En una pestaña diferente, vuelve a navegar a la IP externa hello-app-service. Ahora deberías ver la Version configurada como 2.0.0..


### Borra el Service

29. De este modo, se desasigna el balanceador de cargas de Cloud creado para él:

`kubectl delete service hello-app-service`


### Borra el clúster

30. De este modo, se borran los recursos que conforman el clúster, como las instancias de procesamiento, los discos y los recursos de red:

`gcloud container clusters delete hello-cluster`


### Borra tus imágenes de contenedor

31. Esto borra las imágenes de Docker que enviaste a Container Registry:

`gcloud container images delete gcr.io/${PROJECT_ID}/hello-app:v1  --force-delete-tags --quiet`

`gcloud container images delete gcr.io/${PROJECT_ID}/hello-app:v2  --force-delete-tags --quiet`
