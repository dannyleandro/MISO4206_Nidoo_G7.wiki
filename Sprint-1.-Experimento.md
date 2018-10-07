## Diseño del experimento
Se realizó un experimento con la finalidad de reducir incertidumbre sobre las decisiones críticas de diseño o puntos de sensibilidad en relación con los ASR de latencia. El diseño del experimento está basado en las siguientes tácticas:

**Múltiples copias de computación.** Se implementaron dos servidores de aplicaciones. El ejercicio en este experimento busca mejorar la latencia y consiste en dedicar exclusivamente una instancia de servidor de aplicaciones a la respuesta de solicitudes relacionadas a reservas de parqueadero. Es decir, cada vez que el usuario realice peticiones de reservas, serán direccionadas al servidor dedicado a ello. Solo habrá excepciones para eventos de no disponibilidad de la otra instancia. Este experimento es un apoyo a la táctica de Priorización de evento. También se implementó un balanceador de cargas para responder a eventos simultáneamente en momentos críticos. 

**Introducción de concurrencia.** Para esta táctica se realizó un ejercicio experimental que consiste introducir concurrencia mediante hilos de ejecución a las tareas de visualización de parqueaderos disponibles en el mapa (google.maps). En detalle, este ejercicio desplegará todas las opciones disponibles de parqueaderos de forma progresiva. Por ejemplo, si existen 100 parqueaderos disponibles cercanos a una ubicación específica, se destinará un primer hilo de ejecución a buscar y desplegar un top inicial y progresivamente se destinarán nuevos hilos para desplegar la información restante. Con esto el usuario tendrá sensación de respuestas más rápidas. 
##Resultados del experimento
presentar los resultados del experimento

## Análisis de resultados e impacto en la arquitectura
Realizar análisis de los resultados.

## Acciones tomadas.

Expliquen las acciones tomadas (si aplica) en la arquitectura a partir de los resultados obtenidos