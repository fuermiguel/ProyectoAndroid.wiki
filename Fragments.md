##Utilizar fragmentos en una aplicación android
###¿Qué es un fragmento?

La necesidad de usar fragmentos nace con la versión 3.0 (API 11) de Android debido a los múltiples tamaños de pantalla que estaban apareciendo en el mercado y a la capacidad de orientación de la interfaz (Landscape y Portrait). Estas características necesitaban dotar a las aplicaciones Android de la capacidad para adaptarse y responder a la interfaz de usuario sin importar el dispositivo.

- Un fragmento es una sección “modular” de interfaz de usuario embebida dentro de una actividad anfitriona, el cual permite versatilidad y optimización de diseño. Se trata de miniactividades contenidas dentro de una actividad anfitriona, manejando su propio diseño (un recurso layout propio) y ciclo de vida, recibiendo sus propios eventos de entrada, y pudiendose añadir o eliminar mientras la actividad se está ejecutando.
<p align = "center">
<img src="https://github.com/fuermiguel/ProyectoAndroid/blob/eliminar_ids/ImagenesWiki/Fragments/android-fragmento.jpg" width="200" height="300">
</p>
- Estas nuevas entidades permiten reusar código y ahorrar tiempo de diseño a la hora de desarrollar una aplicación. Los fragmentos facilitan el despliegue de las aplicaciones en cualquier tipo de tamaño de pantalla y orientación.
<p align = "center">
<img src="https://github.com/fuermiguel/ProyectoAndroid/blob/eliminar_ids/ImagenesWiki/Fragments/fragmento-expand-collapse.jpg" width="360" height="300">
</p>
- Otra ventaja de usarlos es que permiten crear diseños de interfaces de usuario de múltiples vistas. ¿Qué quiere decir eso?, que los fragmentos son imprescindibles para generar actividades con diseños dinámicos, como por ejemplo el uso de pestañas de navegación, expand and collapse, stacking, etc.

###Ciclo de vida de un fragmento.

Como habíamos mencionado, los fragmentos tienen un ciclo de vida que los asemejan a las actividades. La diferencia esta en que el ciclo de vida de un fragmento depende del ciclo de vida de una actividad  y además un fragmento posee algunas características extras, ya que es muy común alterarlos en tiempo de ejecución

<p align = "center">
<img src="https://github.com/fuermiguel/ProyectoAndroid/blob/eliminar_ids/ImagenesWiki/Fragments/Ciclo-de-vida-explicado-de-un-fragmento-o-Fragment-de-Android-www.Jarroba.com_.png" width="350" height="700">
</p>

###Creando un fragmento embebido

Los fragmentos son representados en el API de Android por la clase Fragment, por lo que cada vez que vayamos a crear un fragmento personalizado debemos crear una nueva clase que herede sus propiedades y comportamientos. Cabe aclarar que también podemos usar subclases de fragmentos creadas previamente en el API de Android como por ejemplo el ListFragment, DialogFragment, PreferenceFragment, etc. 

Para ello sobrescribimos el método onCreateView() para retornar el View del fragmento hacia la jerarquía de la actividad anfitriona. Para eso debemos inflar el código java desde el layout personalizado del fragmento.

    public static class FragmentoEjemplo extends Fragment {
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragmento_ejemplo, container, false);
    }
}

