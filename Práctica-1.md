![](https://github.com/lauriushn/LTAW-Practicas/blob/main/P0/server.png)
# INDICE
* [Documentación técnica](#documentación-técnica)
  * [Servidor Web](#servidor-web)
  * [Front-End](#front-end)
* [Manual de usuario](#manual-de-usuario)
* [Mejoras](#mejoras)
* [Autor](#autor)
* [Licencias](#licencias)

# DOCUMENTACIÓN TÉCNICA
## Servidor Web
Para la realización de nuestro servidor web, hemos utilizado nodejs. Nuestro servidor es "*tienda.js*". Sirve para gestionar mi tienda online, utilizando el protocolo HTTP. Recibe solicitudes de nuestro clientes y proporciona las respuestas necesarias, sirviendo recursos HTML, CSS, imágenes, etc.

Nuestro servidor escucha en el puerto 9090, maneja las solicitudes de los recursos y proporciona respuestas según las solicitudes recibidas, además de una página de error ("*error.html*").

En cuanto a la estructura de nuestro servidor web:
1. Importamos los módulos necesarios (url, http y fs).
2. Declaramos constantes como el puerto, página principal ("*index.html*"), página de error, etc.
3. Creamos el servidor.
4. Trata de leer un recurso, en caso de que se disponga de ese recurso, se enviara dicho fichero o archivo al cliente, de lo contrario se enviará la página de error.
5. Ponemos a escuchar el servidor en nuestro puerto (9090).


## Front-End
Hemos creado para nuestro Navegador web, una tienda de zapatillas deportivas, llamada **Sneaker Heaven**. Se corresponde al archivo denominado "*index.html*". Nuestra página cuenta de un fichero externo "*index.css*" que es el que aporta estilo a nuestra página principal de la tienda. 

Dentro de nuestra tienda online podemos elegir entre distintos productos, cada uno con su página correspondiente (p.ej: "*producto1.html*", "*producto1.css*" y "*producto1.js*").

Si accedemos a la página de cada producto, veremos que tenemos disponibles distintos modelos (colores) además de una descripción del producto, disponibilidad de tallas y el precio correspondiente, además de la opción de poder volver a nuestra página principal.


# MANUAL DE USUARIO
Los pasos a seguir para poder conectarse a nuestra tienda online y poder navegar por ella son:
1. Asegurarse de tener nodejs instalado en tu pc. 
2. En caso de no tenerlo instalado, [instalar Nodejs](https://nodejs.org/es/download).
3. Abrir el termial (por ejemplo en Visual Studio Code) y escribir en la línea de comandos: *node tienda.js*. Tenga en cuenta que para ello debe haberse descargado los ficheros de la práctica correspondiente.
4. Abrir el navegador (por ejemplo el Firefox).
5. En la url, introducir: *localhost:9090*.
6. Ahora ya estaremos dentro de la tienda, donde podremos ver 3 productos:
   * Nike Shox
   * Adidas Superstar
   * Puma 180
7. Haciendo click sobre la imagen del producto deseado nos derivará a su página correspondiente.
8. Dentro de la página de un producto podremos:
   * Seleccionar el modelo (pinchando en la imagen).
   * Seleccionar la talla deseada (si está disponible).
   * Volver a la página principal pulsando el botón.


# MEJORAS
Como mejoras para esta práctica:
   * He añadido estilo ("css") tanto a nuestra página principal como a cada página de cada producto.       
   * He dado algo de dinamismo a las páginas específicas de cada producto añadiendo un fichero de javascript para cada uno de los tres, permitiendo que se amplien las imágenes de los distintos modelos al seleccionarlas. 
   * He añadido un selector de tallas para cada producto.

# AUTOR
Laura Hernández Niella

# LICENCIAS

![](https://github.com/lauriushn/LTAW-Practicas/blob/main/P0/attribution-share-alike-creative-commons-license.png?raw=true)
