## Creando y configurando nuestro fork
Crearemos un fork en un usuario u organización (en nuestro caso en "adhoc-dev"). Ver:
* [Doc Sensilla](https://guides.github.com/activities/forking/)
o
* [Doc oficial de github](https://help.github.com/articles/fork-a-repo/)

### En resumen sería
Clonar fork localmente. Por ej:

    $ git clone git@github.com:adhoc-dev/odoo.git

Y luego configuramos para actualizar nuestro fork desde repo original con:
Vamos al repo original y copiamos la URL de clonado
Agregamos dicha url como upstream con:

    $ git remote add upstream [URL]

Para chequear hacemos

    $ git remote -v


## Sincronizar fork con repo origen
Podemos ver documentación ofical en https://help.github.com/articles/syncing-a-fork/

Traemos información de origen

    $ git fetch upstream

Nos situamos en nuestro branch que queremos sincronizar

    $ git checkout [nombre branch]

Hacemos un merge o un rebase desde el branch upstram correspondiente, tipicamente de igual nombre

    $ git merge upstream/[nombre branch]

o

    $ git rebase upstream/[nombre branch]

Hacemos merge 
## Realizar un pull request (PR)
Lo ideal es actualizar nuestro fork desde el origen al inicio de la modificación y al final de la misma [[Sincronizar fork con repo origen]]

Creamos un branch de ser necesario

    $ git checkout -b [nombre branch]

Hacemos un commit, por ejemplo

    $ git commit -a

Hacemos un push

    $ git push

o si aún no hemos subido el branch hacemos:

    $ git push origin [nombre branch]

Entramos a nuestro for en github y creamos el pull request en cuestión

