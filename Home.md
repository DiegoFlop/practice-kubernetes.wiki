# Prácticas de Kubernetes y Helm

## (Niveles Básico e Intermedio)

Bienvenido a la colección de 20 prácticas, divididas en dos bloques:

- **Prácticas 1-10:** Kubernetes
- **Prácticas 11-20:** Uso de Helm

Cada práctica incluye un **Problema**, una **Solución paso a paso**.

**NOTA**: Las prácticas se pueden hacer en [Minikube](https://minikube.sigs.k8s.io/docs/start/?arch=%2Flinux%2Fx86-64%2Fstable%2Fbinary+download) o bien en [Killercoda](https://killercoda.com/), pero en este último las prácticas de **Ingress** se debe usar **NodePort** y además en **Killercoda** la opción de **Traffic Port** ubicada en el menú de la hamburguesa al lado del contador, arriba a la derecha.

---

## Índice

1. [Desplegar un Pod Nginx](./basico/01-desplegar-un-pod-nginx)
2. [Exponer el Pod con un Service ClusterIP](./basico/02-exponer-el-pod-con-un-service-clusterip)
3. [Crear un Deployment con réplicas](./basico/03-crear-un-deployment-con-replicas)
4. [ConfigMap para configuración externa](./basico/04-configmap-para-configuracion-externa)
5. [Secret para credenciales](./basico/05-secret-para-credenciales)
6. [Autoescalado Horizontal de Pods (HPA)](./intermedio/06-autoescalado-horizontal-de-pods-hpa)
7. [Rolling Update Controlado](./intermedio/07-rolling-update-controlado)
8. [Rolling Back de un Deployment](./intermedio/08-rolling-back-de-un-deployment)
9. [Uso de Ingress para Exponer Servicios en Minikube](./intermedio/09-uso-de-ingress-para-exponer-servicios-en-minikube)
10. [Configurar PersistentVolume y PersistentVolumeClaim](./intermedio/10-configurar-persistentvolume-y-persistentvolumeclaim)
11. [Instalar y verificar la CLI de Helm](./basico/11-instalar-y-verificar-la-cli-de-helm)
12. [Crear el esqueleto de un chart](./basico/12-crear-el-esqueleto-de-un-chart)
13. [Instalar un chart local](./basico/13-instalar-un-chart-local)
14. [Pasar valores personalizados en la instalación](./basico/14-pasar-valores-personalizados-en-la-instalacion)
15. [Usar un archivo de valores separado](./basico/15-usar-un-archivo-de-valores-separado)
16. [Añadir dependencias en Chart.yaml](./intermedio/16-añadir-dependencias-en-chartyaml)
17. [Upgrade y rollback de un release](./intermedio/17-upgrade-y-rollback-de-un-release)
18. [Lint y test de tu chart](./intermedio/18-lint-y-test-de-tu-chart)
19. [Usar un repositorio de charts remoto](./intermedio/19-usar-un-repositorio-de-charts-remoto)
20. [Desplegar un chart en Minikube con Ingress de Helm](./intermedio/20-desplegar-un-chart-en-minikube-con-ingress-de-helm)
21. [Creación de un Usuario y Grupo en Kubernetes](./intermedio/21-extra-creacion-de-un-usuario-y-grupo-en-kubernetes)
22. [Instalación Reloader Operator](./intermedio/22-instalacion-reloader-operator)
23. [Affinity rules](./intermedio/23-reglas-de-afinidad)
