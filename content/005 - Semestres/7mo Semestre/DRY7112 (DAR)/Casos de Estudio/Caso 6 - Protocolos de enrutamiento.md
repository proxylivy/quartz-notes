# Info

Caso de Estudio de [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/DRY7112 (DAR)|DRY7112 (DAR)]], continuacion del [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/Casos de Estudio/Caso 5 - Esquema de Direccionamiento IP|Caso 5 - Esquema de Direccionamiento IP]]

En este estudio de caso, deberán determinar el diseño del o de los protocolos de enrutamiento que se implementarán en la red de las clínicas.

Recomiendan el diseño de cisco llamado "Enterprise Campus", Huawei tiene un acercamiento parecido. Si quieres un modelo moderno, existe Spine Leaf, pero no creo que aplique aca

Topologia ejemplo
![](https://slink.proxylivy.work/image/527d2c20-42fe-4d59-bff3-2ccd9a4e8b0d.png)

## Adicional

1. Determinar y explicar la forma en que los segmentos IP de las subredes de las clínicas se comunicaran entre sí, para una optimización de las conexiones entre los Switches de la capa de distribución y núcleo, se utilizara el método SVI, por sobre el enrutamiento inter VLAN tradicional
2. Determinar y fundamentar un protocolo de enrutamiento IGP para la red de las clínicas entre la capa de distribución, núcleo y diseñar el diagrama de topología respectivo, indicando a través de cuadro de color dentro del diseño cual protocolo se usará, numero del área o AS.
3. Realizar un resumen de rutas para todas las redes IP de las clínicas, en este punto es importante realizar a través de tablas y de acuerdo al direccionamiento establecido en el caso anterior, el detalle de las redes sumarizadas que se publicarán en el o los protocolos de enrutamiento.
4. Deberán explicar y detallar el funcionamiento del protocolo de enrutamiento BGP que se utilizará entre la red del campus, las sucursales y el o los ISP.
5. No olvidar al final del informe incluir una reflexión sobre el tema en estudio, ya que permitirá entender los procesos que tu grupo ha realizado para llegar a una solución final y que satisfaga los requerimientos del cliente

En este punto es muy importante que determine los números de los sistemas autónomos de las clínicas y el método de conexión que se utilizará, los cuales se integraran en el diagrama de topología a través de cuadros con sus números respectivos que presentarán en el informe.

En resumen, deberás tomar en consideración que este caso será la propuesta para el diseño de los protocolos de enrutamientos necesarios para las redes de las clínicas que incluirá: 
- Las explicaciones sobre las conexiones inter-VLAN a través de SVI 
- El diseño de los protocolos de enrutamiento IGP e EGP en el nuevo diagrama de la red 
- La justificación de la opción de enrutamiento escogida 
- La sumarización de los segmentos IP a través de cuadros detallados 
- La explicación sobre la implementación de BGP en la red de las clínicas y su incorporación en el diseño del diagrama de topología 
- Terminar el informe con una reflexión grupal 

# Instrucciones

**Paso 1**

Determinar y explicar la forma en que los segmentos IP de la red se comunicaran entre sí, el método que se utilizará será por SVI (justificar y explicar), utilizando la creación de interfaces virtuales por sobre el enrutamiento inter VLAN tradicional llamado “Router- on –a-Stick,”.

**Paso 2**

Escoger una opción de enrutamiento, haciendo énfasis en las ventajas y beneficios que tendrá la red al usar esta solución, es importante en este punto detallar las características del protocolo elegido y demostrar su fortaleza en este tipo de escenario (fundamentar y explicar el enrutamiento OSPF y sus áreas o el enrutamiento EIGRP).

Deberán incorporar en su diagrama de topología actual el diseño de las áreas o zonas correspondiente a la implementación del protocolo de enrutamiento a través de cuadros de colores para su identificación.

**Paso 3**

¿Qué rutas resumidas podrían configurarse en esta red?, en este punto es importante realizar a través de una tabla y de acuerdo al direccionamiento establecido en el caso anterior, el detalle de las redes sumarizadas que se publicarán en los protocolos de enrutamiento determinados

**Paso 4**

A través de su investigación en la Internet y de sus experiencias respecto de los protocolos de enrutamiento, deberá explicar y detallar el funcionamiento del protocolo de enrutamiento BGP que se utilizará entre la red del campus, las sucursales y el o los ISP.

En este punto es muy importante que determine los números de los sistemas autónomos de las clínicas y el método de conexión que se utilizará, los cuales se integraran en el diagrama de topología a través de cuadros con sus números respectivos

