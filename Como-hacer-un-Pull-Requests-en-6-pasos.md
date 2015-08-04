Para seguir este procedimento necesitarás disponerde un fork clonado en nuestra pc y con el upstream configurado. Si aún no lo tienes primero ve a [[Como hacer un Pull Requests? Avanzado]]

1. Actualizamos el remote upstream: `$ git fetch upstream`
2. Generamos un nuevo branch para la modificacion ([branch mod]) desde upstream/[branch origen]: `$ git checkout -b [branch mod] upstream/[branch origen]`
3. Hacemos las modificaciones del código
4. Hacemos un commit, por ejemplo: `$ git commit -am 'FIX partner onchange'`
5. Subimos este nuevo branch: `$ git push origin [branch mod]`
6. Desde la web de github creamos el PR
