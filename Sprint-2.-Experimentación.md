## Diseño de experimento

El experimento tiene el objetivo de validar las decisiones tomadas en relación a las tácticas que se describe a continuación. Se realizó la simulación de incremento de carga de trabajo, para medir la capacidad de respuesta de los servicios al aumentarse un incremento de peticiones sin que se vea afectado la calidad de los servicios expuestos. La validación será mediante un comparativo entre: **Versión Actual vs versión Tácticas escalabilidad aplicadas**.

**Herramientas utilizadas para experimento**

Para las validaciones del experimento se utilizó loader.io el cual es un servicio gratuito que permite realizar pruebas de carga (estrés) con alto volumen de conexiones simultaneas sobre aplicaciones web.

**Desarrollo del prototipo**  

El prototipo de Nidoo para realizar las validaciones de los atributos de calidad es una aplicación web desarrollada en python con el framework web Django. también se hace uso de bases de datos transaccionales sobre el motor de PostgresSQL.
 
### Propuesta de los experimentos
Para este sprint se realizaron varios experimentos pero utilizando 2 pruebas generales cada una relacionada a un ASR:
+ La primera prueba está relacionada al primer ASR, que realmente es la consulta de los parqueaderos disponibles. Esta prueba consiste en aumentar la carga del sistema, pasar de procesar 1000 peticiones por segundo a 3000 peticiones por segundo durante un minuto en esta funcionalidad propiamente.
+ La segunda prueba corresponde al segundo ASR, que es el registro de un parqueadero por parte de un usuario. Esta prueba consiste en incrementar el número de peticiones por segundo de este servicio; hablamos de procesar 50 peticiones por segundo y aumentar este valor hasta llegar a 300 peticiones por segundo; también durante un minuto.

## Experimentos sin aplicación de tácticas

Ambas pruebas consistieron con un solo servidor activo atendiendo todas las peticiones a la vez.

### Registro de parqueadero.
![Exp1](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/ExpEscalabilidad1.png)
Para este experimento podemos ver que una sola instancia sin tácticas adicionales puede responder en buena medida pero no es suficiente para garantizar el servicio esperado.


### Consulta de disponibilidad.
![Exp2](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/ExpEscalabilidad2.png)
Para esta prueba nos damos cuenta que con una sola instancia no puede soportar esta carga de trabajo, después de aplicar las tácticas podemos revisar si es posible atender la cantidad de peticiones que se estiman.

## Experimentos aplicando tácticas

Ambas pruebas consistieron con un dos servidor activos atendiendo todas las peticiones a la vez, nuevamente se realizan los experimentos con los siguiente resultados.

### Registro de parqueaderos

![Registro de parqueadero](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/RegistrarParqueaderoTacticas.png)

### Consulta de disponibilidad

![Consulta de disponibilidad](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/ExpEscalabilidad4.png)
Después de aplicar las tácticas podemos ver que con la infraestructura y el presupuesto que tenemos no podemos atender esta carga de trabajo. En la gráfica se puede apreciar la cantidad de errores y peticiones con timeout que no se pudieron atender. Ahora buscamos el punto de rodilla para este servicio de acuerdo a nuestra infraestructura (ver vista de despliegue).

![Consulta de disponibilidad 500-2000](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/DisponiblesTacticas500-2000.png)
Después de ver que con el experimento inicial no se logró atender la cantidad de solicitudes esperadas, se redujo la cantidad de 500 peticiones iniciales hasta 2000 peticiones por segundo durante el mismo periodo. Pero los resultados arrojan que nuestra infraestructura no tiene la capacidad para atender este número de clientes. 

![Consulta de disponibilidad](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/DisponiblesTacticas500-1000.png)
Siguiendo con las pruebas, se intentó probar de 500 peticiones por segundo hasta 1000 peticiones por segundo en el mismo periodo de tiempo. Los resultados concluyen que seguimos sin encontrar el punto de rodilla.

![Consulta de disponibilidad](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/DisponiblesTacticas100-500.png)
Como prueba final, probamos de 100 a 500 peticiones por segundo durante un minuto. En este experimento podemos apreciar que encontramos nuestro punto de rodilla pues en esta gráfica se puede ver que pudimos atender la gran mayoría de peticiones en un tiempo prudente.

## Conclusiones finales
Después de los experimentos realizados, podemos concluir que  para el primer ASR (disponibilidad de parqueaderos), con la infraestructura utilizada no logramos atender la cantidad de peticiones estimadas, por lo que si se requiere cumplir con las peticiones estimadas se recomienda a Nidoo escalar verticalmente los servidores, sobre todo el de la base de datos. Esto último, no pudimos hacerlo por falta de presupuesto del equipo de arquitectura, sin embargo, nuestro cliente (Nidoo) sí tiene el músculo financiero para esto. 

Caso contrario, para el segundo ASR de este sprint (registro de parqueaderos) logramos que se atendieran la cantidad de peticiones estimadas en el requerimiento utilizando la infraestructura diseñada.

En cuanto a nuestra arquitectura podemos concluir que las tácticas aplicadas fueron las adecuadas sin embargo nos hizo falta presupuesto, por lo que se planea seguir utilizando estas tácticas como base para los sprints venideros.