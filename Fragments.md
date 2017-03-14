## Utilizar fragmentos en una aplicación android
### ¿Qué es un fragmento?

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

### Ciclo de vida de un fragmento.

Como habíamos mencionado, los fragmentos tienen un ciclo de vida que los asemejan a las actividades. La diferencia esta en que el ciclo de vida de un fragmento depende del ciclo de vida de una actividad  y además un fragmento posee algunas características extras, ya que es muy común alterarlos en tiempo de ejecución

<p align = "center">
<img src="https://github.com/fuermiguel/ProyectoAndroid/blob/eliminar_ids/ImagenesWiki/Fragments/Ciclo-de-vida-explicado-de-un-fragmento-o-Fragment-de-Android-www.Jarroba.com_.png" width="350" height="700">
</p>

    //El fragment se ha adjuntado al Activity
    @Override
    public void onAttach(Activity activity) {
        super.onAttach(activity);
    }
     
    //El Fragment ha sido creado        
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
    }
     
    //El Fragment va a cargar su layout, el cual debemos especificar
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        super.onCreateView(inflater, container, savedInstanceState);        
    }
     
    //La vista de layout ha sido creada y ya está disponible
    @Override
    public void onViewCreated(View view, Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);
    }
     
    //La vista ha sido creada y cualquier configuración guardada está cargada
    @Override
    public void onViewStateRestored(Bundle savedInstanceState) {
        super.onViewStateRestored(savedInstanceState);
    }
     
    //El Activity que contiene el Fragment ha terminado su creación
    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);
    }
     
    //El Fragment ha sido quitado de su Activity y ya no está disponible
    @Override
    public void onDetach() {
        super.onDetach();
    }

### Recomendaciones de como usar los métodos del ciclo de vida

Fijar las callback para interactuar con el Activity durante onAttach():

    
    //El fragment se ha adjuntado al Activity
    @Override
    public void onAttach(Activity activity) {
      super.onAttach(activity);
      try{
        mCallback = (FragmentIterationListener) activity;
      }catch(CastClassException ex){
        Log.e("ExampleFragment", "El Activity debe implementar la interfaz FragmentIterationListener");
      }
    }
     
    
Instanciar todos los objetos que no sean vistas(Buttons, ListViews, TextViews) en el método onCreate()

Cargar el layout en el método onCreateView() esto es obligatorio, y se hace de la siguiente manera:

    //El Fragment va a cargar su layout, el cual debemos especificar
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                         Bundle savedInstanceState) {
      super.onCreateView(inflater, container, savedInstanceState);        
      View v =  inflater.inflate(R.layout.examplefragment_view, container, false);
      return v;
    }

Instanciar los objetos que si son vistas, también durante onCreateView():

    //El Fragment va a cargar su layout, el cual debemos especificar
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                         Bundle savedInstanceState) {
      super.onCreateView(inflater, container, savedInstanceState);        
      View v =  inflater.inflate(R.layout.examplefragment_view, container, false);
      if(v != null){
         textView = (TextView) v.findViewById(R.id.mytextview);
         listView = (ListView) v.findViewById(R.id.mylistview);
      }
      return v;
    }

Fijar todos los parámetros que queramos de nuestras vistas y restaurar estados en onViewCreated():

    @Override
    public void onViewCreated(View view, Bundle savedInstanceState) {
      super.onViewCreated(view, savedInstanceState);
      listView.setAdapter(new MyListAdapter);
      textView.setText("Hola mundo");
      if(savedInstanceState !=null){
        textView.setText(savedInstanceState.getString("helloWorld");
      }
    }

Fijar los parámetros que tengan que ver con el Activity en onActivityCreated():

    //El Activity que contiene el Fragment ha terminado su creación
    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
      super.onActivityCreated(savedInstanceState);
      setHasOptionsMenu(true); //Indicamos que este Fragment tiene su propio menu de opciones
    }

