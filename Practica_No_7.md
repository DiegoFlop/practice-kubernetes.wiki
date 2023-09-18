# Práctica No. 7

1. Agregar el repo de **bitnami** a **Helm**:
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

2. Por medio de **Helm** instale un **WordPress** con el **Ingress** habilitado.

3. Revise el **WordPress**.

4. Extraiga los valores del **WordPress** y guárdalos en un fichero llamado: **values.yaml**.

5. Desinstalé el **WordPress**.

6. Vuélvelo a instalar utilizando esta vez el fichero **values.yaml** anteriormente creado, pero con un **mínimo 6 replicas**.

7. Vuelva a comprobar la implementación.

8. Vuelva a implementar haciendo **RollBack** de la primera versión del histórico y compruebe los cambios.

9. Elimine todo.