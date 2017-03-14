## ListView personalizados

utilizaremos el control ListView y gestionando su contenido con un Adapter personalizado, conseguiremos que lo que visualicemos en cada celda de la lista esté diseñado por nosotros mismos. Por lo que por un lado tendremos que crear una vista de cada ítem del ListView, que será la base que utilicemos para poder mostrar los datos, y por otro nuestra propia clase que actúe como Adapter.

A continuación crearemos en Java, en el onCreate del fragment que mostrará la lista, la colección de deportes que querremos mostrar en el ListView. Para lo cual crearemos una clase modelo que nos sirva para guardar nombre y foto del deporte, y este objeto lo almacenaremos en un ArrayList.

Consultamos los deportes a través de la clase de java encargada y obtenemos un cursor con los deportes almacenados en la base de datos. Rellenamos el ArrayList con clases Deporte y lo pasamos todo al Adpater personalizado, que será el que pueble la lista con los datos y un layout personalizado.

    	        
                Cursor deportes = (new OperacionesBD()).obtenerDeportes(getActivity());
		ArrayList<Deporte> lista_deportes= new ArrayList();

		while (deportes.moveToNext()){
			Deporte deporte = new Deporte(deportes.getString(1),deportes.getString(2));
			lista_deportes.add(deporte);
		}
		//Un adapter personalizado
		adapterDeportes = new AdapterDeportes(getActivity(),lista_deportes);

El Adapter personalizado se puede ver en: [https://github.com/fuermiguel/ProyectoAndroid/blob/eliminar_ids/app/src/main/java/com/codepath/example/masterdetailmanual/AdapterDeportes.java](https://github.com/fuermiguel/ProyectoAndroid/blob/eliminar_ids/app/src/main/java/com/codepath/example/masterdetailmanual/AdapterDeportes.java)

### Problemas listas reutilizables

Supongamos que tenemos un ListView personalizado y en cada item de la lista hay un TextView con un Checkbox. El problema viene dado cuando chequeamos el Checkbox, nos movemos por la lista y al volver, ese checkbox ya no esta chequeado. Android solo carga los elementos que se muestran en pantalla para ahorrar batería.

Lo solucionamos con las SharedPreferences que hacian falta de todas formas para mantener el estado de las listas de checking. Cuando lo chequeo las almaceno y cuando cargo la lista los recupero.

**Almaceno**

    SharedPreferences preferences = getSharedPreferences("MisPreferencias", MODE_APPEND);
        SharedPreferences.Editor editor = preferences.edit();

        CheckBox checkBox = (CheckBox) v;

        if (checkBox.isChecked()) {
            editor.putString(detalle, "true");
        }else{
            editor.putString(detalle,"false");
        }

        editor.commit();

**Recupero**

     SharedPreferences preferences = activity.getSharedPreferences("MisPreferencias", MODE_PRIVATE);
        if (preferences != null) {
            Map<String, ?> allEntries = preferences.getAll();
            for (Map.Entry<String, ?> entry : allEntries.entrySet()) {
                if (entry.getKey().equals(detalle_lista.getText().toString()) &&
                        entry.getValue().toString().equals("true")) {
                    checkBox.setChecked(true);
                }
            }
        }


Referencias
- [http://www.proyectosimio.com/es/programacion-android-listview-adapter-personalizado-i/](http://www.proyectosimio.com/es/programacion-android-listview-adapter-personalizado-i/)

