##ListView personalizados

utilizaremos el control ListView y gestionando su contenido con un Adapter personalizado, conseguiremos que lo que visualicemos en cada celda de la lista esté diseñado por nosotros mismos. Por lo que por un lado tendremos que crear una vista de cada ítem del ListView, que será la base que utilicemos para poder mostrar los datos, y por otro nuestra propia clase que actúe como Adapter.

A continuación crearemos en Java, en el onCreate del fragment que mostrará la lista, la colección de deportes que querremos mostrar en el ListView. Para lo cual crearemos una clase modelo que nos sirva para guardar nombre y foto del deporte, y este objeto lo almacenaremos en un ArrayList.

Consultamos los deportes a través de la clase de java encargada y obtenemos un cursor con los deportes almacebados en la base de datos. 

    Cursor deportes = (new OperacionesBD()).obtenerDeportes(getActivity());
    ArrayList lista_deportes= new ArrayList();

