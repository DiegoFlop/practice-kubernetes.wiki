
## Práctica Extra: Instalar Operador [reloader](https://github.com/stakater/Reloader)

**Nivel:** Intermedio

### Problema

Queremos automatizar el reinicio de los pods si un confimap o un secreto es actualizado para que el contenido de los mismos sea recargado en los pods.

### Solución paso a paso


1. Añadimos el repositorio e instalamos el operador reloader.

```bash
$ helm repo add stakater https://stakater.github.io/stakater-charts
helm repo update
helm upgrade --namespace reloader --install \
  --create-namespace reloader stakater/reloader \
  --version=2.2.2 \
  --set reloader.reloadStrategy=annotations \
  --wait
"stakater" already exists with the same configuration, skipping
Hang tight while we grab the latest from your chart repositories...
...Successfully got an update from the "stakater" chart repository
Update Complete. ⎈Happy Helming!⎈
Release "reloader" does not exist. Installing it now.
NAME: reloader
LAST DEPLOYED: Thu Sep  4 20:06:13 2025
NAMESPACE: reloader
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
- For a `Deployment` called `foo` have a `ConfigMap` called `foo-configmap`. Then add this annotation to main metadata of your `Deployment`
  configmap.reloader.stakater.com/reload: "foo-configmap"

- For a `Deployment` called `foo` have a `Secret` called `foo-secret`. Then add this annotation to main metadata of your `Deployment`
  secret.reloader.stakater.com/reload: "foo-secret"

- After successful installation, your pods will get rolling updates when a change in data of configmap or secret will happen.
```

2. Comprobamos que el operador se ha desplegado correctamente
```bash
$ kubectl get po -n reloader
NAME                                 READY   STATUS    RESTARTS   AGE
reloader-reloader-86959bcbd5-xj42g   1/1     Running   0          42s
```


3. Creamos un ConfigMap que cargaremos posteriormente en un deployment

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-index
data:
  index.html: |
    <html>
      <head><title>Demo</title></head>
      <body style="background-color: lightblue;">
        <h1>Hello from Nginx ConfigMap!</h1>
        <p>Color: Light Blue</p>
      </body>
    </html>
EOF
```

4. Creamos el depoyment donde montamos el configmap anterior y añadimos las anotaciones del operador

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  annotations:
    reloader.stakater.com/auto: "true" # anotacion usada por el operador
spec:
  replicas: 1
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
          image: nginx:alpine
          volumeMounts:
            - name: html-volume
              mountPath: /usr/share/nginx/html
              readOnly: true
      volumes:
        - name: html-volume
          configMap: # montaje del CM
            name: nginx-index
EOF
```

5. Creamos un service de tipo Nodeport para poder comprobar la web generada

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: nginx
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: NodePort
EOF
```

6. Obtenemos el puerto asignado al nodeport para poder comprobar la web de NGINX

```bash
$ k get svc
NAME         TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.96.0.1      <none>        443/TCP        16d
nginx        NodePort    10.98.75.206   <none>        80:31483/TCP   12m
```

7. Accedemos al puerto 31487 en este caso para comprobar la web, En este momento la web debería tener un fondo azul claro

8. Modificamos el Configmap anterior por este otro (solo cambiamos el color de fondo)

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-index
data:
  index.html: |
    <html>
      <head><title>Demo</title></head>
      <body style="background-color: lightcoral;">
        <h1>Hello from Nginx ConfigMap!</h1>
        <p>Color: Light Blue</p>
      </body>
    </html>
EOF
```

9. Si todo esta correcto el POD de NGINX debería reiniciarse automaticamente y aplicar los nuevos cambios introducidos en el CM cambiando el color de fondo de la web por un color coral claro.

Este es un ejemplo simple de lo que pueden permitir y facilitar el trabajo el uso de operadores.
Hay muchos tipos de operadores, para distintos usos, desde este que es sencillo ya que solo se encarga de reiniciar deployments en caso de que algún ConfigMap o Secret cambie, hasta otros que pueden crear clusters completos de BBDD, monitorización, Backups, etc ....

[↑ Volver al Índice](./Home)
