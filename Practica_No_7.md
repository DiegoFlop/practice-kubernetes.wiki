# Práctica No. 7

1. Agregar el repo de **bitnami** a **Helm**:
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
```

2. Por medio de **Helm** instale un **WordPress** con el título personalizado con su nombre:

```bash
helm install my-wordpress bitnami/wordpress --set wordpressUsername=admin --set wordpressPassword=Abc123*** --set wordpressBlogName=<su-nombre>
```

3. Revise el **WordPress**.

4. Extraiga los valores del **WordPress** y guárdalos en un fichero llamado: **values.yaml**.

5. Desinstalé el **WordPress**.

6. Vuélvelo a instalar utilizando esta vez el fichero **values.yaml** anteriormente creado, pero con un **mínimo 6 replicas**.

7. Vuelva a comprobar la implementación.

8. Haga un **RollBack** de la primera versión del histórico y compruebe los cambios.

9. Desinstale el **Wordpress**.

10. Generé las plantillas de **Kubernetes** del **Wordpress** usando **Helm** con las configuraciones anteriores, para ello utilice el fichero de **values.yaml** anteriormente generado en el paso **No. 4**.

11. Ahora implemente el **WordPress** basado en las plantillas generadas en el paso anterior.

12. Revise nuevamente.

13. Elimine todo.