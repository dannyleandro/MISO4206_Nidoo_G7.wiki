# Decisiones criticas de diseño (puntos de sensibilidad).
**Múltiples instancias de servidores de aplicaciones.**  Esta se considera una decisión crítica de diseño. Tomado de la táctica de múltiples copias de computación, permitirá destinar exclusividad de recursos a un conjunto eventos y solicitudes de mayor prioridad. 

**Utilizar hilos o threads para manejar concurrentemente eventos prioritarios**. Aplicada al ASR relacionado con la visualización en el mapa de disponibilidad de parqueaderos. Se considera importante tener respuestas de disponibilidad inmediata pero también completas es decir todas las respuestas. Dado que ofrecer al tiempo estas opciones  afecta la latencia. Se pretende introducir concurrencia que dé respuestas progresivas al usuario priorizando por las de mas utilidad.

**Priorización de eventos**
Se decidió destinar uno de los servidores para atender los eventos relacionados a la reserva de parqueaderos pues consideramos que eran los más críticos en cuanto a latencia se refiere. Esperamos que con esta decisión podamos cumplir con el ASR de reservar parqueaderos que corresponde al atributo de calidad latencia. 


