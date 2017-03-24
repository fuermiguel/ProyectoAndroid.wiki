## RecyclerView
Este widget es un contenedor para mostrar grandes conjuntos de datos que se pueden desplazar de manera muy eficiente al mantener una cantidad limitada de vistas.

Usa el widget RecyclerView cuando tengas conjuntos de datos cuyos elementos cambien en tiempo de ejecución sobre la base de la acción del usuario o los eventos de la red.

Para usar el widget RecyclerView, tienes que especificar un **adaptador** y un **administrador de diseño**. Para crear un adaptador, extiende la clase **RecyclerView.Adapter**

Un administrador de diseño posiciona las vistas de artículos dentro de un RecyclerView y determina cuándo volver a usar las vistas de elementos que ya no están visibles para el usuario

RecyclerView te proporciona estos administradores de diseño incorporados:
- **LinearLayoutManager** muestra elementos en una lista de desplazamiento horizontal o vertical.
- **GridLayoutManager** muestra elementos en una cuadrícula.
- **StaggeredGridLayoutManager** muestra elementos en una cuadrícula escalonada.

Para crear un administrador de diseño personalizado, extiende la clase **RecyclerView.LayoutManager**.