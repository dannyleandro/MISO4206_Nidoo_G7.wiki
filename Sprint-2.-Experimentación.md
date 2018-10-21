## Diseño de experimento

El experimento tiene el objetivo de validar las decisiones tomadas en relación a las tácticas que se describe a continuación. Se realizó la simulación de incremento de carga de trabajo, mediante el uso de la aplicación Loader, para medir la habilidad de los servicios al aumentarse un incremento de peticiones sin que se vea afectado la calidad de los servicios expuesto. La validación será mediante un comparativo entre: **Versión Actual vs versión Tácticas escalabilidad aplicadas**.

Solicitudes relacionadas a registro de parqueaderos y consulta de disponibilidad de parqueaderos. los experimentos consistes en realizar incrementos en las solicitudes (carga de trabajo)  las siguientes imágenes muestran los resultado. 

**Herramientas utilizadas para experimento**
para las validaciones del experimento se utilizó loader.io el cual es un servicio gratuito que permite realizar pruebas de carga (estrés) con alto volumen de conexiones simultaneas sobre aplicaciones web.

**Desarrollo del prototipo**  
el prototipo de Nidoo para realizar las validaciones de los atributos de calidad es una aplicación web desarrollada en python con el framework web Django. también se hace uso de bases de datos transaccionales sobre el motor de PostgresSQL
 
**Experimentos sin aplicación de tacticas**

Registro de parqueadero.
![Exp1](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/ExpEscalabilidad1.png)

Consulta de disponibilidad.
![Exp2](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/ExpEscalabilidad2.png)

**Experimentos aplicando tacticas**
una vez aplicadas las tacticas, nuevamente se realizan los experimentos con los siguiente resultados.
Registro de parqueaderos
![Registro de parqueadero](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/ExpEscalabilidad3.png?raw=true)
Consulta de disponibilidad.
![Consulta de disponibilidad](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/ExpEscalabilidad4.png)
