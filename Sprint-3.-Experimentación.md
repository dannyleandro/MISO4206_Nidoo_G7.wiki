### Diseño del experimento

el experimento que se realizó durante el sprint 3 tiene el objetivo de disminuir la incertidumbre sobre los puntos de sensibilidad en relación a las tácticas aplicadas a la arquitectura del sistema de Nidoo para favorecer el atributo de calidad. el experimento busca ver el comportamiento del sistema en respuesta a fallas en el sistema. se simularán fallas en los componentes del sistema, particularmente en alguna de las instancias de la aplicación y en el componente de base de datos. y ver como el sistema debe responder ante estas situaciones. 
### Herramientas utilizadas para la experimentación
para la experimentación se ha configurado AWS Elastic Load Balancer‎ para gestionar el uso de los componentes de aplicación (servidores de aplicaciones) y también se ha utilizado el sistema replicas de base de datos de Amazon RDS para habilitar replicas de lecturas que permitirán tener disponible pasivamente los datos para soportar eventos de fallas en el entorno de datos. 
 
### Código desarrollado y la infraestructura utilizada para la ejecución de los experimentos

El prototipo de Nidoo para realizar las validaciones de los atributos de calidad es una aplicación web desarrollada en python con el framework web Django. también se hace uso de bases de datos transaccionales sobre el motor de PostgresSQL.

### Resultados de los experimentos
para la realización del experimento, recordemos que se aplicó la tactica de **Utilizar Hardware con alta disponibilidad, Clusters y balanceadores de carga.**  y para ello se implementó un Elastic Load Balancing y Replicas de lecturas Relational Database Services (RDS) del proveedor de AWS. 

Primero se enviaron peticiones http de lectura por 5 minutos, primero se enviaron sin modificación alguna para tener un punto de comparación:

![Tabla exp inicial](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20inicial.png)
Estos son los resultados resumidos.   
    
###

###

![graf1 exp inicial](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20inicial%20Graf1.png)
Esta es la gráfica de los tiempos de respuesta.

![graf2 exp inicial](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Experimentacion/Experimento%20inicial%20Graf2.png)
Esta es la gráfica que resume los estados de las peticiones enviadas.

### Análisis de los resultados y el impacto en la arquitectura