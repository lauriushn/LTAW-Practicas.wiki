![](https://github.com/lauriushn/LTAW-Practicas/blob/main/P0/server.png)
# ÍNDICE
* [Documentación técnica](#documentación-técnica)
   * [Servidor Web](#servidor-web)
   * [Front-End](#front-end)
* [Manual de usuario](#manual-de-usuario)
* [Mejoras](#mejoras)
* [Autor](#autor)
* [Licencias](#licencias)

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

## Front-End
Hemos creado para nuestro Navegador web, una tienda de zapatillas deportivas, llamada Sneaker Heaven, utilizada en la práctica 1. Se corresponde al archivo denominado "index.html". Nuestra página cuenta de un fichero externo "index.css" que es el que aporta estilo a nuestra página principal de la tienda.

En nuestra página principal tenemos las opciones , mediante botones, de Iniciar y Cerrar Sesión (con su formulario a rellenar) y los Botones de Ver y Eliminar el carrito. Por otro lado, podemos hacer búsquedas de los productos. Dentro de nuestra tienda online podemos elegir entre distintos productos, cada uno con su página correspondiente (p.ej: "producto1.html", "producto1.css" y "producto1.js").

Si accedemos a la página de cada producto, veremos que tenemos disponibles distintos modelos (colores) además de una descripción del producto, disponibilidad de tallas y el precio correspondiente, el botón de añadir al carrito (con el icono de un carrito) y además la opción de volver a la página principal.

# MANUAL DE USUARIO
Los pasos a seguir para poder conectarse a nuestra tienda online y poder navegar por ella son:
   1. Asegurarse de tener nodejs instalado en tu pc.
   2. En caso de no tenerlo instalado, [Instalar Nodejs](https://nodejs.org/es/download).
   3. Abrir el terminal (por ejemplo, en Visual Studio Code) y escribir en la línea de comandos: *node tienda.js*. Tenga en cuenta que para ello debe haberse descargado los ficheros de la práctica correspondiente.
   4. Abrir el navegador (por ejemplo, Firefox).
   5. En la url, introducir: *localhost:9090*.
   6. Ahora ya estaremos dentro de la tienda, donde podremos ver 3 productos:
      * Nike Shox
      * Adidas SuperStar.
      * Puma 180.
   7. Pulsando el botón *Iniciar Sesion* nos enviará a una página para rellenar el formulario de Inicio de Sesion. Este le rellenaremos de la siguiente forma:
      * Nombre de Usuario: *marthius*
      * Contraseña: *marta*
   8. Si pulsamos el botón del ojo, podremos Mostrar u Ocultar la contraseña.
   9. Si todo se ha introducido correctamente, al darle al Botón Iniciar Sesión, nos aparecerá un mensaje de Bienvenida con un enlace de regreso a nuestra tienda. En caso de haber introducido algo erróneamente, nos aparecerá un mensaje de error, con la opción de volver al formulario.
   10. En la página del formulario, tenemos también un botón para volver a la Página Principal de nuestra tienda.
   11. Si hemos iniciado sesión correctamente, al regresar a la página principal veremos que encima de los botones de Iniciar Sesión y Cerrar Sesión nos aparecerá un mensaje también de Bienvenida (Pulsando el Botón de Cerrar Sesión, saldríamos de la cuenta).
   12. Ahora estamos listos para realizar compras.
   13. Si pulsamos sobre la imagen de alguno de los productos, nos derivará a la página de dicho producto.
   14. Dentro de la página específica de un producto, tendremos varios modelos, tallas, una descripción, precio, un botón para añadir el producto a nuestro carrito y por último, un botón para regresar a la página principal.
   15. Si pulsamos en añadir al carrito (el botón con el icono de un carrito), nos aparecerá un mensaje de que el producto ha sido añadido.
   16. Si regresamos a la página principal, si pulsamos el botón de Ver carrito, nos aparecerá un mensaje con los productos que tenemos añadidos (ten en cuenta que por defecto el usuario que se le indicaba tiene las Puma-180 agregadas).
   17. Si pulsamos el Botón Eliminar carrito, se eliminarán todos los productos que había en el carrito.
   18. Nuestra página también cuenta con una barra de búsquedas, debajo del título de la página, en ella si por ejemplo buscamos alguno de los productos disponibles en la tienda, abajo de la barra aparecerán los resultados. Si pinchamos sobre el resultado, nos llevará directamente a la página correspondiente del prodcuto.

* Faltaría por implementar la función de realizar la compra!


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
