## Identificación de ASR
Para el sprint 2, el atributo de calidad que se priorizó fue el de escalabilidad, de acuerdo a eso se tienen los siguientes ASRs que se van a implementar en este sprint, en el siguiente orden de prioridad:

**ASR10**. Como CTO, quiero que la aplicación atienda 5.000 usuarios concurrentemente consultado la disponibilidad de parqueaderos, dado que esta ópera en condiciones normales. 

**ASR11**. Como CTO, quiero que el sistema mediante balanceador de cargas, distribuya volúmenes de peticiones de reservas en las diferentes instancias de servidores. 

**ASR12.** Como CTO, quiero que el sistema pase de registrar 2000 a 5000 solicitudes de reservas en ráfagas de tiempo de 30 minutos. Para cubrir los horarios picos.

### Puntos de sensibilidad de la arquitectura:
+ Las decisiones críticas de diseño las puede encontrar [aquí.]

### Estilos y tácticas:
+ Los estilos y tácticas de la arquitectura explicados desde las diferentes vistas los puede encontrar [aquí.]

### Experimentación:
+ Los diseños y resultados de la experimentación realizada durante el sprint las puede ver [aquí.]

### Sobre los aspectos y compromisos del equipo:
+ El análisis de los aspectos que han funcionado y no en el equipo, se encuentran [aquí.]

### Video explicativo:
+ Video explicativo del sprint 1, se encuentra [aquí.]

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