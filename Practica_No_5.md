# Práctica No. 5

1. Crear un **Secret** llamado **credentials** que contenga un **user y password**.

2. Crear un **ConfigMap** llamado **config** que contenga las siguientes variables de entorno:

```bash
DB_HOST=192.168.1.111
DB_PORT=5432
DB_NAME=school
```

2. Crear un pod llamado **pod-webserver** que monte el anterior **Secret** como fichero en **/etc/** y que creé las variables de entorno del anterior **ConfigMap**, utilice una imagen **nginx**.

3. Compruebe resultados.

4. Eliminé recursos.