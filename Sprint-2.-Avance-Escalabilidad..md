## Identificación de ASR
los ASR identificados para el atributo de escalabilidad son: 

**ASR10**. Como CTO, quiero que la aplicación atienda 5.000 usuarios concurrentemente consultado la disponibilidad de parqueaderos, dado que esta ópera en condiciones normales. 

**ASR11**. Como CTO, quiero que el sistema mediante balanceador de cargas, distribuya volúmenes de peticiones de reservas en las diferentes instancias de servidores. 

**ASR12.** Como CTO, quiero que el sistema pase de registrar 2000 a 5000 solicitudes de reservas en ráfagas de tiempo de 30 minutos. Para cubrir los horarios picos. 

## Tacticas seleccionadas
* Reducir la contienda a través de replicación
* Priorizar el procesamiento
* Dividir y paralelizar

## Vistas Refinadas
**Vista funcional**
![Vista funcional](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Modelos/UmlComponent%20(3).png)
**Vista de despliegue**
![Vista de despliegue](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Modelos/Deploy_scaling.png)
**vista de concurrencia**

**vista de información**
![vista de informacion](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Modelos/modeloDatos-avanceSp2.png)