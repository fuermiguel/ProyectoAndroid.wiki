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
<p align = "center">
<img src="https://github.com/fuermiguel/ProyectoAndroid/blob/eliminar_ids/ImagenesWiki/Fragments/Ciclo-de-vida-explicado-de-un-fragmento-o-Fragment-de-Android-www.Jarroba.com_.png" width="200" height="300">
</p>

Referencias:
- [http://www.hermosaprogramacion.com/2014/09/android-aplicaciones-fragmento/](http://www.hermosaprogramacion.com/2014/09/android-aplicaciones-fragmento/)
- [https://jarroba.com/fragments-fragmentos-en-android/](https://jarroba.com/fragments-fragmentos-en-android/)
- [http://desarrollador-android.com/desarrollo/formacion/empezar-formacion/crear-una-interfaz-de-usuario-dinamica-con-fragments/crear-un-fragment-fragmento/](http://desarrollador-android.com/desarrollo/formacion/empezar-formacion/crear-una-interfaz-de-usuario-dinamica-con-fragments/crear-un-fragment-fragmento/)

