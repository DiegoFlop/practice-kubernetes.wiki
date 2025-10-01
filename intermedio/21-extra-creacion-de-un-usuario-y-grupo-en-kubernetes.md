# Práctica Extra: Creación de un Usuario y Grupo en Kubernetes

**Nivel:** Intermedio

## Problema

Quieres crear un usuario y grupo en Kubernetes y asignar permisos.

## Solución paso a paso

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

**Configurar el Acceso del Usuario**

Extraer el certificado firmado:

```bash
kubectl get csr dev-user-csr -o jsonpath='{.status.certificate}' | base64 -d > dev-user.crt
```

Ahora tenemos dev-user.key (clave privada) y dev-user.crt (certificado público firmado).

7. Configurar **kubeconfig** para **dev-user**:

```bash
# Añadir las credenciales del nuevo usuario
kubectl config set-credentials dev-user --client-certificate=dev-user.crt --client-key=dev-user.key --embed-certs=true

# Crear un nuevo contexto que usa este usuario y un namespace específico
kubectl config set-context dev-user-context --cluster=$(kubectl config current-context | cut -d@ -f2) --namespace=default --user=dev-user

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
subjects:
- kind: Group
   name: developers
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

10.  Volver a Probar:

```bash
# Como dev-user...
kubectl config use-context dev-user-context

kubectl get pods

kubectl get deployments
```

[↑ Volver al Índice](./Home)
