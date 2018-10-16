# Estilos y tacticas 


En el sprint 1 se modificó la arquitectura del sistema se acuerdo a las tácticas que consideramos más adecuadas para el cumplimiento de los ASRs escogidos que corresponden al atributo de calidad de Latencia.

Una decisión tomada de la vista de despliegue fue la implementación del balanceador de cargas. Este diagrama contemplaba la utilización de múltiples servidores de aplicación  y un balanceador. De igual manera con la vista de concurrencia para identificar las situaciones donde se consideraba de gran utilidad hacer uso de tácticas relacionadas mediante el huso de hilos de ejecución para atender peticiones que requieran tratarse concurrentemente para mejorar singularmente la  latencia.

Para ver las diferentes vistas y como las tácticas y estilos fueron aplicadas se puede dirigir a los siguientes enlaces:

* Vista de contexto   
     
![Vista de contexto](https://github.com/dannyleandro/MISO4206_Nidoo_G7/blob/master/Documentacion/Sprint%201/Modelo_contexto.jpg)   
   
El sistema de Nidoo se comunica con sus clientes mediante exploradores web y aplicaciones móviles mediante mensajes utilizando el protocolo http, de igual manera, tiene comunicación con otros sistemas para manejar diferentes requerimientos como por ejemplo el sistema de pagos, de mensajería, de contabilidad, entre otros; las comunicaciones con estos sistemas externos se hace a través del mismo protocolo.


* [Vista Funcional](https://github.com/dannyleandro/MISO4206_Nidoo_G7/wiki/Sprint-1.-Vista-Funcional)
* [Vista de Despliegue](https://github.com/dannyleandro/MISO4206_Nidoo_G7/wiki/Sprint-1.-Vista-Despliegue)
* [Vista de información](https://github.com/dannyleandro/MISO4206_Nidoo_G7/wiki/Sprint-1.-Vista-de-Informaci%C3%B3n)
* [Vista de concurrencia](https://github.com/dannyleandro/MISO4206_Nidoo_G7/wiki/Sprint-1.-Vista-de-Concurrencia)
