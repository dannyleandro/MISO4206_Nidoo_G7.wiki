**Modelo de procesos**

Este modelo muestra el proceso cuando se ejecuta por parte del usuario la reserva de un parqueadero en Nidoo, el cual se ejecuta a través de un hilo, permitiendo en tiempo de ejecución lanzar varias peticiones independientes al mismo proceso, este proceso se encarga de realizar y la validar la reserva en base de datos y notificar la confirmación mediante la ejecución de un hilo.

![Modelo](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%203/Modelo%20de%20procesos.png)