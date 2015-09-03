**IMPORTANTE:** Para poder sincronizar las traducciones se requiere permiso para hacer commits en los repositorios de github correspondientes

* Descargar proyecto [maintainer-tools](https://github.com/OCA/maintainer-tools) de la OCA y seguir sus pasos de instalación. (por ahora falta el paso `pip install -r requirements.txt`)
* Hacer login de github con `oca-github-login USERNAME` (en nuestro caso `oca-github-login adhoc-transbot`).
  * NOTA: probablemente nos de error luego de introducir la contrasena porque el toquen ya es existente, debemos editar el archivo "oca.cfg" y completar con token para github "54ff3a647e124f629ae6bda1aea021971018215b"
* Editamos el archivo oca.cfg con `subl oca.cfg`, completando con nuestro **usuario, contraseña y organización** (adhoc) de transifex (en sección transifex).
* Sincronizar traducciones:
  * Sincronizar un solo proyecto o una lista de proyectos (separando con ,) `oca-tx-pull -t ingadhoc --p ingadhoc-odoo-infrastructure-8-0`
  * Sincronizar todos los proyectos a los cuales el usuario tiene acceso `oca-tx-pull -t ingadhoc`