## Tacticas seleccionadas.
**Utilizar Hardware con alta disponibilidad, Clusters y balanceadores de carga.**  Nos permite mejorar las probabilidades de indisponibilidad. hacer uso de una infraestructuras con proveedores que garanticen altos niveles de disponibilidad. contar con múltiples instancias en los componente de aplicación. finalmente, apoyandose de balanceadores que permitirán, que no solo en momentos de trafico denso de peticiones el poder gestionar solicitudes, sino que también en momentos de falla de una de las instancias (nodos) el sistema siga disponible. 

**Log de Transacciones.** Nos permite garantizar un estado del sistema sobre el cual poder reconstruir.

**Diseñar para fallar.** Dado que siempre existirán probabilidades de falla y en cualquier momento sucederá,  se debe preparar el sistema para que reaccione de la manera menos traumática (fallar con gracia), teniendo un backlog de fallas conocidas y fallas ya ocurridas, así como también algunas acciones a tomar que ayuden al sistema a recuperarse, también el sistema debe ser tolerante a fallos y continuar su funcionamiento aun cuando la latencia se vea afectada . 

## Puntos de sensibilidad.
los puntos de sensibilidad en relación a las tacticas seleccionadas son:

Utilizar Hardware con alta disponibilidad, cluster y balanceadores de carga y un Diseño de arquitectura que contemple fallas. El primero ya ha sido experimentado para disminuir incertidumbre en atributos de latencia y escalabilidad, sin embargo para el atributo de disponibilidad se debe garantizar que esta táctica satisface los ASR's relacionados aún cuando alguno de los componentes del sistema presente fallas. En cuanto a la táctica Diseño para fallar también se debe reducir la incertidumbre realizando un experimento que permita validar que tanto rápido el sistema pueda recuperarse ante eventos de indisponibilidad.