### Diseño del experimento

El experimento que se realizó durante el sprint 3 tiene el objetivo de disminuir la incertidumbre sobre los puntos de sensibilidad en relación a las tácticas aplicadas a la arquitectura del sistema de Nidoo para favorecer la disponibilidad. El experimento busca ver el comportamiento del sistema en respuesta a fallas en el sistema. Se simularán fallas en los componentes del sistema, particularmente en alguna de las instancias de la aplicación y en el componente de base de datos. y ver como el sistema debe responder ante estas situaciones.
 
### Herramientas utilizadas para la experimentación

Para la experimentación se ha configurado AWS Elastic Load Balancer‎ para gestionar el uso de los componentes de aplicación (servidores de aplicaciones) y también se ha utilizado el sistema replicas de base de datos de Amazon RDS para habilitar replicas de lecturas que permitirán tener disponible pasivamente los datos para soportar eventos de fallas en el entorno de datos. 
 
### Código desarrollado y la infraestructura utilizada para la ejecución de los experimentos

El prototipo de Nidoo para realizar las validaciones de los atributos de calidad es una aplicación web desarrollada en python con el framework web Django. también se hace uso de bases de datos transaccionales sobre el motor de PostgresSQL.

### Resultados de los experimentos

Para la realización del experimento, recordemos que se aplicó la tactica de **Utilizar Hardware con alta disponibilidad, Clusters y balanceadores de carga.**  y para ello se implementó un Elastic Load Balancing y Réplicas de lecturas Relational Database Services (RDS) del proveedor de AWS. 

En los experimentos se enviaron peticiones http de lectura por 5 minutos, primero se enviaron sin modificación alguna en la infraestructura para tener un punto de comparación:

![Tabla exp inicial](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20inicial.png)
Tabla 1. Estos son los resultados resumidos.   

![graf1 exp inicial](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20inicial%20Graf1.png)
Gráfica 1. Esta es la gráfica de los tiempos de respuesta.

![graf2 exp inicial](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20inicial%20Graf2.png)
Gráfica 2. Esta es la gráfica que resume los estados de las peticiones enviadas.

### Experimento sacando de línea uno de los nodos de app.

En este experimento se inició con la arquitectura normal, pero cuando se cumplió el primer minuto se bajó el uno de las instancias de aplicación dejando una funcionando y la otra fuera de línea; cuando se cumplió el segundo minuto se dejaron nuevamente ambas funcionando; Al 3er minuto se bajó la instancia que no se había bajado antes; al 4to minuto se dejaron ambas atendiendo peticiones hasta el final. A continuación podemos ver los resultados:


![Tabla exp 1](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20una%20instancia%20abajo.png)
Tabla 2. Estos son los resultados resumidos.   
En esta tabla podemos ver que la elección de nuestra táctica fue la adecuada porque la aplicación siguió disponible y el balanceador de carga hizo su trabajo. Lo que podemos decir es que obviamente los tiempos de respuesta subieron pero el servicio estuvo disponible todo el tiempo durante el experimento; se puede ver que no hay errores en las peticiones realizadas.

![graf1 exp 1](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20una%20inst%20abajo%20Graf1.png)
Gráfica 3. Esta es la gráfica de los tiempos de respuesta.

Ahora, en esta gráfica se puede ver más claro el incremento del tiempo de respuesta de las peticiones pero dicho tiempo sigue estando dentro de los estándares normales.


![graf2 exp 1](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20una%20inst%20abajo%20Graf2.png)
Gráfica 4. Esta es la gráfica que resume los estados de las peticiones enviadas.

En esta otra gráfica nos muestra que el promedio de las respuestas subió, así como la desviación estándar.

### Experimento sacando de línea la base de datos.

En este experimento se inició con la arquitectura normal, pero cuando se cumplió el minuto 2:30, que es la mitad del experimento, se cortó la comunicación entre los servidores de la aplicación y la base de datos principal. A continuación podemos ver los resultados:


![Tabla exp 2](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20bd%20abajo.png)
Tabla 3. Estos son los resultados resumidos.  

En esta tabla podemos ver que la elección de nuestra táctica fue la adecuada por un momento, pero después de un tiempo las peticiones empezaron a fallar, según nuestro análisis, a causa de la capacidad de procesamiento de la base de datos de réplica, cuando la base de datos emergente respondió vimos un comportamiento normal en las peticiones hasta que la instacia no logró suplir la demanda de recursos.

![graf1 exp 2](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20bd%20abajo%20Graf1.png)
Gráfica 6. Esta es la gráfica de los tiempos de respuesta.

En esta gráfica se hace más evidente los errores presentados al final cuando la base de datos de réplica no dió abasto para las peticiones enviadas.

![graf2 exp 2](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20bd%20abajo%20Graf2.png)
Gráfica 6. Esta es la gráfica que resume los estados de las peticiones enviadas.

En esta otra gráfica nos muestra que el promedio de las respuestas subió, y el incremento de la desviación estándar se hizo más evidente debido a la diferencia en los tiempos de las muestras.

### Análisis de los resultados y el impacto en la arquitectura

Respecto a los resultados obtenidos podemos concluir que se eligieron las tácticas adecuadas pues las fallas ocasionadas intencionalmente fueron enmascaradas exitosamente en la mayoría de los casos, sin embargo, se encontró que se debe invertir más de lo que nuestro presupuesto nos permitió en las instancias de la base de datos para poder llegar a los objetivos trazados. Repecto a las decisiones sobre la arquitectura es implementar otra réplica de la base de datos y se debe escalar verticalmente dichas instancias. 