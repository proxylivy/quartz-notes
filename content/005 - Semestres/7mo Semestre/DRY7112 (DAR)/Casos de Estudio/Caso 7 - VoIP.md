# Info

Caso de Estudio de [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/DRY7112 (DAR)|DRY7112 (DAR)]], continuacion del [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/Casos de Estudio/Caso 6 - Protocolos de enrutamiento|Caso 6 - Protocolos de enrutamiento]]

Objetivo: Deberá crea un diseño de voz de alto nivel para la red de las clínicas Los Olmos.

> [!NOTE] Misma Topologia
> No se modificará el diagrama de topología confeccionado en el caso 6, por lo que se recomienda verificar su diseño y mejorarlo si fuese el caso 

## Adicional

El CEO de las clínicas quiere reemplazar su PBX y sistemas de telefonía tradicional y desea lograr una reducción de costos, junto con los tiempos de respuestas, para proporcionar un mejor servicio de telefonía en la clínica central y las clínicas remotas.

El sistema de reemplazo debe ofrecer al menos tantas funciones como el sistema actual.

El personal también está muy interesado en servicios de correo de voz unificados para médicos ocupados y la posibilidad de utilizar teléfonos con menús basados en web como parte de un sistema de atención de calidad.

Las características de la telefonía actual incluyen funciones estándar de PBX, conferencias de llamadas, correo de voz y llamadas locales. Las clínicas remotas actualmente usan algún tipo de sistema de llamado o estante PBX remoto con características limitadas, las cuales deberán ser reemplazadas. 

# Instrucciones

**Paso 1**

Proponer al cliente la integración de telefonía IP, remplazando las tecnologías actuales de telefonía análoga por una centralizada y digital (fundamentar porque es mucho más eficiente utilizar telefonía IP sobre la análoga)

**Paso 2**

Establecer un plan de comunicación escogiendo los equipos y anexos que podrán cumplir con la estructura corporativa de la empresa (determinar equipos y características)
- 1 x BE7000 (Campus) 
- 5 x BE4000 (sucursales remotas) 
- ¿? X 7811 teléfono de baja gama (considerar pacientes) 
- ¿? X 8811 teléfono de gama media (staff) 
- ¿? X 8865 teléfono de alta gama (considerar al menos 1 por piso)

**Paso 3**

Integrar consideraciones de video conferencia a través de la red IP (explicar los beneficios de utilizar telepresencia en las clínicas) y detallar el tipo de herramienta que se utilizará para la telepresencia.
- En cada sucursal remota: 1 equipo (total 5) 
- 5 equipos de telepresencia en el sitio central (repartidos en los 3 edificios principales (2 en el edificio 1, 2 en el edificio 2 y 1 en edificio pediatría) 
- 12 equipos de menor gama en cada uno de las 12 clínicas pequeñas del sitio central o solución similar

**Paso 4**

Lecturas Recomendadas
- [Packetizer - VoIP Bandwidth Calculator](https://www.packetizer.com/voip/diagnostics/bandcalc/es/)
- [Adiptel - Calculadora IP de ancho de banda](https://www.adiptel.com/calculadora-de-ancho-de-banda-voip/)

Determinar la cantidad mínima de ancho de banda y calidad de servicio, para el sistema de telefonía IP (calcular la cantidad de ancho de banda requerido) o utilizar la calculadora y fundamentar los resultados

**Paso 5**

Confeccionar una tabla de distribución de anexos con sus equipos de telefonía sin olvidar el sitio central con su central principal para toda la infraestructura de la red de la empresa (crear tabla Excel con plan de discado por anexo guardando su coherencia respecto de la segmentación de la red)