Una cosa que hay que tener muy clara del método inflate() es **lo que lleva demasiado a confusión** que inflar NO se refiere a insertar unas Views en un ViewGroup, sino a poner los atributos de diseño del que podría ser el ViewGroup padre. Aquí seguramente surja la duda ¿Pero si cuando inflo se añaden las Views al ViewGroup? Y es que inflate() aparte de inflar, también tiene la opción de adjuntar (adjuntar es un valor añadido a la función inflate(), pero para nada adjuntar se refiere a inflar).  Lo que se infla es la nueva jerarquía de Views (el diseño) que les pasamos con los atributos de diseño del padre (con los atributos del ViewGroup contenedor). Es decir, le decimos a las nuevas Views el tamaño que tienen que tener para que quepan en el padre, la gravedad, entre otros. Pero no se muestra por pantalla lo inflado y por lo tanto no puede recibir eventos. Como conclusión diremos que inflate() realiza dos tareas, una inflar(parámetros) y otra adjuntar que si mostraría lo inflado. Ahora es cuando toma sentido el tercer parámetro del método que nos indica si adjuntar inmediatamente o no. En el caso de los fragments, no lo adjuntamos de inmediato porque lo hará el fragment en otro momento y nos saldría duplicado el conjunto de views.

###
Utilizar Fragmentos En Una Aplicación Android
James Revelo Septiembre 13, 2014

En este artículo descubriremos el poder de los fragmentos en el desarrollo de aplicaciones Android. Entenderemos su concepto y propósito, el ciclo de vida que poseen, las ventajas que tiene usarlos y como crearlos en nuestros proyectos en Android Studio de forma declarativa y programática.
¿Qué es un fragmento?

La necesidad de usar fragmentos nace con la versión 3.0 (API 11) de Android debido a los múltiples tamaños de pantalla que estaban apareciendo en el mercado y a la capacidad de orientación de la interfaz ( Landscape y Portrait). Estas características necesitaban dotar a las aplicaciones Android de la capacidad para adaptarse y responder a la interfaz de usuario sin importar el dispositivo.

Un fragmento es una sección “modular” de interfaz de usuario embebida dentro de una actividad anfitriona, el cual permite versatilidad y optimización de diseño. Se trata de miniactividades contenidas dentro de una actividad anfitriona, manejando su propio diseño (un recurso layout propio) y ciclo de vida.
Diagrama de un fragmento dentro de una actividad

Estas nuevas entidades permiten reusar código y ahorrar tiempo de diseño a la hora de desarrollar una aplicación. Los fragmentos facilitan el despliegue de tus aplicaciones en cualquier tipo de tamaño de pantalla y orientación.

Otra ventaja de usarlos es que permiten crear diseños de interfaces de usuario de múltiples vistas. ¿Qué quiere decir eso?, que los fragmentos son imprescindibles para generar actividades con diseños dinámicos, como por ejemplo el uso de pestañas de navegación, expand and collapse, stacking, etc.
Actividad tipo Expand-Collapse

 
Ciclo de vida de un fragmento

Espero haya quedado claro el concepto de fragmento en la sección anterior, ya que ahora seguimos con la explicación de su ciclo de vida.

Como habíamos mencionado, los fragmentos tienen un ciclo de vida que los asemejan a las actividades. La diferencia esta en que el ciclo de vida de un fragmento depende del ciclo de vida de una actividad  y además un fragmento posee algunas características extras, ya que es muy común alterarlos en tiempo de ejecución.

Cuando una actividad está en su estado de reanudación, todos los fragmentos que esta contiene pueden actuar independientemente y pasar a sus otros estados sin ningún problema. Pero si en algún momento la actividad pasa a pausa, entonces todos los fragmentos siguen su comportamiento, al igual que si pasa a detención o se destruye.

Veamos a continuación una ilustración que muestra el ciclo de vida de un fragmento:
Ciclo de vida de un Fragmento