Eliminar la referencia al Callback durante onDetach():

    //El Fragment ha sido quitado de su Activity y ya no está disponible
    @Override
    public void onDetach() {
      mCallback = null;
      super.onDetach();
    }

### Creando un fragmento embebido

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

Una cosa que hay que tener muy clara del método inflate() es **lo que lleva demasiado a confusión que inflar NO se refiere a insertar** unas Views en un ViewGroup, sino a poner los atributos de diseño del que podría ser el ViewGroup padre. Aquí seguramente surja la duda ¿Pero si cuando inflo se añaden las Views al ViewGroup? Y es que inflate() aparte de inflar, también tiene la opción de adjuntar (adjuntar es un valor añadido a la función inflate(), pero para nada adjuntar se refiere a inflar).  Lo que se infla es la nueva jerarquía de Views (el diseño) que les pasamos con los atributos de diseño del padre (con los atributos del ViewGroup contenedor). Es decir, le decimos a las nuevas Views el tamaño que tienen que tener para que quepan en el padre, la gravedad, entre otros. Pero no se muestra por pantalla lo inflado y por lo tanto no puede recibir eventos. Como conclusión diremos que inflate() realiza dos tareas, una inflar(parámetros) y otra adjuntar que si mostraría lo inflado. Ahora es cuando toma sentido el tercer parámetro del método que nos indica si adjuntar inmediatamente o no. En el caso de los fragments, no lo adjuntamos de inmediato porque lo hará el fragment en otro momento y nos saldría duplicado el conjunto de views.

### ¿Cómo añadir el fragmento a la actividad?
Una vez creada la clase y el layout que representa nuestro fragmento debemos añadirlo a la actividad. Existen dos formas para realizar este proceso.

La primera es de **manera estática**, embebido dentro del xml del layout de la activity. Este fragmento xml tendrá que hacer referencia a la clase del fragmento a insertar(Parámetro "name"), necesaria para crear la jerarquía.

