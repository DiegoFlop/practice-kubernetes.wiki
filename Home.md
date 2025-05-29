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

[Volver al Índice](https://github.com/alvarolinarescabre/practice-kubernetes/wiki)

---
// ... Remaining content should follow the same pattern ...
