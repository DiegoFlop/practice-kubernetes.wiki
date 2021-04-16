### Practica No.12 - Kubernetes Implementar Wordpress y Cloud SQL

En esta práctica se muestra cómo implementar Wordpress utilizando Cloud SQL en un clúster de Google Kubernetes Engine (GKE).

1. En Cloud Shell, configura la zona predeterminada para la herramienta de línea de comandos de gcloud:

`gcloud config set compute/zone europe-west3-a`

2. Configura la variable de entorno PROJECT_ID como el ID de tu proyecto de Google Cloud (project-id).

`export PROJECT_ID=<id-proyecto>`

3. Descarga los archivos de manifiesto de la app desde el repositorio de GitHub:

`git clone https://github.com/GoogleCloudPlatform/kubernetes-engine-samples`

4. Cambia al directorio con el archivo **wordpress-persistent-disks**:

`cd kubernetes-engine-samples/wordpress-persistent-disks`

5. Establece la variable de entorno WORKING_DIR:

`WORKING_DIR=$(pwd)`

6. En Cloud Shell, crea un clúster llamado persistent-disk-tutorial que tenga tres nodos:

`CLUSTER_NAME=cice-demo-wordpress`

`gcloud container clusters create $CLUSTER_NAME --num-nodes=3 --enable-autoupgrade --no-enable-basic-auth --no-issue-client-certificate --enable-ip-alias --metadata disable-legacy-endpoints=true`

7. En Cloud Shell, implementa el archivo de manifiesto:

`kubectl apply -f $WORKING_DIR/wordpress-volumeclaim.yaml`

8. Puede tardar hasta diez segundos en aprovisionar el PV con el respaldo de Persistent Disk y vincularlo a tu PVC. Puedes verificar el estado con el siguiente comando:

`kubectl get persistentvolumeclaim`

9. En Cloud Shell, crea una instancia llamada mysql-wordpress-instance:

`gcloud services enable sqladmin.googleapis.com`

`INSTANCE_NAME=mysql-wordpress-cice`

`gcloud sql instances create --region=europe-west3 $INSTANCE_NAME`

10. Agrega el nombre de la conexión de la instancia como una variable de entorno:

`export INSTANCE_CONNECTION_NAME=$(gcloud sql instances describe $INSTANCE_NAME --format='value(connectionName)')`

11. Crea un usuario de base de datos llamado wordpress y una contraseña para que WordPress se autentique en la instancia:

`CLOUD_SQL_PASSWORD=$(openssl rand -base64 18)`

`gcloud sql users create wordpress --host=% --instance $INSTANCE_NAME --password $CLOUD_SQL_PASSWORD`

**NOTA IMPORTANTE:** _Si cierras tu sesión de Cloud Shell, perderás la contraseña. Anótala porque la necesitarás más adelante en este instructivo._

12. Para permitir que tu app de WordPress acceda a la instancia de MySQL a través de un proxy de Cloud SQL, crea una cuenta de servicio:

`SA_NAME=cloudsql-proxy`

`gcloud iam service-accounts create $SA_NAME --display-name $SA_NAME`

13. Agrega la dirección de correo electrónico de la cuenta de servicio como una variable de entorno:

`SA_EMAIL=$(gcloud iam service-accounts list --filter=displayName:$SA_NAME --format='value(email)')`

14. Agrega la función **cloudsql.client** a tu cuenta de servicio:

`gcloud projects add-iam-policy-binding $PROJECT_ID --role roles/cloudsql.client --member serviceAccount:$SA_EMAIL`

15. Crea una clave para la cuenta de servicio:

`gcloud iam service-accounts keys create $WORKING_DIR/key.json --iam-account $SA_EMAIL`

**Este comando descarga una copia del archivo key.json.**

16. Crea un secreto de Kubernetes para las credenciales de MySQL:

`kubectl create secret generic cloudsql-db-credentials --from-literal username=wordpress --from-literal password=$CLOUD_SQL_PASSWORD`

17. Crea un secreto de Kubernetes para las credenciales de la cuenta de servicio:

`kubectl create secret generic cloudsql-instance-credentials --from-file $WORKING_DIR/key.json`

18. Para preparar el archivo de implementación, reemplaza la variable de entorno INSTANCE_CONNECTION_NAME:

`cat $WORKING_DIR/wordpress_cloudsql.yaml.template | envsubst > $WORKING_DIR/wordpress_cloudsql.yaml`

19. Implementa el archivo de manifiesto wordpress_cloudsql.yaml:

`kubectl create -f $WORKING_DIR/wordpress_cloudsql.yaml`

20. Creamos la base de datos para wordpress:

`kubectl exec $(kubectl get pods | grep -v NAME | awk '{print }') -- apt update`

`kubectl exec $(kubectl get pods | grep -v NAME | awk '{print }') -- apt -y install default-mysql-client`

`kubectl exec $(kubectl get pods | grep -v NAME | awk '{print }') -- mysql -u wordpress -p$(echo $CLOUD_SQL_PASSWORD) -h 127.0.0.1 -P 3306 -e "create database wordpress"`

21. Mira la implementación para ver el cambio de estado a running:

`kubectl get pod -l app=wordpress --watch`

22. Crea un Service de type:LoadBalancer:

`kubectl create -f $WORKING_DIR/wordpress-service.yaml`

23. Mira la implementación y espera a que el servicio tenga asignada una dirección IP externa:

`kubectl get svc -l app=wordpress --watch`

24. En el navegador, ve a la siguiente URL y reemplaza external-ip-address por la dirección EXTERNAL_IP del servicio que expone tu instancia de WordPress: `http://<external-ip-address>`

25. En la página Instalación de WordPress, selecciona un idioma y, luego, haz clic en Continuar.
Completa la página Información necesaria y, luego, haz clic en Instalar WordPress.
**Haz clic en Acceder.**

Ingresa el nombre de usuario y la contraseña que creaste anteriormente.

### Para la limpieza hacemos lo siguiente:

26. Borra el servicio:

`kubectl delete service wordpress`

Espera a que se borre el balanceador de cargas aprovisionado para el Service wordpress. 

27. Borra el deployment:

`kubectl delete deployment wordpress`

28. Borra el PVC para WordPress:

`kubectl delete pvc wordpress-volumeclaim`

Este comando también borra de manera automática el PV y el disco persistente.

29. Borra el clúster de GKE:

`gcloud container clusters delete $CLUSTER_NAME --region europe-west3-a`

30. Borra la instancia de Cloud SQL:

`gcloud sql instances delete $INSTANCE_NAME`

31. Quita la función de la cuenta de servicio:

`gcloud projects remove-iam-policy-binding $PROJECT_ID --role roles/cloudsql.client --member serviceAccount:$SA_EMAIL`

32. Borra la cuenta de servicio:

`gcloud iam service-accounts delete $SA_EMAIL`
