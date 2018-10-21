## Tacticas seleccionadas
* Reducir la contienda a través de replicación. 
* Priorizar el procesamiento
* Dividir y paralelizar

## Puntos de sensibilidad.

### Replicación de recursos
una decisión critica de diseño considerada como un punto de sensibilidad es la Replicación de los recursos que responden a las peticiones de los usuarios (servidor de aplicaciones) y el recurso de almacenamiento (servidor del motor de base de datos). los experimentos diseñados tienden a validar que esta decisión responderá satisfactoriamente los ASR relacionados al atributo de escalabilidad.

### Pool de conexiones
Adiconalmente, otro punto de sensibilidad implementado en este sprint es un pool de conexiones para manejar la cantidad de conexiones realizadas hacia la base de datos pues el servidor de postgres estaba rechazando muchas peticiones porque no soportaba tantas conexiones.