# Práctica No. 2

1. Haga un Deployment de la siguiente manera:
* Seis Pod de **nginx** en su última versión
* Llamelo **"webserver-deploy"**
* Con **livenessprobe y readinessprobe a /**
* Limitando a **500m** CPU y **256Mi** Memory cada uno

2. Cambie la versión a la **imagen 1.19** y revise que se haya aplicado los cambios.

3. Ahora haga Rollout a la **imagen anterior** y revise el cambio.

4. Elimine el Deployment.