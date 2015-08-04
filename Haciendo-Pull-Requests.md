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
Basicamente haremos lo siguiente:

1. Crearemos y clonamos un fork en nuestro usuario o una organización
2. Mantenemos sincronizado nuestro fork con el repositorio origen
3. Hacemos las modificaciones pertinentes (commit and push)
4. Proponemos un pull request

### Crearemos y clonamos un fork
Documentación de referencia https://guides.github.com/activities/forking y [Doc oficial de github](https://help.github.com/articles/fork-a-repo/)
Desde la web de github, crearemos un fork en un usuario u organización (en nuestro caso en "adhoc-dev").

Clonar fork localmente. Por ej:

    $ git clone git@github.com:adhoc-dev/odoo.git

Luego configuramos para actualizar nuestro fork desde repo original. Para eso, vamos al repo original y copiamos la URL de clonado.
Agregamos dicha url como upstream con:

    $ git remote add upstream [URL]

Para chequear hacemos

    $ git remote -v


### Mantenemos sincronizado nuestro fork con el repositorio origen
Podemos ver documentación ofical en https://help.github.com/articles/syncing-a-fork/

#### Alternativa 1
Traemos información de origen

    $ git fetch upstream

Nos situamos en nuestro branch que queremos sincronizar ([branch destino])

    $ git checkout [branch destino]

Hacemos un merge o un rebase desde el [branch origen] upstram correspondiente, tipicamente de igual nombre

    $ git merge upstream/[branch origen]

o

    $ git rebase upstream/[branch origen]

#### Alternativa 2
Nos situamos en nuestro branch que queremos sincronizar ([branch destino])

    $ git checkout [branch destino]

Hacemos un pull (fetch and merge) directamente desde el upstream y el branch origen

    $ git pull upstream [branch origen]

#### Alternativa 3
En un solo paso hacemos el pull desde upstream y branch origen a un branch destino (solo funciona si estamos haciendo un fast-forward)[fuente](http://stackoverflow.com/questions/3216360/merge-update-and-pull-git-branches-without-using-checkouts)

    $ git fetch upstream [branch origen]:[branch destino]

### Hacemos las modificaciones pertinentes
#### Alternativa 1
Actualizamos con cualquiera de los pasos anteriores.
Hacemos las modificaciones de código.
Nos situamos en el branch desde el cual queremos hacer un arreglo, por ejemplo:

    $ git checkout 8.0

Creamos y nos situamos en un branch para la modificación. Por ej:

    $ git checkout -b 8.0.fix1

Hacemos un commit, por ejemplo:

    $ git commit -am 'FIX partner onchange'

Subimos este nuevo branch

    $ git push origin 8.0.fix1

#### Alternativa 2
Actualizamos el remote upstream

    $ git fetch upstream

Generamos un nuevo branch para la modificacion ([branch mod]) desde upstream/[branch origen] 

    $ git checkout -b [branch mod] upstream/[branch origen]


Hacemos un commit, por ejemplo:

    $ git commit -am 'FIX partner onchange'

Subimos este nuevo branch

    $ git push origin [branch mod]

### Proponemos un pull request
Entramos al branch subido y creamos el pull request en cuestión