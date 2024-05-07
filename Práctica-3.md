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
3. Primero debemos tener instalados los siguientes paquetes:
   * npm i express
   * npm i colors
   * npm i socket.io
4. Después, en el terminal (por ejemplo, en Visual Studio Code) escribimos en la línea de comandos: *node server.js*. Tenga en cuenta que para ello debe haberse descargado los ficheros de mi práctica correspondiente!
5. Abrir el navegador (por ejemplo, Firefox).
6. En la url, introducir: *localhost:9090*.
7. Nos aparecerá un mensaje para introducir tu nickname (apodo).
8. Una vez introducido nuestro nickname, nos aparecerá la página del chat.
9. En ella encontraremos una barra donde podremos escribir los mensajes que deseemos enviar.
10. Un display o recuadro donde nos aparecen los mensajes que enviemos o envíen el resto de usuarios, así como los mensajes de Bienvenida, mensajes avisando que otro usuario se ha conectado al chat o mensajes de desconexión de otros usuarios.
11. También tendremos a la izquierda una zona donde nos aparecerán los usuarios conectados, incluyendonos a nosotros mismos.
12. En la barra donde escribimos los mensajes podemos introducir el comando: */help* que nos mostrará el total de comandos disponibles, que podemos utilizar. Estos no serán mensajes visibles para el resto de usuarios. 


En caso de que nosotros mismo queramos probar la interación de varios usuarios sin necesidad de que se conecte ningún otro al chat, podemos:
1. Abrir otra ventana en el navegador.
2. En la url introducir de nuevo: *localhost:9090*.
3. Introducir el apodo que se nos pide.
4. Utilizar el chat en vivo, de esta forma podremos abrir tantas ventanas como se quiera y mandar mensajes, para poder probar dicha interacción.


# MEJORAS
Como mejoras para esta práctica:
* He añadido el mensaje de: *Nickname está escribiendo...* para cuando un usuario empiece a escribir y que desaparecerá cuando dicha acción deje de ocurrir, ya sea porque ha enviado el mensaje o lo ha borrado.
* Incluir sonidos cuando se mandan mensajes.
* Permitir que el usuario tenga nicknames.
* He añadido estilo a la página con css.
* Mostrar los usuarios que hay disponibles o en línea.
* He añadido barras en los display de usuarios en línea y de los mensajes, para poder subir y bajar cuando se hayan intercambiado muchos mensajes. A partir de 6 usuarios nos aparecerá la barra deslizadora en los usuarios en línea. Podemos apreciarlo en la imagen que se encuentra a continuación:

![](https://github.com/lauriushn/LTAW-Practicas/blob/main/P3/captura-ejemplo-chat.png)

# AUTOR
Laura Hernández Niella

# LICENCIAS

![](https://github.com/lauriushn/LTAW-Practicas/blob/main/P0/attribution-share-alike-creative-commons-license.png?raw=true)
