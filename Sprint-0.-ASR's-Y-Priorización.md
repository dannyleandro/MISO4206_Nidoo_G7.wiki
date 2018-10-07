A continuación, presentamos las historia de usuario relevantes a la arquitectura del sistema:

  * ASR01 - Como oferente deberé recibir los pagos electrónicos por el arrendamiento del parqueadero cuando el sistema esté siendo atacado sin que mis datos sean comprometidos.

  * ASR02 - Como oferente cuando seleccione la opción de visualizar el estado de mis espacios de parqueo quiero ver mis parqueaderos y sus estados dado que el sistema opera normalmente para administrar mis parqueaderos, esto debe suceder el 99,95% de las veces.

  * ASR03 - Como oferente cuando seleccione la opción registrar un parqueadero en la plataforma quiero ver que quede registrado exitosamente el espacio dado que el sistema opera normalmente para poderlo ofrecer, esto debe suceder el 99,90% de las veces.

  * ASR04 - Como oferente, cuando un cliente realiza reserva de parqueadero, dado que el sistema opera normalmente, quiero recibir una notificación, que debe ser en menos de 2 segundos.

  * ASR05 - Como cliente cuando seleccione la opción de reservar parqueadero quiero recibir una respuesta exitosa dado que el sistema opera normalmente para poder hacer uso del espacio, esto debe suceder el 99,99% de las veces.

  * ASR06 - Como cliente cuando seleccione la opción de efectuar el pago quiero recibir una respuesta exitosa dado que el sistema opera normalmente para asegurarme que el pago se realizó sin problemas, esto debe suceder el 99,99% de las veces.

  * ASR07 - Como cliente cuando seleccione la opción de desocupar parqueadero quiero que el parqueadero aparezca como disponible dado que el sistema opera normalmente para evitar pagos adicionales, esto debe suceder el 99,99% de las veces.​

  * ASR08 - Como solicitante, podré realizar mis pagos cuando el sistema esté operado normalmente sin que mis datos sean comprometidos.​

  * ASR09 - Los usuarios podrán en cualquier momento, reportar inconvenientes presentados en el servicio, para que los administradores puedan tomar acción, este reporte debe ser en inmediato y demorar menos de 2 segundos.

  * ASR10 - Como CTO, quiero que la aplicación pueda atender más de 5.000 usuarios concurrentes, para evitar que se afecte la velocidad de respuesta.​

  * ASR11 - Como CTO, quiero que el sistema pueda balancear cargas en diferentes servidores, para evitar indisponibilidad en el servicio.​

  * ASR12 - Como CTO quiero que, cuando el sistema esté operando normalmente, todas las peticiones deben transportarse de manera segura.​

  * ASR13 – como CEO cuando un usuario ingrese a la página quiero que pueda ver el mapa exitosamente dado que el sistema opera normalmente esto debe suceder en menos de 2 segundos.

  * ASR14 – como CEO cuando un usuario solicite reservar un parqueadero quiero que pueda hacer la solicitud exitosamente dado que el sistema opera normalmente esto debe suceder el 99,99% de las veces.

  * ASR15 – Como CEO cuando 500.000 de usuarios quieran ingresar a la página quiero que puedan hacerlo de forma exitosa dado que el sistema opera normalmente esto debe suceder en menos de 5 segundos el 99,99% de las veces.

  * ASR16 - Como director comercial cuando un usuario quiera se registrar en la aplicación quiero que pueda hacerlo de manera exitosa dado que el sistema opera normalmente esto debe suceder el 99,99% de las veces.

  * ASR17 – como director comercial cuando un usuario realice el pago del parqueadero quiero que tenga una respuesta exitosa dado que el sistema opera normalmente esto debe suceder el 99,99% de las veces.

  * ASR18 – Como director comercial cuando un usuario reserve un parqueadero quiero que tenga una respuesta exitosa dado que el sistema opera normalmente esto debe suceder en menos de 3 segundos.

  * ASR19 – Como administrador del sistema, quiero que éste realice un realice un backup a nuestro servidor onpremise de los datos de los usuarios cada 6 horas, esto debe ocurrir 99,99%.

  * ASR20 – Como administrador del sistema, quiero que el sistema tenga un sistema de logs de los cuales realicen notificaciones en caso de errores concurrentes, esto debe funcionar con un uptime de 99,96%.

  * ASR21 – Como administrador del sistema, quiero que el despliegue de este sea posible en servidores RedHat o CoreOS Linux.

  * ASR22 – Como administrador del sistema, quiero que el este al ser desplegado tenga herramientas de monitoreo el cual pueda ser supervizado con uptime del 99,99%.

## Priorización 

Establecimos unas tablas de prioridades analizando qué importancia tenía cada atibuto de calidad desde el punto de vista de cada stakeholder; debate que concluyó con la siguiente calificación:

|            | Latencia | Escalabilidad | Disponibilidad | Confidencialidad |
| ---------- | -------- | ------------- | -------------- | ---------------- |
 Oferente   |     2    |       1       |       4        |           3 |
 Cliente | 3 | 1 | 4 | 2 |
 DevOps | 1 | 2 | 4 | 3 |
 CTO | 1 | 4 | 3 | 2 |
 Director Comercial | 3 | 1 | 4 | 2 |
 CEO | 2 | 1 | 4 | 3 |
 Total | 12 | 10 | 23 | 15 |

Con los resultados de la tabla anterior ordenamos de izquierda a derecha los atributos mejor calificados y agregamos los ASR's asociados con cada uno de atributos.

|            | Disponibilidad | Confidencialidad | Latencia | Escalabilidad |
| ---------- | -------- | ------------- | -------------- | ---------------- |
|   | 4 | 3 | 2 | 1 |
 Oferente   | ASR02, ASR03 | ASR01 | ASR04 |  |
 Cliente | ASR05, ASR06, ASR07 | ASR08 | ASR09 |  |
 DevOps | ASR19, ASR20, ASR22 | ASR21 |  |  |
 CTO | ASR11 | ASR12 |  | ASR10 |
 Director Comercial | ASR16, ASR17 |  | ASR18 |  |
 CEO | ASR14 |  | ASR13 | ASR15 |
 Total | 48 | 12 | 8 | 2 |

Consideramos que el atributo de calidad de disponibilidad es el más prioritario para nuestro sistema con 48 puntos. Tomamos sus ASR's asociados y los evaluamos una última vez para determinar en qué grado de prioridad se desarrollarán.

| ID ASR | Prioridad Stakeholder | Grado de dificultad Arquitectos | Decisión |
| ------ | --------------------- | --------------------- | -------- |
| ASR02 | M | B |  |
| ASR03 | A | B | 1 |
| ASR05 | A | B | 2 |
| ASR06 | A | M |  |
| ASR07 | M | M |  |
| ASR11 | M | B |  |
| ASR14 | M | B |  |
| ASR16 | A | B | 3 |
| ASR17 | A | M |  |
| ASR19 | M | B |  |
| ASR20 | B | B |  |
| ASR22 | B | B |  |