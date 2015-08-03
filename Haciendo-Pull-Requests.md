## Guidelines
1. Make sure you target the right branch
2. Keep your changes minimal, and strictly related to your issue (make other PRs if needed)
3. Match the style of the surrounding code, in terms of whitespace, wrapping, etc.
4. There are restrictions on the kind of [changes allowed in stable series](#what-does-stable-mean)
5. Explain **why** you are doing a change, not **what** (should be understandable from the diff)
6. TODO (not yet implemented) Do not use Pull Requests to update translations, this is done using an external system (See our [GitHub Transition](https://github.com/odoo/odoo/wiki/GitHub-Transition#translations) page for details) 
7. Minimal commits! Rebase and squash your changes whenever you modify your PR and before submitting
8. No conflicts! Rebase off the target branch just before submitting
9. Check on your PR that all tests are green

## Pasos
1. Crearemos y clonamos un fork en nuestro usuario o una organización
2. Hacemos las modificaciones pertinentes (commit and push)
3. Proponemos un pull request

## Creando y configurando un fork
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

