# Práctica 20: Desplegar un chart en Minikube con Ingress de Helm

**Nivel:** Intermedio

## Problema

Quieres exponer tu chart con Ingress en Minikube.

## Solución paso a paso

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

[↑ Volver al Índice](./Home)
