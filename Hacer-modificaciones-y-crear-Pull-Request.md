>Un Pull Request es una solicitud para mezclar código que hemos modificado con el código principal

1. Actualizamos el remote upstream para tener el último código: `$ git fetch upstream`
2. Generamos un nuevo branch para la modificacion ([branch mod]) desde upstream/[branch origen]: `$ git checkout -b [branch mod] upstream/[branch origen]`
3. Hacemos las modificaciones del código
4. Hacemos un commit, por ejemplo: `$ git commit -am 'FIX partner onchange'`
5. Subimos este nuevo branch: `$ git push origin [branch mod]`
6. Desde la web de github creamos el PR
