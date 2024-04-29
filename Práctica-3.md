![](https://github.com/lauriushn/LTAW-Practicas/blob/main/P0/server.png)
# ÍNDICE
* [Documentación técnica](#documentación-técnica)
   * [Servidor Web](#servidor-web)
   * [Cliente](#cliente)
   * [Front-End](#front-end)
* [Manual de usuario](#manual-de-usuario)
* [Mejoras](#mejoras)
* [Autor](#autor)
* [Licencias](#licencias)


# DOCUMENTACIÓN TÉCNICA
## Servidor Web
Para la realización de nuestro servidor web, hemos utilizado nodejs. Nuestro servidor es "*server.js*" que escucha en el puerto 9090, al igual que en el resto de las prácticas. Sirve para gestionar nuestro **Chat en vivo** online, utilizando el protocolo HTTP. Recibe las solicitudes de nuestros clientes y proporciona las respuestas necesarias, sirviendonos de los recursos HTML, CSS, imágenes, etc.

Si el recurso solicitado por el cliente es erróneo, es decir, no se encuentra disponible, nos mostrará una página de error.

En cuanto a la estructura del servidor web:
1. Importamos los módulos necesarios (http, socket.io, express, path y colors).
2. Declaramos las constantes necesarias, como es por ejemplo el puerto.
3. Creamos el servidor.
4. Ponemos a escuchar el servidor en el puerto 9090.

Nuestro servidor dará la bienvenida al usuario una vez que entre al chat además de mostrarle el participante que se haya icorporado después de su llegada. Por otro lado, cuando un usuario se desconecte del chat también informará al resto de usuarios.

## Cliente
Para esta práctica hemos introducido el fichero "*client.js*", donde se obtienen los elementos de la interfaz, como es el nombre de usuario, los mensajes que manda, etc. 

## Front-End
Hemos creado nuestro Navegador Web, "*index.html*", un **chat en vivo** online. En primer lugar nos obligará a **introducir un Nickname** y después se nos mostrará la página con nuestro chat en vivo. Aquí podremos chatear con el resto de usuarios conectados.

Consta de:
* Un display donde podremos ver los usuarios que hay en línea.
* Un display donde se mostrarán los mensajes.
* Una barra donde podremos escribir los mensajes que deseemos enviar.


# MANUAL DE USUARIO
1. Asegurarse de tener nodejs instalado en tu pc.
2. En caso de no tenerlo instalado, [Instalar Nodejs](https://nodejs.org/en/download).
3. Abrir el terminal (por ejemplo, en Visual Studio Code) y escribir en la línea de comandos: *node server.js*.
4. Abrir el navegador (por ejemplo, Firefox).
5. En la url, introducir: *localhost:9090*.
6. 


# MEJORAS

A partir de 6 usuarios en línea nos aparece la barra deslizadora para ver a todos los participantes.


# AUTOR
Laura Hernández Niella

# LICENCIAS

![](https://github.com/lauriushn/LTAW-Practicas/blob/main/P0/attribution-share-alike-creative-commons-license.png?raw=true)
