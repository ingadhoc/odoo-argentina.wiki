Documentación de referencia https://guides.github.com/activities/forking y [Doc oficial de github](https://help.github.com/articles/fork-a-repo/)

Basicamente lo que haremos es una copia del repositorio original en una organización en nuestro usuario (fork). Luego descargremos una copia del mismo en nuestra pc (clon) y configuraremos la posibilidad de actualizarlo desde un remote (el repositorio original) que llamaremos "upstream".

Desde la web de github, crearemos un fork en un usuario u organización (en nuestro caso en "adhoc-dev").

Clonar fork localmente. Por ej:

    $ git clone git@github.com:adhoc-dev/odoo.git

Luego configuramos para actualizar nuestro fork desde repo original. Para eso, vamos al repo original y copiamos la URL de clonado.
Agregamos dicha url como upstream con:

    $ git remote add upstream [URL]

Para chequear hacemos

    $ git remote -v

Deberíamos ver algo como:

    origin	git@github.com:adhoc-dev/odoo-public-administration.git (fetch)
    origin	git@github.com:adhoc-dev/odoo-public-administration.git (push)
    upstream	git@github.com:ingadhoc/odoo-public-administration.git (fetch)
    upstream	git@github.com:ingadhoc/odoo-public-administration.git (push)
