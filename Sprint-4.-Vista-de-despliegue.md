# Vista de Despliegue

Con este modelo queremos resaltar la arquitectura de seguridad que hemos venido trabajando desde el Sprint1, el cual tiene ciertos valores rescatables:

* Al contar con la infraestructura y servicios, provisionamos una VPC (o VLAN) que nos permite aislar nuestro ambiente de despliegue del exterior.
* Además, configurar unos Security Groups, que son las reglas que configuran las reglas del Firewall del sistema; dándole acceso al exterior hasta el LoadBalancer y luego de éste, acceso a nuestra LAN.
* A parte de haber agregado configuraciones al LoadBalancer (que también es un servidor de aplicaciones) para favorecer los demás atributos de calidad, es posible agregarle configuraciones como: mitigar ataques DDoS, instalar certificados SSL, blacklists, etc.


![](https://raw.githubusercontent.com/dannyleandro/MISO4206_Nidoo_G7/master/Documentacion/Otros/deployment_info.png)



