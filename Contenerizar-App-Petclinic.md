Para poder contenerizar la aplicación hay unos requisitos previos, debes tener instalado docker desktop, puedes descargarlo aquí: 
[Descargar Docker](`https://www.docker.com/products/docker-desktop/`), luego debes de crear una cuenta y una vez descargada la aplicación ingresar con esa cuenta.

Para descargar el contenedor debes ir al apartado general del repositorio [Click aquí para ir al apartado inicial](https://github.com/Jeronimo1520/hello-webapp-230824114908), luego, al lado derecho en el apartado que dice packages, e ingresar en petclinic-ghcr.
![image](https://github.com/Jeronimo1520/hello-webapp-230824114908/assets/81493031/09cc1466-0dd7-4e2f-9ccd-aa0642b60214)

Una vez allí podrás ver en tu pantalla un comando de docker: `docker pull ghcr.io/jeronimo1520/petclinic-ghcr:numero_de_version`, luego debes abrir una Terminal, puedes hacerlo con `Windows + r`, te aparecerá una pantalla al lado inferior izquierda, das click en Ok y se te abrirá la terminal. Copia y pega el comando de docker allí, lo que esto hará será traer a tu entorno local de Docker la imagen de la aplicación de petclinic con el nombre `ghcr.io/jeronimo1520/petclinic-ghcr:numero_de_version`.

En el apartado Images del Docker Desktop lo podrás visualizar:

![image](https://github.com/Jeronimo1520/hello-webapp-230824114908/assets/81493031/42782fae-0d18-4714-8602-81194eefa33f)

Para ejecutar el contenedor da click en el boton Play en el apartado Actions de la imagen de petclinic anteriormente mostrada, te aparecerá un modal con la opción de Optional Setings, da click allí y en el campo de Host port ingresa 8080:

![image](https://github.com/Jeronimo1520/hello-webapp-230824114908/assets/81493031/eb6444fc-d3e5-4ffa-8e4d-e919d5d43310)

Luego da click en Run, esto correra un contenedor de la imagen de Petclinic, espera unos minutos hasta que se termine de ejecutar el Building de la aplicación, el cual podrás ver cuando deje de aparece contenido en Logs, luego ingresa a [Localhost:8080](http://localhost:8080/) y  podras ver la app de Petclinic.

## ¿ Cómo funciona ?

Github container Registry es un servicio que permite a los desarrolladores y equipos almacenar y administrar imágenes de contenedores. En este caso usamos este servicio de Github para poder almacenar la imagen de petclinic. Esta imagen se crea y se actualiza con un pipeline(workflow), cada vez que exista un nuevo cambio(push) en la rama Maven del proyecto. [Pipeline](https://github.com/Jeronimo1520/hello-webapp-230824114908/blob/maven/.github/workflows/publish-ghcr.yaml) . Este pipeline usa las credenciales de un usuario de Github para crear en su apartado Packages la imagen de la app y usa el archivo [Dockerfile](https://github.com/Jeronimo1520/hello-webapp-230824114908/blob/maven/Dockerfile) y los respectivos comandos para crear, actualizar la imagen y hacer push de la imagen al container registry. En Packages accedemos al container registry y podemos acceder al comando para traer la imagen localmente con docker pull. Cabe recalcar que todo este proceso se realizó en la rama Maven.
