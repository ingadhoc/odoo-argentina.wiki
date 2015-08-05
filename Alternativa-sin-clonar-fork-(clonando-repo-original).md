Otra alternativa es no clonar el fork, trabajaremos con el clon del repo original.

1. Si no existe, hacemos un fork del repo original a nuestro usuario u organización
2. Agregamos a nuestro clon del repo original el remote de nuestro clon, sería `git remote add [nombre_remote] [url]`. Por ej. `git remote add adhoc-dev git@github.com:adhoc-dev/odoo-infrastructure.git`
3. Hacemos pull y checkouts como de costumbre `git checkout -b [nombre branch]`. Por ej `git checkout -b 8.0_sample_fix`
4. Al querer hacer un push lo más probable es que nos encontremos con un error (por no tener permisos de escritura en el repo original), por eso hacemos `git push [nombre_remote] [nombre branch]`. Por ejemplo `git push adhoc-dev 8.0_sample_fix`