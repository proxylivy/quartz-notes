# Info

Caso de Estudio de [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/DRY7112 (DAR)|DRY7112 (DAR)]], continuacion del [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/Casos de Estudio/Caso 4 - Red WAN y conexiones remotas|Caso 4 - Red WAN y conexiones remotas]]

Clase sobre IPv6 :o

Podrias investigar sobre
- IPv6 ULA + IPv4 Mapped Structure
- GUA (Global Unique Access)

En este estudio de caso, crearas un plan de diseño para el direccionamiento IP de la red Clínica “los Olmos”. 

La Tabla más abajo, detalla el recuento de los puertos de los switches por ubicación, esta información servirá para efectuar el direccionamiento IP (confeccionada en caso anterior)

Conteos de puertos por ubicación (esta tabla es de referencia por lo que deberás adecuarla según el estudio que realizaste en el caso anterior junto con la tabla de VLAN):

| Ubicacion                                  | Puertos de los<br>Switches ocupados | Puertos Reservados | Comentarios |
| ------------------------------------------ | ----------------------------------- | ------------------ | ----------- |
| Edificio Principal 1<br>por piso           |                                     |                    |             |
| Edificio Principal<br>granja de servidores |                                     |                    |             |
| Edificio principal 2<br>por piso           |                                     |                    |             |
| Edificio de pediatria<br>por piso          |                                     |                    |             |
| Edificio A a D                             |                                     |                    |             |
| Edificio E a J                             |                                     |                    |             |
| Edificio K a L                             |                                     |                    |             |

Topologia de Ejemplo
![1000](https://slink.proxylivy.work/image/c64c0d85-61c7-4fe2-963f-fa0d7c100fb4.png)

## Adicional

Ten en consideracion
1. Iniciar el caso, con una introducción al direccionamiento IP, tanto para IPv4 que para IPv6, puedes tomar en cuenta el contexto de la clínica, ya que se detalla su arquitectura actual
2. Explicar los métodos de traducción de IPv6 a IPv4, permitiendo que las empresas con direccionamiento local IPv6 pueden acceder a internet con IPv4 a través del ISP contratado.
3. Confeccionar un esquema de direccionamiento privado con IPv4 para la clínica, de acuerdo con la cantidad de empleado según su ubicación, a través de la tabla propuesta en el detalle del caso 5 y la tabla de VLAN ya creada, guardando la coherencia y cantidades ya definidas en los oreos casos (no olvides seguir la misma lógica que en los casos anteriores respecto de la segmentación que hiciste con las VLAN).
4. Realizar la misma división de la red, pero ahora con un esquema de direccionamiento IPv6, deberás seguir también el mismo formato de las VLAN creadas y detalladas en los casos anteriores, puedes incluir tabla y cuadro para mejorar la comprensión.
5. Explicar la implementación de un servidor DHCP para la red de las Clínicas, y explicar detalladamente el funcionamiento del servicio DHCP tanto para IPv4 que para IPv6
6. Como este caso está basado en el diseño de un esquema de direccionamiento IPv4 e IPv6, no se requerirá modificación al diagrama de topología del caso anterior, se utilizará el mismo y deberá ubicarse al final del informe.
7. Finalmente, no olvidar al final del informe incluir una refección sobre el tema en estudio, ya que permitirá entender los procesos que tu grupo ha realizado para llegar a una solución final y que satisfaga los requerimientos del cliente.

# Instrucciones

**Paso 1**

Proponer un plan de direccionamiento IP, tanto para IPv4 como IPv6, de forma adecuada que aproveche las buenas técnicas de integración para la red de la clínica, incluidos el campus y las clínicas remotas.

Explicar para el cliente el esquema de direccionamiento IPv4 e IPv6, haciendo énfasis sobre el uso de las direcciones IPv6 (porque se debe utilizar direcciones IP, y porque se debería instalar IPv6 en las Clínicas)

Proponer soluciones de traducción de IPv6 a IPv4 para el tráfico internet (Ej.: 6to4 – Tunel Terredo, etc..)

Deberán utilizar la tabla de puertos de Switches y la tabla de las VLAN para indicar los rangos de direcciones IP tanto IPv4 que IPv6 y coincidir con las cantidades de direcciones según cada VLAN y puertos de Switches disponibles (Deberán tomar en consideración que por cada VLAN no deben tener más de 300 usuarios), indicar la ubicación de las VLAN, sus nombres y el esquema de direccionamiento que se utilizará

**Paso 2**

Determinar el método que se utilizará para la asignación dinámica de las direcciones IP, tanto IPv4 que IPv6, a su vez identificar los rangos de IP que deberán ser excluidos para su asignación de forma estática.

Proponer la implementación de un servidor DHCP, y explicar el funcionamiento del servicio DHCP (No olvidar que para IPv4 e IPV6 son distintos)

**Paso 3**

Aprovecha para este caso mejorar el diseño del diagrama de topología que entregaste en el caso 04