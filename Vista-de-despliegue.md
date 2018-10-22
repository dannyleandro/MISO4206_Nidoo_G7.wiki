# Vista de Despliegue

## Modelo tipo módulo

![Despliegue módulo](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%202/Deploy_scaling.png)

En este modelo suponemos que los servicios del backend serán de mayor demanda, por ello, éstas unidades serán las que analizaremos en los experimentos de escalamiento. Aquí está propuesto reemplazar el load balancer por el servicio de AWS y además, configurar un grupo de autoscaling. Todo lo configuraremos con el análisis de la experimentación.


## Modelo asignación

![Asignación](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/deployment_sp1.png)

En este modelo podemos observar de mejor forma como el uso del balanceador resuelve las preocupaciones relacionadas a latencia, utilizando las tácticas de multiples copias de computación y priorización de eventos, ambas solucionadas a través del servidor nginx.