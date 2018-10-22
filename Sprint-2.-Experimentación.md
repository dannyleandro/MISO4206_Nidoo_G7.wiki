## Diseño de experimento

El experimento tiene el objetivo de validar las decisiones tomadas en relación a las tácticas que se describe a continuación. Se realizó la simulación de incremento de carga de trabajo, para medir la capacidad de respuesta de los servicios al aumentarse el número de peticiones sin que se vea afectado la calidad de los servicios expuestos. La validación será mediante un comparativo entre: **Versión Actual vs versión Tácticas escalabilidad aplicadas**.


**Herramientas utilizadas para experimento**

Para las validaciones del experimento se utilizó loader.io el cual es un servicio gratuito que permite realizar pruebas de carga (estrés) con alto volumen de conexiones simultaneas sobre aplicaciones web.

**Desarrollo del prototipo**  

El prototipo de Nidoo para realizar las validaciones de los atributos de calidad es una aplicación web desarrollada en python con el framework web Django. también se hace uso de bases de datos transaccionales sobre el motor de PostgresSQL.

## Diseño de experimentos:

### Registro de un parqueadero
Para este experimento se consultó el servicio de registrar un nuevo parqueadero empezando de a 50 peticiones por segundo al mismo tiempo incrementándose la cantidad de las mismas hasta 300 peticiones por segundo; este incremento se debe dar en un minuto.

### Registro de un parqueadero
Para este experimento se consultó el servicio de consultar parqueaderos disponibles, es decir los que no estén reservados, empezando de a 1000 peticiones por segundo al mismo tiempo incrementándose la cantidad de las mismas hasta 3000 peticiones por segundo; este incremento también se debe dar en un minuto.


**Experimentos sin aplicación de tácticas**

Ambas pruebas consistieron con un solo servidor activo atendiendo todas las peticiones a la vez.

Registro de parqueadero.
![Exp1](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/ExpEscalabilidad1.png)

Consulta de disponibilidad.
![Exp2](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/ExpEscalabilidad2.png)

**Experimentos aplicando tácticas**

Ambas pruebas consistieron con dos servidor activos atendiendo todas las peticiones a la vez a través de un balanceador de cargas, nuevamente se realizan los experimentos con los siguiente resultados.

Registro de parqueaderos

![Registro de parqueadero](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/ExpEscalabilidad3.png?raw=true)

Consulta de disponibilidad

![Consulta de disponibilidad](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/ExpEscalabilidad4.png)