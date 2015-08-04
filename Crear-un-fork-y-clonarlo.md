Documentación de referencia https://guides.github.com/activities/forking y [Doc oficial de github](https://help.github.com/articles/fork-a-repo/)

Desde la web de github, crearemos un fork en un usuario u organización (en nuestro caso en "adhoc-dev").

Clonar fork localmente. Por ej:

    $ git clone git@github.com:adhoc-dev/odoo.git

Luego configuramos para actualizar nuestro fork desde repo original. Para eso, vamos al repo original y copiamos la URL de clonado.
Agregamos dicha url como upstream con:

    $ git remote add upstream [URL]

Para chequear hacemos

    $ git remote -v
