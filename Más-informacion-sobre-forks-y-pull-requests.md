### Sobre mantener sincronizado nuestro fork con el repositorio origen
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

### Sobre como hacer las modificaciones pull requests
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