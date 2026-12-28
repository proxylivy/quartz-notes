# Info

Caso de Estudio de [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/DRY7112 (DAR)|DRY7112 (DAR)]], Continuacion del [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/Casos de Estudio/Caso 1 - Levantamiento de la situacion actual del cliente|Caso 1 - Levantamiento de la situacion actual del cliente]]

Objetivo: Rediseñar la red actual (realizada en el caso 1), e incorporar el modelo de diseño de red según Cisco Enterprise (4 capas: Edge, Core, distribucion y Acceso), a su vez deberán considerar la incorporación de nuevos Switches para la capa 2 y 3 cuidar la redundancia y la alta disponibilidad, como también el cableado estructurado para todas las conexiones.

# Instrucciones

**Paso 1**

- Rediseñar el diagrama de topología de la clínica, reemplazando los Switches actuales por Switches administrable y la distribución de los Switches de capa 3 para cada edificio (se recomiendo al menos 2 Switches de capa 3 para cada edificio, dado la cantidad de Switches de capa 2).
- Rediseñar las conexiones de las sucursales, cambiando las actuales por enlaces de mayor velocidad y conexión al ISP/PSTN
- Incorporar en el diseño al menos 2 routers en el borde empresarial para cuidar la alta disponibilidad y al menos un equipo de seguridad en este mismo lugar

**Paso 2**

Considerar para el diseño cada una de las áreas funcionales de la arquitectura Cisco Enterprise:
- *Enterprise Campus*: Compuesto por la capa Core Campus, capa de distribución, capa de Acceso y el módulo de granja de servidores (Enterprise Data Center)
- *Enterprise Edge* (Borde): Incluyendo los módulos Enterprise Edge y Edge ISP
- *Módulos Remotos*: incluyendo todas las sucursales remotas y sus conexiones al ISP/PSTN

Utilizar el diagrama de la red que han desarrollado y ajustar según lo solicitado, este diseño indica que cada uno de los módulos estará en un nivel alto.

**Paso 3**

Detallar algunas consideraciones claves o funciones para cada uno de los módulos de la arquitectura empresarial de Cisco.

**Paso 4**

Incorporar en el diseño de red el modelo de 4 capas (acceso, distribución, core y data center) y explicar en el informe sus características

**Paso 5**

Desde las discusiones iniciales con el tiempo “Clínica Los Olmos”, han surgido los siguientes requisitos adicionales:
1. El personal necesita acceso a Internet para la compra de suministros y la revisión de documentos de investigación y nuevos productos médicos, por lo cual deberán implementar en el borde de la empresa tecnología de redundancia de capa 3 (y reflejarla en el diagrama de topología nuevo), así se proveerá de una conexión a internet sin interrupción.
2. Ha habido una cierta discusión acerca de permitir a los empleados trabajar a distancia, para este requerimiento deberán implementar accesos VPN seguros para los teletrabajadores e incorpóralos en el nuevo diseño de red
3. Clínica “Los Olmos” tiene un servidor web para una comunicación del paciente y el servicio de relaciones comunitarias denominadas "Texto en una enfermera." Esto permite a un paciente para enviar un mensaje de texto al hospital, solicitar asistencia médica o bien consultar sus datos médicos, receta, etc...
4. Incorporar los cambios en el diseño de alto nivel, y actualizar la lista de módulos y consideraciones.

Para este nuevo requerimiento, deberán diseñar en el área campus un espacio dentro del centro de datos (DMZ), dedicar un servidor para el servicio ofrecido y considerar un acceso mediante VPN SSL/TLS para los usuarios externos 

Los usuarios externos deberán ser representados en el nuevo diagrama de topología al igual que el acceso de las sucursales a la red del campus. 

**Paso 6**

Indicar en el nuevo diseño dónde la redundancia deberá tener su lugar en los enlaces, además de incorporar nuevos equipos a través de un diseño de red completo en la nueva estructura de la red corporativa. 

Para no sobrecargar el nuevo diseño de red con muchos cables, se recomiendo colocar la letra “R” en un rombo sobre los enlaces que tendrán esta característica

