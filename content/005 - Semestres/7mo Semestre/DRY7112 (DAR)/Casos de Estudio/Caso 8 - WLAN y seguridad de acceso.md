# Info

Caso de Estudio de [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/DRY7112 (DAR)|DRY7112 (DAR)]], continuacion de [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/Casos de Estudio/Caso 7 - VoIP|Caso 7 - VoIP]]

If you find a good AP, do let us know. What I would list as a minimum would be:
- PoE support
- Multiple SSID's (for corporate and guests)
- Ceiling mounted
- VLAN hardware support

The idea is to do:
- Radius server
- 802.1X auth
- VLAN per user, depending on login
- Dedicated VLAN for guest SSID
- Simple trunk with 802.1q VLAN's

Software
- OpenWRT | [Soporte](https://toh.openwrt.org/)
- [OpenWisp](https://openwisp.io/docs/dev/index.html) | [Demo](https://openwisp.io/docs/stable/tutorials/demo.html)

OpenNDS Captive Portal

> [!NOTE] Misma Topologia
> No se modificará el diagrama de topología confeccionado en el caso 6, por lo que se recomienda verificar su diseño y mejorarlo si fuese el caso

## Adicional

El CEO desea implementar una solución inalámbrica de alto nivel para la red de las clínicas.

Normalmente se requiere una inspección de sitio, llamado también “Site Survey” para determinar las características de propagación RF, seleccionar ubicaciones de AP, antenas, buscar interferencias, ya que es un factor importante en los centros hospitalarios, u otros factores determinantes para la implementación de la solución.

Las clínicas también pueden tener áreas donde las señales de radio podrían interferir con equipos críticos y tales áreas deben estar protegidas contra las señales de los AP inalámbricas. 

Estos detalles específicos de las clínicas están fuera del alcance de estas experiencias, ya que se necesitaría plano de piso, inspecciones de sitio, etc., pero obviamente deberían considerarse en un caso real.

De todas formas, deberá para entender los pasos y características de los procesos para la determinación del análisis de cubertura, explicar en detalle el proceso de “Site Survey” en el informe de este caso.

Ahora, supongas que la encuesta del sitio se ha realizado, cuyos resultados se resumen en la tabla más abajo y no se descubrieron fuentes de interferencia o prohibiciones de RF.

Para este diseño, supongas que los dispositivos inalámbricos pueden ser compatibles con los puertos Ethernet existentes, es decir que los Switches actuales soporte PoE.

Observas que se ha agregado la cobertura inalámbrica en la cafetería en el piso 1 del edificio principal y que los puertos requeridos en las clínicas remotas también se han agregado.

El CEO de las clínicas indicado que no desea implementar ningún soporte inalámbrico externo en este momento.

| Ubicacion                       | AP Requerido                                                                                                      | Total AP |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------- | -------- |
| Edificio Principal 1            | 8 por piso<br>7 pisos incluyendo la cafeteria<br>4 en la granja de servidores,<br>para uso de los administradores | 60       |
| Edificio Principal 2            | 8 por piso<br>7 pisos                                                                                             | 56       |
| Edificio de Pediatria           | 6 por piso<br>3 pisos                                                                                             | 18       |
| 4 primeros edificios pequeños   | 1 por edificio<br>4 edificios                                                                                     | 4        |
| 6 siguientes edificios pequeños | 2 por edificio<br>6 edificios                                                                                     | 12       |
| 2 ultimos edificios pequeños    | 4 por edificio<br>2 edificios                                                                                     | 8        |
| Clinica remota 1                | 3                                                                                                                 | 3        |
| Clinica remota 2 y 3            | 1 por cada clinica<br>2 clinicas remotas                                                                          | 2        |
| Clinica remota 4 y 5            | 1 por cada clinica<br>2 clinicas remotas                                                                          | 2        |
| Total                           | --                                                                                                                | 165      |

# Instrucciones

**Paso 1**

Establecer un plan de implementación, considerando un “Site Survey” para las pruebas iniciales y selección de equipo, en este paso, deberás explicar cuáles son los procesos que deberán realizarse para ejecutar este análisis de sitio (Explicar en detalles los distintos pasos y características del Site Survey)

**Paso 2**

De acuerdo con los requerimientos iniciales, implementar una solución de red inalámbrica utilizando cualquier marca en las clínicas y los sitios remotos y escoger un tipo de LAP con sus características para todas las ubicaciones mencionadas en la tabla

**Paso 3**

Integrar un sistema centralizado para la administración de la red inalámbrica, sea con controladores Wireless u otra solución disponible (RF, tipo de banda, etc.) (Determinar el controlador WLAN que se utilizará para centralizar los LAP, detalles y explicaciones)

**Paso 4**

Determinar los sistemas de autenticación que se utilizarán para validar las credenciales de los usuarios WLAN unificándolos con las existentes a través de RADIUS o TACACS+. (Detallar el proceso de autenticación con Radius o TACACS+)

**Paso 5**

Implementar un portal cautivo para los clientes de la cafetería y determinar la forma en que se administrará (Determinar qué tipo de portal cautivo podría implementarse, detalles y características)

**Paso 6**

Decidir sobre el monitoreo de la red inalámbrica para su control y resolución de problema en caso de fallas, es importante definir que esta solución deberá centralizarse en el sitio principal de la clínica (Determinar qué tipo de monitoreo podría implementarse, detalles y características)

