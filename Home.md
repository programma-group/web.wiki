# Home

Esta va a ser la wiki de desarrollo de programma. 

## Git flow

Usaremos git flow para el repositorio. Aquí pueden ver una introducción https://danielkummer.github.io/git-flow-cheatsheet/

Para instalar git flow,recomiendo ver este enlace http://aprendegit.com/instalacion-de-git-flow/

Luego de instalar, pullear el repositorio en caso de que no se haya hecho y hacer `git flow init`, recomiendo dar ENTER y dejar las configuraciones por defecto.

Trabajaremos con dos branches `master` y `develop`. `master` se utilizará para tener versiones de producción del sitio, mientras que `develop` tendrá la versión de desarrollo del sitio (Léase, versión beta)

### Comandos comunes en git flow

* `git flow feature start [nombre del feature]`, crea un feature a partir del branch `develop`.
* `git flow feature finish [nombre del feature]`, termina un feature y se hace merge del trabajo en el branch `develop` 
* `git flow release start [nombre del release] ` esto se usa para crear un nuevo release. A partir de estos releases se hace merge automáticamente a master. Se pueden hacer aquí cambios de última hora que serán mezclados en develop y master.
* `git flow release finish [nombre del release] ` esto se usa para terminar un nuevo release. 

#### Recursos adicionales sobre git flow

* Introducción a git flow https://www.youtube.com/watch?v=xgo60yhetZk