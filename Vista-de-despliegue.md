# Vista de Despliegue

## Modelo tipo módulo

![Despliegue módulo](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/Despliegue.png)

En este modelo se puede apreciar la táctica implementada de multiples copias de computación donde se ubicó un balanceador de carga que redirecciona las peticiones hacia 2 nodos que corresponden a los serviores de aplicación y estos a su vez se conectan con una base datos. Adicionalmente, el balanceador sirve como priorizador de eventos para implementar esta táctica también.

## Modelo asignación

![Asignación](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/deployment_sp1.png)

En este modelo podemos observar de mejor forma como el uso del balanceador resuelve las preocupaciones relacionadas a latencia, utilizando las tácticas de multiples copias de computación y priorización de eventos, ambas solucionadas a través del servidor nginx.