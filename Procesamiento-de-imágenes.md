El procesamiento de imágenes se dividirá en tres secciones:
1. Transformación de imagen a escala de grises.
2. Inversión de imagen (espejo/flip horizontal).
3. Detección de bordes con el operador de Sobel.

Imagen seleccionada:

<a href="https://i0.wp.com/nypost.com/wp-content/uploads/sites/2/2019/09/tv-scooby-doo-2b.jpg?quality=80&strip=all&ssl=1" align="left"> <img src="https://i0.wp.com/nypost.com/wp-content/uploads/sites/2/2019/09/tv-scooby-doo-2b.jpg?quality=80&strip=all&ssl=1" width=30% url></a>

Si se desea utilizar otra imagen, favor de considerar los cambios en las dimensiones: alto y ancho.

### Escala de grises
1. Declaración de librerías e hilos, ya que este método se llevará a cabo a través de Multithreading. 
