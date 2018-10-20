## Identificación de ASR
Para el sprint 2, el atributo de calidad que se priorizó fue el de escalabilidad, de acuerdo a eso se tienen los siguientes ASRs que se van a implementar en este sprint, en el siguiente orden de prioridad:

**ASR10**. Como CTO, quiero que la aplicación pase de atender 1000 peticiones de consulta de disponibilidad de parqueaderos por segundo a 3000 peticiones por segundo en ráfagas de 1 minuto, dado que esta opera en condiciones normales. 

**ASR11**. Como CTO, quiero que el sistema pase de registrar 50 parqueaderos por segundo a 300 parqueaderos por segundo en ráfagas de 5 minutos, dado que el sistema opera en condiciones normales. 

### Puntos de sensibilidad de la arquitectura:
+ Las decisiones críticas de diseño las puede encontrar [aquí.]

### Estilos y tácticas:
+ Los estilos y tácticas de la arquitectura explicados desde las diferentes vistas los puede encontrar [aquí.]

### Experimentación:
+ Los diseños y resultados de la experimentación realizada durante el sprint las puede ver [aquí.]

### Sobre los aspectos y compromisos del equipo:
+ El análisis de los aspectos que han funcionado y no en el equipo, se encuentran [aquí.](https://github.com/dannyleandro/MISO4206_Nidoo_G7/wiki/Sprint-2.-Trabajo-en-equipo)

### Video explicativo:
+ Video explicativo del sprint 2, se encuentra [aquí.](https://github.com/dannyleandro/MISO4206_Nidoo_G7/wiki/Sprint-2.-Video-Explicaci%C3%B3n)

## Tacticas seleccionadas
* Reducir la contienda a través de replicación. 
* Priorizar el procesamiento
* Dividir y paralelizar

## Vistas Refinadas
**Vista funcional**

![Vista funcional](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Modelos/UmlComponent%20(3).png)
**Vista de despliegue**

![Vista de despliegue](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Modelos/Deploy_scaling.png)
**Vista de concurrencia**

![vista de concurrencia](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Modelos/Concurrencia.png)
**Vista de información**

![vista de informacion](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Modelos/modeloDatos-avanceSp2.png)

## Diseño de experimento

el experimento tiene el objetivo de validar las decisiones tomadas en relación a las tácticas se describe a continuación.  

se realizará la simulación de incremento de carga de trabajo. las solicitudes de disponibilidad de parqueadero pasarán de 2000 solicitudes por minutos a 5000. la validación será mediante un comparativo entre: **versión Actual vs versión Tacticas escalabilidad aplicadas**. 