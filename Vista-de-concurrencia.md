# Modelo de concurrencia

![Modelo de concurrencia](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Concurrencia.png)

En este modelo podemos ver 3 grandes procesos que son utilizados en el momento de hacer una reserva a través del sistema de Nidoo, debido a que pueden haber picos de peticiones a Nidoo, se decidió manejar de manera independiente cada transacción mediante hilos de ejecución.