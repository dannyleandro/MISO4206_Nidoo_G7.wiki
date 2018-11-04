Modelo de concurrencia

![Modelo de concurrencia](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Concurrencia.png)

Para el diseño y construcción del modelo de concurrencia, se tuvieron en cuenta aquellos procesos funcionales que requieren más procesamiento y son críticos para el funcionamiento de la aplicación, estos son:

* Reserva de parqueadero
* Notificaciones

Para ello se propuso el manejo de hilos, para cada uno de estos procesos ya mencionados.