## Herramientas utilizadas
Para el experimento se utilizaron 2 herramientas principales, para probar la capa web se utilizó el navegador Google Chrome haciendo uso de su característica de desempeño en el inspector. Por otro lado para probar el desempeño del llamado al servicio de reservas se utilizó JMeter, haciendo varias peticiones por 1 minuto y tomando el promedio.

## Diseño del experimento
Se realizó un experimento con la finalidad de reducir incertidumbre sobre las decisiones críticas de diseño o puntos de sensibilidad en relación con los ASR de latencia. las siguientes fichas describen el experimento.

![Multiples copias de computación](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/Experimentacion/Ficha%20Experimento%20multiples%20copias%20de%20computaci%C3%B3n..PNG)

Para este primer experimento se lanzaron peticiones http para la reserva de un parqueadero, con el fin de medir los tiempos de respuesta de las peticiones y confirmación de la reserva, esta prueba se dividió en 2 partes, primero atender solicitudes con un solo nodo y la segunda en atender solicitudes con dos nodos mediante el balanceo de cargas (Round-Robin). A continuación, se muestra el resultado de las pruebas:

Un solo nodo:

![Un nodo reserva](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/Experimentacion/exp%20reservar%20parqueadero%20sin%20priorizacion%20sin%20balanceo1.png)

Con dos nodos:

![Dos nodos reserva](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/Experimentacion/exp%20reservar%20parqueadero%20sin%20priorizacion%20con%20balanceo1.png)

![Priorización de eventos](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/Experimentacion/Ficha%20Priorizaci%C3%B3n%20de%20eventos.PNG)

A continuación, se muestra el método de priorización con balanceo de cargas:

![Priorización balanceo](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/Experimentacion/exp%20reservar%20parqueadero%20con%20priorizacion%20con%20balanceo1.png)

![Introducción de concurrencia](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/Experimentacion/Ficha%20introducci%C3%B3n%20de%20concurrencia.PNG)

En este último experimento se puso a prueba la carga de los parqueaderos registrados en la aplicación, actualmente existen mas de 10.000, se probó esta carga en pantalla con balanceo (dos nodos) y sin balanceo, A continuación, se muestra el resultado de las pruebas:

Con balanceo:

![Balanceo](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/Experimentacion/Exp%20desplegar%20mapa%20con%20balanceo.png)

Sin balanceo:

![Sin balanceo](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/Experimentacion/Exp%20desplegar%20mapa%20sin%20balanceo.png)