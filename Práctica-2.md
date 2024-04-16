![](https://github.com/lauriushn/LTAW-Practicas/blob/main/P0/server.png)
# ÍNDICE
info

# DOCUMENTACIÓN TÉCNICA
## Servidor Web
Para la realización de nuestro servidor web, hemos utilizado nodejs. Nuestro servidor es "tienda.js". Sirve para gestionar mi tienda online, utilizando el protocolo HTTP. Recibe solicitudes de nuestro clientes y proporciona las respuestas necesarias, sirviendo recursos HTML, CSS, imágenes, etc.

Nuestro servidor escucha en el puerto 9090, maneja las solicitudes de los recursos y proporciona respuestas según las solicitudes recibidas, además de una página de error ("error.html").

En cuanto a la estructura de nuestro servidor web:
   1. Importamos los módulos necesarios (url, http y fs).
   2. Declaramos constantes como el puerto, página principal ("*index.html*"), página de error, etc.
   3. Creamos el servidor.
   4. Trata de leer un recurso, en caso de que se disponga de ese recurso, se enviara dicho fichero o archivo al cliente, de lo contrario se enviará la página de error.
   5. Ponemos a escuchar el servidor en nuestro puerto (9090).


# MANUAL DE USUARIO
info

# MEJORAS
Como mejoras para esta práctica:
   * He añadio javascript al botón del carrito (para que al pulsarlo cambie de color y se mueva).
   * He añadido un botón para cerrar sesión.
   * He añadido que para el login pida también contraseña.
   * He añadido en tienda.json la contraseña de cada usuario.
   * He añadido estilo ("css") al formulario del login.
   * He añadido en el login un botón con el icono de un ojo para mostrar/ocultar la contraseña (con su javascript correspondiente).
   * He añadido un botón para eliminar el contenido del carrito.

# AUTOR
Laura Hernández Niella

# LICENCIAS

![](https://github.com/lauriushn/LTAW-Practicas/blob/main/P0/attribution-share-alike-creative-commons-license.png?raw=true)
