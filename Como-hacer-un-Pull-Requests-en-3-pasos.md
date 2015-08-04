Para seguir este procedimento necesitarás disponerde un fork clonado en nuestra pc. Si aún no lo tienes primero ve a [[Como hacer un Pull Requests? Avanzado]]

Actualizamos el remote upstream

    $ git fetch upstream

Generamos un nuevo branch para la modificacion ([branch mod]) desde upstream/[branch origen] 

    $ git checkout -b [branch mod] upstream/[branch origen]


Hacemos un commit, por ejemplo:

    $ git commit -am 'FIX partner onchange'

Subimos este nuevo branch

    $ git push origin [branch mod]
