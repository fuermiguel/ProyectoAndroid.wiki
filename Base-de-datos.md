##Definir un esquema y un contrato

Uno de los principios fundamentales de las bases de datos SQL es el esquema: una declaración formal de la manera en la que la base de datos está organizada. El esquema se refleja en las instrucciones SQL que utilizas para crear la base de datos. Tal vez te resulte útil crear una clase complementaria, denominada **clase Contract**, que especifica explícitamente el diseño del esquema de forma sistemática y autodocumentada.

Una clase Contract es un contenedor para constantes que definen nombres de URI (identificadores uniformes de recursos), tablas y columnas. La clase Contract te permite utilizar las mismas constantes en todas las otras clases del mismo paquete. Esto te permite cambiar el nombre de una columna en un lugar y que ese cambio se propague en todo el código.

Una forma adecuada de organizar una clase Contract es poner definiciones que sean globales para toda la base de datos en el nivel de raíz de la clase. Luego, hay que crear una clase interna para cada tabla que enumere las columnas.

**Nota:** Mediante la implementación de la **interfaz BaseColumns**, tu clase interna puede heredar un campo de clave principal llamado _ID cuya existencia preverán algunas clases de Android como los adaptadores de cursores. Esto no es obligatorio, pero puede ayudar a que la base de datos trabaje de forma armoniosa con el marco de Android.

Así quedaría en mi proyecto.
[CheckListContract.java](https://github.com/fuermiguel/ProyectoAndroid/blob/master/app/src/main/java/com/codepath/example/masterdetailmanual/CheckListContract.java)

##Crear la base de datos extendiendo de SQLiteOpenHelper.

