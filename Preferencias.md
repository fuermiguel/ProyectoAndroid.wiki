## Cómo utilizar las preferencias compartidas

La clase de SharedPreferences ofrece un marco general que te permite guardar y recuperar pares clave-valor persistentes de tipos de datos primitivos. Puedes usar SharedPreferences para guardar todos los tipos de datos primitivos: booleanos, elementos flotantes, valores enteros, valores largos y strings. Estos datos se conservarán de una sesión de usuario a otra (incluso si tu aplicación finaliza).

Necesitamos un objeto de SharedPreferences para la aplicación, hay que guardar los elementos seleccionados en la lista de checking.

Vamos a usar getPreferences()
- **getPreferences()**: usamos esta opción si solo necesitamos un archivo de preferencias para la actividad. Debido a que este será el único archivo de preferencias para la actividad, no hace falta proporcionarle un nombre.
- **getSharedPreferences**: Usamos esta opción si le ponemos nombre al archivo.

Como los valores a guardar están en un fragments habrá que utilizar las preferencias compartidas dentro del fragmnet.

Para escribir valores, hacer lo siguiente:

- Llamar a edit() para obtener un SharedPreferences.Editor.
- Agregar valores con métodos, como putBoolean() y putString().
- Confirmar los nuevos valores con commit().

Para leer valores, usar métodos de SharedPreferences, como getBoolean() y getString().


Cuando seleccionamos un elemento de la lista tenemos que almacenarlo en el archivo de preferencias para poder saber a posteriori que elementos estaban seleccionados.

    @Override
	public void onCheckBoxSelected(View i, String detalle, ArrayList datos) {
		//Guardo en sharedPreferences la selección del checkbox
		SharedPreferences preferences = getSharedPreferences("MisPreferencias", MODE_PRIVATE);
		SharedPreferences.Editor editor = preferences.edit();

		CheckBox checkBox = (CheckBox) i;
                //Si está seleccionado guardo como key detalle(descripción del producto) y como value un true.
		if (checkBox.isChecked()) {
			editor.putString(detalle, "true");
		}else{
			editor.putString(detalle,"false");
		}

Dentro del adaptador del listview de la lista a chequear tenemos que consultar que elementos de la lista están seleccionados. Utilizamos el método getAll() que nos devuelve un Map con todas las entradas del archivo.
    
    //Obtenemos los valores almacenados en preferences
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

**Nota** Solo se usa un archivo de preferencias, por lo que no se podrán manejar multiples listas de manera simultanea. Una mejora sería utilizar un archivo de preferencias por cada lista(deporte).
Referencias:
https://www.tutorialspoint.com/android/android_shared_preferences.htm