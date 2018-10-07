# Decisiones criticas de diseño (puntos de sensibilidad).
**Múltiples instancias de servidores de aplicaciones.**  Esta se considera una decisión crítica de diseño. Tomado de la táctica de múltiples copias de computación, permitirá destinar exclusividad de recursos a un conjunto eventos y solicitudes de mayor prioridad. 

**Utilizar hilos o threads para manejar concurrentemente eventos prioritarios**. Aplicada al ASR relacionado con la visualización en el mapa de disponibilidad de parqueaderos. Se considera importante tener respuestas de disponibilidad inmediata pero también completas es decir todas las respuestas. Dado que ofrecer al tiempo estas opciones  afecta la latencia. Se pretende introducir concurrencia que dé respuestas progresivas al usuario priorizando por las de mas utilidad. 


