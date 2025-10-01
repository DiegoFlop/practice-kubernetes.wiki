
## Práctica Extra: Aplicar reglas de afinidad y anti-afinidad

**Nivel:** Intermedio

### Problema

Queremos desplegar pods en un tipo de nodos específico

### Solución paso a paso

Para aplicar reglas de afinidad necesitamos añadir el bloque correspondiente en los deployments o statefulsets, podemos aplicar reglas de afinidad de varios tipos:
- Que el pod se ejecute en un grupo de nodos específicos
- Que el pod se ejecute en un nodo específico
- Que el pod se ejecute en el mismo nodo que otro pod
- Que el pod e ejecute en otro nodo distinto a otro pod X (Por ejemplo para Alta disponibilidad)

En este ejemplo haremos que el deployment se ejecute en el nodo master en lugar del nodo worker

## Afinidad con grupo de nodos

1. Desplegamos el siguiente deployment añadiendo el bloque de afinidad

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-on-control-plane
  labels:
    app: nginx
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
    # Bloque de afinidad
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: node-role.kubernetes.io/control-plane
                    operator: Exists
    # Fin del bloque de afinidad
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
EOF
```

2. Desplegamos el servicio

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
EOF
```

## Afinidad a un nodo específico

1. Desplegamos el siguiente deployment añadiendo el bloque de afinidad

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-on-nodename
  labels:
    app: nginx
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
      # Bloque de afinidad
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: kubernetes.io/hostname
                    operator: In
                    values:
                      - controlplane
      # Fin del bloque de afinidad
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
EOF
```

2. Desplegamos el servicio

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
EOF
```

## Anti-afinidad entre pods

1. Desplegamos el siguiente deployment añadiendo el bloque de afinidad

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-antiaffinity
  labels:
    app: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      # Bloque de antiafinidad
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: app
                    operator: In
                    values:
                      - nginx
              topologyKey: "kubernetes.io/hostname"
      # Fin de bloque de antiafinidad
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
EOF
```

2. Desplegamos el servicio

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
EOF
```

[↑ Volver al Índice](./Home)