El ciclo de un fragmento tiene unos cuantos métodos callback adicionales al ciclo de vida de una actividad. Averigüemos un poco sobre ellos:

    onAttach: Es invocado cuando el fragmento ha sido asociado a la actividad anfitriona.
    onActiviyCreated: Se ejecuta cuando la actividad anfitriona ya ha terminado la ejecución de su método onCreate().
    onCreate: Este método es llamado cuando el fragmento se está creando. En el puedes inicializar todos los componentes que deseas guardar si el fragmento fue pausado o detenido.
    onCreateView: Se llama cuando el fragmento será dibujado por primera vez en la interfaz de usuario. En este método crearemos el view que representa al fragmento para retornarlo hacia la actividad.
    onStart: Se llama cuando el fragmento esta visible ante el usuario. Obviamente depende del método onStart() de la actividad para saber si la actividad se está mostrando.
    onResume: Es ejecutado cuando el fragmento esta activo e interactuando con el usuario. Esta situación depende de la que actividad anfitriona este primero en su estado Resumed.
    onStop: Se llama cuando un fragmento ya no es visible para el usuario debido a que la actividad anfitriona está detenida o porque dentro de la actividad se está gestionando una operación de fragmentos.
    onPause: Al igual que las actividades, onPause se ejecuta cuando se detecta que el usuario dirigió el foco por fuera del fragmento.
    onDestroyView: Este método es llamado cuando la jerarquía de views a la cual ha sido asociado el fragmento ha sido destruida.
    onDetach: Se llama cuando el fragmento ya no está asociado a la actividad anfitriona.

Creando un fragmento embebido

Los fragmentos son representados en el API de Android por la clase Fragment, por lo que cada vez que vayamos a crear un fragmento personalizado debemos crear una nueva clase que herede sus propiedades y comportamientos. Cabe aclarar que también podemos usar subclases de fragmentos creadas previamente en el API de Android como por ejemplo el ListFragment, DialogFragment, PreferenceFragment, etc. Estudiaremos sus utilidades en otros artículos.

Luego de ello debes sobrescribir el método onCreateView() para retornar el View del fragmento hacia la jerarquía de la actividad anfitriona. Para eso debemos inflar el código java desde el layout personalizado del fragmento.

Veamos un ejemplo básico

public static class FragmentoEjemplo extends Fragment {
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        return inflater.inflate(R.layout.fragmento_ejemplo, container, false);
    }
}

El método onCreateView() recibe como parámetro un objeto de tipo LayoutInflater, el cual es proveído por la clase anfitriona.

Esta clase es la encargada de inflar el código Java a través del método inflate(). Este recibe como parámetros el recurso xml del layout, el contenedor (en este caso el view de la actividad anfitriona) donde será insertado y una bandera indicando si el view que se producirá debe adherirse al contenedor.

Como se ve, hemos usado al archivo fragmento_ejemplo.xml como recurso, el parámetro container que apunta a la actividad anfitriona y false para indicar que no indicar que no deseamos comprometer el view del fragmento.

 
###¿Cómo añadir el fragmento a la actividad?
Una vez creada la clase y el layout que representa nuestro fragmento debemos añadirlo a la actividad. Existen dos formas para realizar este proceso.

La primera es a través del archivo layout de la actividad. Donde incluiremos un componente XML de equivalencia para fragmentos llamado <Fragment>, el cual referenciará a la clase especifica extendida del fragmento para crear la jerarquía.

    [https://github.com/fuermiguel/ProyectoAndroid/blob/master/app/src/main/res/layout/activity_items.xml](https://github.com/fuermiguel/ProyectoAndroid/blob/master/app/src/main/res/layout/activity_items.xml)



Referencias:
- [http://www.hermosaprogramacion.com/2014/09/android-aplicaciones-fragmento/](http://www.hermosaprogramacion.com/2014/09/android-aplicaciones-fragmento/)
- [https://jarroba.com/fragments-fragmentos-en-android/](https://jarroba.com/fragments-fragmentos-en-android/)
- [http://desarrollador-android.com/desarrollo/formacion/empezar-formacion/crear-una-interfaz-de-usuario-dinamica-con-fragments/crear-un-fragment-fragmento/](http://desarrollador-android.com/desarrollo/formacion/empezar-formacion/crear-una-interfaz-de-usuario-dinamica-con-fragments/crear-un-fragment-fragmento/)
- [https://jarroba.com/inflate-en-android-inflar-y-adjuntar-views/](https://jarroba.com/inflate-en-android-inflar-y-adjuntar-views/)
