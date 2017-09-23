Por ahora, escrutunio-social es una aplicación web basada en Django, Postgresql y Python 3.6. 

##  Instalación de un entorno de desarrollo

(to do/copy&paste/link): guia detallada para la instalacion y puesta en marcha de un entorno de desarrollo

Existen dos posibilidades para crear el entorno de desarrollo: utilizando Docker (instala la base de datos de Postgres) o bien mediante virtualenv y utilizando el Postgres instalado en el sistema operativo.
 
### Instalación de entorno usando contenedor Docker

Para levantar el proyecto necesitamos contar con docker (https://docs.docker.com/engine/installation/) y docker-compose (https://docs.docker.com/compose/install/).

 - Instalar docker
 - clonar https://github.com/democraciaconcodigos/escrutinio-social/
 - entrar a la carpeta docker y ejecutar docker-compose up

Luego de la instalación la aplicación queda levantada para acceder mediante la dirección http://localhost:8000/
Ingresar a la misma con el usuario admin/admin 

##  Enviar PR

Git PRs

##  Guia de estilo

- flake8
- isort
- Excepción de ancho permitido: 99 caracteres. 
- usar f-strings


