## Aceso a los datos de una aplicación en el dispositivo físico
Si no somos root, podremos utilizar el hecho de que para cada package en Android se crea un usuario linux para ejecutarla. Por tanto podemos hacer uso de run-as en el Shell del ADB y acceder a los datos de la aplicación.

Abrimos un terminal (o un una ventana de comandos) **cmd.exe** y nos posicionamos el la ruta donde tenemos instalado el SDK. Esta ruta se puede obtener en Android Studio abriendo el menú File/Settings y buscar en Appearance/Behavior/System Settings/Android SDK

Una vez en el terminal en esa posición podemos ejecutar comandos de linux sobre el directorio de datos del paquete de nuestra aplicación. Podemos borrar, copiar, listar, etc.

    run-as com.your.package ls -l /data/data/com.your.package

Referencias:
- [http://umhandroid.momrach.es/aceso-a-los-datos-de-una-aplicacion-en-el-dispositivo-fisico/](http://umhandroid.momrach.es/aceso-a-los-datos-de-una-aplicacion-en-el-dispositivo-fisico/)


