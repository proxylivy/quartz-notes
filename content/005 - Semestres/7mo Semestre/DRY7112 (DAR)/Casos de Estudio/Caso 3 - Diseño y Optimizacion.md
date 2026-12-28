# Info

Caso de Estudio de [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/DRY7112 (DAR)|DRY7112 (DAR)]], continuacion del [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/Casos de Estudio/Caso 2 - Modularidad|Caso 2 - Modularidad]]

En este caso veremos
- VLAN/Tamaño
- 40% de escalabilidad
- Alta disponibilidad (Toda la red en modo HA)
    - SLA del ISP?
- Core? Distribución? Acceso?
- Consideraciones PC
- QoS

## Adicional

Asuma que cada edificio necesita bastantes puertas de Switches y de reserva (considerar un 40% adicional de puertos de reserva a lo necesitado actualmente), cada habitación del paciente debe tener dos puntos de red 

Para los servidores, repartidos en todo el hospital, considerar su migración a una granja de servidores (deberán ubicar el lugar más apropiado).

El hospital tiene actualmente 500 miembros del staff y 1000 pacientes, el CEO de la clínica, necesita proyectar el crecimiento de personal y paciente, ya que estableció varios convenios con municipalidades y agentes externos, por lo cual el necesita que la nueva red cumple con esta ampliación.

**Crecimiento: (1000 Staff – 10.000 Pacientes)**
- Cada piso del edificio principal y del segundo edificio principal tienen 50 personas del staff, excepto el piso de la granja de servidores, el cual tiene los 70 servidores en la granja. 
- Cada piso de pediatría tiene 40 personas del staff. 
- Seis edificios pequeños tienen 20 personas del staff en cada uno 
- Los seis edificios pequeños restantes tienen 10 personas del staff en cada uno 
- Las 5 clínicas remotas tienen 10 personas del staff en cada uno 
- Total staff = 1000 personas (1000 puertos de Switches – no olvidar el 40% de reserva)

Los 10.000 pacientes (10.000 puertos de Switches – no olvidar el 40% de reserva) están repartidos equitativamente en cada piso de cada edificios principales y segundarios (salvo la granja de servidor), incluyendo las clínicas remotas, deberán realizar esta distribución e indicar mediante tablas cómo será la repartición final

Asuma que el hospital estructuro el cableado con suficiente F.O Multi Modo en las verticales de los edificios y entre ellos

No olvidar colocar dos equipos de seguridad en el borde de la red que se ocuparán más adelante

Para un futuro crecimiento considerar algunos Switches PoE para el servicio de VoIP y la incorporación de la red inalámbrica 

# Instrucciones

**Paso 1**

Determinar la cantidad de puertos de Switches que se requieren para la capa de acceso, distribución y núcleo y considerar un 40% de reserva en cantidad de puertos 

Puede utilizar la tabla **como modelo**, pero debe separar los edificios y pisos para un mejor entendimiento

| Locacion                      | Puertos de<br>Switch - Staff | Puertos de<br>Switch - Pacientes | Puertos<br>Reservados | Total | Comentarios                                                                        |
| ----------------------------- | ---------------------------- | -------------------------------- | --------------------- | ----- | ---------------------------------------------------------------------------------- |
| Edificio <br>Principal \#1    |                              |                                  |                       |       |                                                                                    |
| Piso 1                        | 50                           | 40                               | 36                    | 126   | Piso de Transito con pocos pacientes                                               |
| Piso 2                        |                              |                                  |                       |       |                                                                                    |
| Piso 3                        |                              |                                  |                       |       |                                                                                    |
| Piso 4                        |                              |                                  |                       |       |                                                                                    |
| Piso 5                        |                              |                                  |                       |       |                                                                                    |
| Piso 6                        |                              |                                  |                       |       |                                                                                    |
| Piso 7                        |                              |                                  |                       |       |                                                                                    |
| Granja de servidores          |                              |                                  |                       |       |                                                                                    |
| Edificio<br>Principal \#2     |                              |                                  |                       |       |                                                                                    |
| Piso 1 + Filas Extras         |                              |                                  |                       |       |                                                                                    |
| Edificio Pediatria            |                              |                                  |                       |       |                                                                                    |
| Piso 1 + Filas Extras         |                              |                                  |                       |       |                                                                                    |
| 6 Edificios Pequeños + Extras |                              |                                  |                       |       |                                                                                    |
| 5 sucursales remotas + Extras |                              |                                  |                       |       |                                                                                    |
| Total                         | 1000                         | 10000                            | 4400                  | 15400 | Deberian rondar estos valores<br>Pueden superarlo, pero algo mal hacen si es menor |

Determinar los puertos necesarios que se deberán considerar en los Switches, dependiendo del sector.

**Paso 2**

Determinar la locación donde se requieren los Switches de acceso y como se conectarán a los Switches de distribución o a la solución colapsada, a su vez, definir sus características y tamaño (imagen del switch y sus características), se recomienda la marca Cisco y visitar la página "`cisco.com`" para encontrar los Switches adecuados.

**Paso 3**

Determinar la locación donde se requieren los Switches de distribución y como se conectarán a los Switches de núcleo o a la solución colapsada a su vez, definir sus características y tamaño (imagen del switch y sus características), se recomienda la marca Cisco y visitar la página Cisco.com para encontrar los Switches adecuados.

**Paso 4**

Determinar la locación y tamaño de los Switches requeridos para el Core campus y que conexiones son requeridas dentro del Core y la capa de distribución, se recomienda por lo menos dos Switches de núcleo (imagen del switch y sus características), se recomienda la marca Cisco y visitar la página Cisco.com para encontrar los Switches adecuados.

**Paso 5**

Determinar como la granja de servidores podría ser conectada. Indicar tipos de cables y conexión al Core según la norma ANSI/TIA 942 (estándar de infraestructura de telecomunicaciones para centros de datos que especifica los requisitos mínimos para el trabajo de cableado estructurado definido en TIA/EIA 568)

**Paso 6**

Determinar el uso de VLAN y detallar a través de una tabla sus características, nombre, cantidad de usuarios y/o cualquier información relevante, respecto de la solución propuesta. Utilizar una tabla detallando cada segmento y nombre, se recomienda no más de 300 conexiones por VLAN), se puede utilizar la tabla anterior y ampliarla

**Paso 7**

Para el diseño final, se debe utilizar la topología realizada en el caso 2 y mejorarla, en cuanto a la ubicación de los Switches, la iconografía utilizada, colapsar los Switches de acceso para evitar sobrecargar el diseño, reordenar la granja de servidores, utilizar las conexiones adecuadas y la separación del modelo Enterprise a través de diferentes colores
