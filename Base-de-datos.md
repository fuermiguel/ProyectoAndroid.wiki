## Definir un esquema y un contrato

Uno de los principios fundamentales de las bases de datos SQL es el esquema: una declaración formal de la manera en la que la base de datos está organizada. El esquema se refleja en las instrucciones SQL que utilizas para crear la base de datos. Tal vez te resulte útil crear una clase complementaria, denominada **clase Contract**, que especifica explícitamente el diseño del esquema de forma sistemática y autodocumentada.

Una clase Contract es un contenedor para constantes que definen nombres de tablas, columnas y demás elementos que componen el esquema de la base dedatos. La clase Contract te permite utilizar las mismas constantes en todas las otras clases del mismo paquete. Esto te permite cambiar el nombre de una columna en un lugar y que ese cambio se propague en todo el código.

Una forma adecuada de organizar una clase Contract es poner definiciones que sean globales para toda la base de datos en el nivel de raíz de la clase. Luego, hay que crear una clase interna para cada tabla que enumere las columnas.

**Nota:** Mediante la implementación de la **interfaz BaseColumns**, tu clase interna puede heredar un campo de clave principal llamado _ID cuya existencia preverán algunas clases de Android como los adaptadores de cursores. Esto no es obligatorio, pero puede ayudar a que la base de datos trabaje de forma armoniosa con el marco de Android. Nosotros lo usamos como clave primaria autoincremental en nuestras tablas. 

Así quedaría en mi proyecto.
[CheckListContract.java](https://github.com/fuermiguel/ProyectoAndroid/blob/eliminar_ids/app/src/main/java/com/codepath/example/masterdetailmanual/CheckListContract.java)

## Crear la base de datos extendiendo de SQLiteOpenHelper.

Al crear este manejador ten en cuenta definir los siguientes ingredientes:
 - El nombre de la base de datos y su versión actual.
 - Las referencias de llaves foráneas. Este aspecto solo funciona desde Android Froyo 2.2 con la versión de Sqlite 3.6.19, aunque por defecto está desactivado.
 - La sobrescritura del método onOpen() para agregar el soporte de llaves foráneas y las clausulas ON DELETE.
 - Los scripts SQL que usarás para implementar el modelo de datos.
 - Los cambios precisos en las tablas por si deseas actualizar la base de datos.
 - Asegúrate de llamar a getWritableDatabase() o getReadableDatabase() en un subproceso en segundo plano, como con AsyncTask o IntentService.

Vamos a usar el [**patrón Singleton**](http://codecriticon.com/patron-singleton/) para SQLite.

Creamos una nueva clase llamada [CkekLisDbHelper.java](https://github.com/fuermiguel/ProyectoAndroid/blob/eliminar_ids/app/src/main/java/com/codepath/example/masterdetailmanual/ChekListDbHelper.java) que implementa un patrón singleton. El patrón Singleton se encarga de controlar que únicamente se crea una instancia de una clase en toda la aplicación mediante el uso de un único punto de acceso.

    private static ChekListDbHelper sInstance;

    private static final String NOMBRE_BASE_DATOS = "cheking.db";

    //Si se cambia la base de datos, hay que incrementar la versión
    private static final int VERSION_ACTUAL = 1;

    public static synchronized ChekListDbHelper getInstance(Context context) {

        if (sInstance == null) {
            sInstance = new ChekListDbHelper(context.getApplicationContext());
        }
        return sInstance;
    }

    private ChekListDbHelper(Context context) {
        super(context, NOMBRE_BASE_DATOS, null, VERSION_ACTUAL);
       // this.contexto = context;
    }

Si queremos utilizar integridad referencial entre multiples tablas, !!!! No olvidar activar las llaves foraneas ¡¡¡¡¡.

     @Override
    public void onOpen(SQLiteDatabase db) {
        super.onOpen(db);
        if (!db.isReadOnly()) {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.JELLY_BEAN) {
                db.setForeignKeyConstraintsEnabled(true);
            } else {
                db.execSQL("PRAGMA foreign_keys=ON");
            }
        }
    }

El comando SQLite **PRAGMA** es un comando especial para el uso de varias variables de entorno y banderas de estado de SQLite. Para más información [PRAGMA](https://www.tutorialspoint.com/sqlite/sqlite_pragma.htm)

## Crear Modelos Para La Base De Datos

Crear clases modelo permite representar los registros de la base de datos como entidades dentro de la app Android que pueden ayudarte a procesar eventos desde la vista. En nuestro caso tenemos dos entidades a representar([Deporte](https://github.com/fuermiguel/ProyectoAndroid/blob/eliminar_ids/app/src/main/java/com/codepath/example/masterdetailmanual/Deporte.java), [Lista](https://github.com/fuermiguel/ProyectoAndroid/blob/eliminar_ids/app/src/main/java/com/codepath/example/masterdetailmanual/Lista.java)).

## CRUD Para La Base De Datos

Todas las operaciones serán ejecutadas desde una clase auxiliar a la cuál denominaremos [OperacionesBD.java](https://github.com/fuermiguel/ProyectoAndroid/blob/master/app/src/main/java/com/codepath/example/masterdetailmanual/OperacionesBD.java).

SQLite no autoincrementa la clave primaria. Tendremos que generar nosotros las claves primarias de nuestras tablas.

     public static class Deportes {
        public static String generarIdDeporte(){
            return "D-" + UUID.randomUUID().toString();
        }
    }

    public static class Lista {
        public static String generarIdLista(){
            return "L-" + UUID.randomUUID().toString();
        }
    }


Uno de los requisitos de los ContentProvider es tener una columna _ID, como clave única. En este punto, hay que tener en cuenta, que SQLite sólo admite un campo como clave primaria. Por ello, utilizaremos una columna, autonumérica, como clave primaria. Esta columna va a ser nuestra BaseColums._ID.

## Ingresar información en una base de datos

Insertamos los datos en la base de datos pasando un objeto **ContentValues** al método insert():

     public String insertarDeporte(Deporte deporte,Context context){
        SQLiteDatabase db = ChekListDbHelper.getInstance(context).getWritableDatabase();

        // Generar Pk
        String id_deporte = CheckListContract.CheckListDeporte.generarIdDeporte();
        
        ContentValues valores = new ContentValues();
        valores.put(CheckListContract.CheckListDeporte.ID_DEPORTE, id_deporte);
        valores.put(CheckListContract.CheckListDeporte.COLUMN_NOMBRE, deporte.nombre);

        // Insertar deporte
        db.insertOrThrow(CheckListContract.CheckListDeporte.TABLE_NAME, null, valores);

        return id_deporte;
    }

Referencias:
- [http://www.hermosaprogramacion.com/2016/01/base-de-datos-sqlite-en-android-con-multiples-tablas/](http://www.hermosaprogramacion.com/2016/01/base-de-datos-sqlite-en-android-con-multiples-tablas/)
- [https://developer.android.com/training/basics/data-storage/databases.html](https://developer.android.com/training/basics/data-storage/databases.html)
- [http://www.sqlite.org/foreignkeys.html](http://www.sqlite.org/foreignkeys.html)

