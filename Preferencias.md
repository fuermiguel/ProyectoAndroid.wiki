##Cómo utilizar las preferencias compartidas

La clase de SharedPreferences ofrece un marco general que te permite guardar y recuperar pares clave-valor persistentes de tipos de datos primitivos. Puedes usar SharedPreferences para guardar todos los tipos de datos primitivos: booleanos, elementos flotantes, valores enteros, valores largos y strings. Estos datos se conservarán de una sesión de usuario a otra (incluso si tu aplicación finaliza).
Si deseas obtener un objeto de SharedPreferences para tu aplicación, usa uno de los dos métodos siguientes:

- getSharedPreferences(): usa esta opción si necesitas varios archivos de preferencias identificados por nombre, que especifiques con el primer parámetro.
- getPreferences(): usa esta opción si solo necesitas un archivo de preferencias para tu actividad. Debido a que este será el único archivo de preferencias para tu actividad, no debes proporcionar un nombre.

Para escribir valores, haz lo siguiente:

    Llama a edit() para obtener un SharedPreferences.Editor.
    Agrega valores con métodos, como putBoolean() y putString().
    Confirma los nuevos valores con commit().

Para leer valores, usa métodos de SharedPreferences, como getBoolean() y getString().