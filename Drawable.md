## Drawable

Es un recurso que puede ser dibujado en pantalla. Se encuentran en la carpeta “res”, dentro de alguna carpeta “drawable”

Si creo una imagen de tipo png con un programa de edición de imágenes como Gimp o Photoshop ¿Cuántas imágenes tengo que hacer?
Funcionar funciona con una, ya que Android buscará la imagen a la que se haga referencia en cualquier carpeta “drawable” que más se acerque a las especificaciones de pantalla del dispositivo.
Para hacer las cosas bien habría que hacer una para cada carpeta “drawable”, atendiendo a las densidades. Es mejor así, ya que cambiar el tamaño de una imagen en tiempo de ejecución consume muchos recursos que podría notar el usuario (consumo de batería, agotamiento de la memoria, lentitud de respuesta). Además, las funciones de escalado eliminan píxeles de la imagen, o añaden píxeles inventados; por lo que genera una imagen de mala calidad o borrosa. Lo mejor es tener una imagen para cada carpeta de las densidades recomendadas (una excepción es la carpeta “drawable-ldpi”, a la que no hace falta poner imagen, ya que cambio de tamaño hacia abajo y debido a su pequeño tamaño, no se notan los efectos negativos antes citados).


Referencias
- [http://developer.android.com/guide/topics/resources/drawable-resource.html](http://developer.android.com/guide/topics/resources/drawable-resource.html)