[https://github.com/fuermiguel/ProyectoAndroid/blob/master/app/src/main/res/layout/activity_items.xml](https://github.com/fuermiguel/ProyectoAndroid/blob/master/app/src/main/res/layout/activity_items.xml)

La segunda forma se trata de insertar el fragmento en tiempo de ejecución **manera dinámica**. Lo que quiere decir que no usaremos el nodo <fragment>, si no que usaremos el estilo programático para añadir por código Java el fragmento a la actividad. 

Esto se hace usando la clase **FragmentManager** y la clase **FragmentTransaction** que permite añadir, borrar y remplazar fragmentos en el layout de la activity en tiempo de ejecución.

- **Paso 1:** Obtener una instancia del FragmentManager

Este paso es sencillo. Declararemos un objeto de tipo FragmentManager en el método onCreate() de la actividad y luego le asignaremos la instancia con el método getFragmentManager() de la clase Activity, el cual retorna en una referencia al FragmentManager

- **Paso 2:** Crear la instancia de la transacción

Ahora crearemos una nueva transacción usando una instancia de la clase FragmentTransaction y el método beginTransaction() del administrador de fragmentos

- **Paso 3:** Crear un nuevo fragmento y añadirlo a la actividad

Instancia un nuevo fragmento de la clase CountFragment y luego añadelo al layout de la actividad a través del método add() de la transacción.

- **Paso 4:** Confirmar los cambios

Por último ordenamos que los cambios surtan efecto mediante el método commit() de la clase FragmentTransaction. Si estas familiarizado con transacciones en SQL, puedes relacionarlo con la instrucción COMMIT, ambas tienen un propósito muy similar.

### Comunicación con fragmentos
Los fragmentos deberían generalmente poderse comunicar unicamente con su actividad padre, permitiendo a la actividad manejar las entradas y salidas de datos del fragmento hacia otros fragmentos o activitys. Por lo tanto las activity padres de fragmentos son las que gestionan la actividad de los fragmentos hijos.

Hay tres formas de comunicación entre los fragmentos y su actividad padre.
- Bundle    La Activity puede construir un fragmento y asignarle argumentos.
- Methods   La Activity puede llamar métodos de una instancia del fragmento.
- Listener  Los Fragmentos pueden atender eventos en una activity via interface.

En nuestro código usamos la comunicación vía listener. 

Si un fragmento necesita comunicar eventos a la activity, el fragmento debería definir una interface como un tipo interno y requerir que la actividad implemente esta interface. Cuando el fragmento captura el evento llama al método de la interface que sabe está implementado en la activity padre y en esta llamada puede pasarle argumentos que pueda utilizar la activity, en nuestro caso el item seleccionado en la lista.

Al método de la interface implementado en la activity accedo desde el fragment desde la activity que me pasa el método onAttach del fragment a la que puedo hacer un casting y quedarme con la interface que implementa.

[https://github.com/fuermiguel/ProyectoAndroid/blob/master/app/src/main/java/com/codepath/example/masterdetailmanual/ItemsListFragment.java](https://github.com/fuermiguel/ProyectoAndroid/blob/master/app/src/main/java/com/codepath/example/masterdetailmanual/ItemsListFragment.java)

    @Override
	public void onAttach(Activity activity) {
		super.onAttach(activity);
		if (activity instanceof OnItemSelectedListener) {
			listener = (OnItemSelectedListener) activity;
		} else {
			throw new ClassCastException(activity.toString()
					+ " must implement ItemsListFragment.OnItemSelectedListener");
		}
	}

Dentro del listener de la lista llamamos al método implementado de la interface en la activity.

    @Override
	public View onCreateView(LayoutInflater inflater, ViewGroup container,
			Bundle savedInstanceState) {
		// Inflate view
		View view = inflater.inflate(R.layout.fragment_items_list, container,
				false);
		// Bind adapter to ListView
		lvItems = (ListView) view.findViewById(R.id.lvItems);
		lvItems.setAdapter(adapterDeportes);
		lvItems.setOnItemClickListener(new OnItemClickListener() {
			@Override
			public void onItemClick(AdapterView<?> adapterView, View item, int position,
					long rowId) {
				// Retrieve item based on position
				Item i = adapterDeportes.getItem(position);
		// llamo al método implemantado en la activity padre de la interface definida en este fragment.
				listener.onItemSelected(i);
			}
		});
		return view;
	}

En la activity está implementado el interface definido en el fragmento hijo.Es aquí donde se implementan las acciones a realizar cuando se selecciona un item en la lista. Dependiendo de si son dos paneles o uno se harán cosas diferentes. Si es uno se abre otra activity para ver los detalles, y si son dos se carga el layout de dos paneles.

    public class ItemsListActivity extends Activity implements OnItemSelectedListener {
          ...................
    @Override
	public void onItemSelected(Item item) {
		if (isTwoPane) { // si tenemos pantalla grande remplazamos el layout por el de pantalla
			// grande y no tenemos que llamar a otra activity para mostrar los detalles
			ItemDetailFragment fragmentItem = ItemDetailFragment.newInstance(item);
			FragmentTransaction ft = getFragmentManager().beginTransaction();
			ft.replace(R.id.flDetailContainer, fragmentItem);
			ft.commit();
		} else { // Son actividades separadas
			// Lanzamos la activity detalles con intent.
			Intent i = new Intent(this, ItemDetailActivity.class);
			i.putExtra("item", item);
			startActivity(i);
		}
	}
    }




Para poder asignarle el listener al fragmento necesitamos buscarlo primero.
[https://github.com/fuermiguel/ProyectoAndroid/blob/master/app/src/main/java/com/codepath/example/masterdetailmanual/ItemsListActivity.java](https://github.com/fuermiguel/ProyectoAndroid/blob/master/app/src/main/java/com/codepath/example/masterdetailmanual/ItemsListActivity.java)

    private void determinePaneLayout() {
		//Busco el identificador del FrameLayout del layout dos paneles donde se insertará el fragment
		//de manera programatica.
		FrameLayout fragmentItemDetail = (FrameLayout) findViewById(R.id.flDetailContainer);
		//Si existe, activo la comunicación del fragmento con la activity para poder escuchar los eventos
                //que se producen sobre la lista en el activity.
		if (fragmentItemDetail != null) {
			isTwoPane = true;
			//Si el fragmento está definido de forma estática lo puedo encontrar por su identificador.
			ItemsListFragment fragmentItemsList = 
				(ItemsListFragment)getFragmentManager().findFragmentById(R.id.fragmentItemsList);
			//Para poder activar la comunicación vía listener de eventos.
			fragmentItemsList.setActivateOnItemClick(true);
		}
	}

### Añadir un fragmento en tiempo de ejecución

El fragmento a añadir necesita un argumento item para poder rellenar el layout con los datos adecuados. Utilizaremos la **comunicación Bundle** para pasar este argumento al fragmento. 

Para instanciar un Fragment, generalmente podemos hacer una llamada a new como haríamos con cualquier otro objeto:
	
    Fragment myFragment = new Fragment();

Sin embargo, imaginad que nuestro Fragment necesita unos parámetros que debemos pasarle desde nuestro Activity, lo cual podemos hacer utilizando el método setArguments(). **Un error muy común** y que es conducente a muchos fallos es crear el Fragment y luego utilizar setArguments() en algún momento de nuestra conveniencia, pero la documentación de Android es muy explicita en que setArguments() debe ser llamado nada más crear el Fragment, y si lo llamamos después los argumentos no se adjuntarán. ¿Qué hacemos pues? Sencillo, a la hora de construir nuestra clase Fragment, crearemos un constructor estático llamado newInstance() al que pasaremos los argumentos. 
   
     public class ItemDetailFragment extends Fragment {
               ...........................
     public static ItemDetailFragment newInstance(Item item) {
    	ItemDetailFragment fragmentItemDetail = new ItemDetailFragment();
        Bundle args = new Bundle(
	args.putString("nombreDeporte", item.toString());
        fragmentItemDetail.setArguments(args);
        return fragmentItemDetail;
     }
    }

Estos argumentos pasados al fragment se puden utilizar más tarde con onCreate. Podemos acceder a ellos para usarlos, en nuestro caso sería el item que nos indica el deporte seleccionado y así poder cargar la lista de cheking.


**Nota:**Otro dato importante es NUNCA ocultar la visibilidad del constructor vacío public 

**Nota:** El método findViewById() no funciona en el contexto del fragmento. Esto se debe a que el único que puede referenciar a todos los Views de un fragmento es el View padre del fragmento. Dicho view es obtenido cuando se infla el layout.

Para tener una referencia a este simplemente crearemos una instancia de tipo View y asignaremos el resultado al inflar el código XML. Luego invocaremos el método findViewById() desde la nueva instancia.


Referencias:
- [http://www.hermosaprogramacion.com/2014/09/android-aplicaciones-fragmento/](http://www.hermosaprogramacion.com/2014/09/android-aplicaciones-fragmento/)
- [https://jarroba.com/fragments-fragmentos-en-android/](https://jarroba.com/fragments-fragmentos-en-android/)
- [http://desarrollador-android.com/desarrollo/formacion/empezar-formacion/crear-una-interfaz-de-usuario-dinamica-con-fragments/crear-un-fragment-fragmento/](http://desarrollador-android.com/desarrollo/formacion/empezar-formacion/crear-una-interfaz-de-usuario-dinamica-con-fragments/crear-un-fragment-fragmento/)
- [https://jarroba.com/inflate-en-android-inflar-y-adjuntar-views/](https://jarroba.com/inflate-en-android-inflar-y-adjuntar-views/)
- [http://guides.codepath.com/android/Creating-and-Using-Fragments](http://guides.codepath.com/android/Creating-and-Using-Fragments)
- [http://gpmess.com/blog/2014/04/16/buenas-practicas-usando-fragments-en-android/](http://gpmess.com/blog/2014/04/16/buenas-practicas-usando-fragments-en-android/)

