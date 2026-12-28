# Info

Caso de Estudio de [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/DRY7112 (DAR)|DRY7112 (DAR)]], continuacion del [[005 - Semestres/7mo Semestre/DRY7112 (DAR)/Casos de Estudio/Caso 3 - Diseño y Optimizacion|Caso 3 - Diseño y Optimizacion]]

- WAN (MPLS L2/L3 - Metro Ethernet)
- Ancho de banda entre las sucursales A → B
- Transportar información
    - Datos
    - Voz
    - Video
- Costos/Beneficios
- MPLS
- GLBP

**Factores de negocios**

El CIO (Chief Information Officer) de la clínica los olmos se da cuenta que el rendimiento WAN para las clínicas remotas es pobre y que algunas nuevas aplicaciones requieren más ancho de banda. 

Estas aplicaciones incluyen programas que permiten a los médicos acceder a las imágenes médicas, tales como los rayos X digitales, almacenados localmente en las clínicas. El CIO quiere que todos los sitios remotos tengan el mismo tipo de acceso.

El CIO quiere implementar una solución a largo plazo, rentable que permite la implementación de aplicaciones de alto ancho de banda en la red y que permita el crecimiento en los próximos dos a cinco años.

El CIO también quiere simplificar la planificación, fijación de precios, y el despliegue de aplicaciones futuras.

**Factores técnicos**

No hay datos acerca de los requisitos de ancho de banda de las nuevas aplicaciones. Las pruebas de laboratorio podrían proporcionar mejores datos, pero la clínica los olmos no tiene el tiempo o el dinero para la prueba. 

El CIO sabe que debido a que TCP se ajusta a utilizar el ancho de banda disponible, de manera que cuando se produce la congestión, no hay manera de saber cuánto ancho de banda podrían utilizar idealmente las aplicaciones a menos que se hagan extensas pruebas de laboratorio.

La clínica actualizo los enlaces remotos de 56 kbps y telefónico, según las indicaciones que han entregadas, pero no mejoro mucho la rapidez de las conexiones.

Se describe más abajo el estado actual de los enlaces WAN:
- El enlace WAN de la clínica más grande funciona a 2 Mbps.
- Las conexiones WAN de las clínicas remotas pasaron de 56 kbps a 1 Mbps.

El diseño de la red deberá permitir que todos los sitios remotos acceden mediante la misma tecnología y que la solución sea rentable.

Topologia Recomendada
![1000](https://slink.proxylivy.work/image/d6d0a1ff-5c1b-41d8-972f-62f54d48ac7f.png)

# Instrucciones

**Paso 1**: Tecnologías WAN actuales

Detallar las tecnologías WAN actuales y sus características para una implementación empresarial en Chile 

**Paso 2**: Propuestas Ancho de banda

A petición del cliente, se solicita realizar diferentes propuestas para mejorar el ancho de banda para los diferentes edificios y escoger la alternativa de implementación de una MPLS para toda la infraestructura incluyendo las sucursales remotas, por lo que deberán analizar a lo menos dos a tres alternativas y disponibles en el mercado y justificar la mejor opción

| Opcion | Tecnologia | ISP | Velocidad | Costo por mes | Costo total año |
| ------ | ---------- | --- | --------- | ------------- | --------------- |
| 1      | MPLS       | 1   |           |               |                 |
| 2      | MPLS       | 2   |           |               |                 |
| 3      | MPLS       | 3   |           |               |                 |

**Paso 3**: Que tecnología se recomienda

Para asegurar una buena escalabilidad y seguridad en la red, además de redundancia en los enlaces, se escogerá la implementación de la tecnología MPLS tanto para las clínicas remotas que, para la clínica central, ya que permite integrar voz, video y datos junto con la implementación de QoS, cubriendo las necesidades de las aplicaciones que se puedan utilizar además de brindar soporte para voz sobre IP.

En este paso deberán detallar el funcionamiento de una red MPLS sus características, tecnología, ancho de banda y toda la información necesaria para entender su implementación y funcionamiento

**Paso 4**: Velocidad de transferencia

Se menciona que actualmente las imágenes pueden tardar hasta 8 minutos en ser transferidas, sin embargo el CEO piensa que si se cambia, por ejemplo un enlace de mejor velocidad, considerando la alta velocidad de bajada, y la limitación en la velocidad de subida, el proceso se hará más lento (duplicando los tiempos de espera).

Sin embargo, deberán fundamentar la opción escogida, junto con la tecnología que se quiere actualizar y donde se podría aplicar QoS para dar prioridad a estas aplicaciones cuando el tráfico aumente.

**Paso 5**: Disponibilidad del servicio

El cliente señala una preocupación respecto a la disponibilidad de los enlaces y la redundancia WAN. Si bien puede implementar la tecnología MPLS que permite conectar centros de datos y otras sucursales mediante múltiples conexiones redundantes a la nube MPLS, teniendo más de una forma de alcanzar las sucursales en caso de una falla.

El CEO, solicita expresamente utilizar enlaces seguros de alta velocidad y conexión con más de un nodo para asegurar una mejor redundancia en los servicios.

En este paso deberá detallar la tecnología GLBP de borde empresarial para el campus y para las sucursales remotas con la implementación de la tecnología MPLS, explicar que los enlaces serán conexiones punto a punto con VPN MPLS

**Paso 6**: Diagrama de topología

El CEO, necesita además del informe con todos los detalles y explicaciones para la justificación de las conexiones WAN, actualizar el diagrama de la topología, por lo que deberá diseñar la solución más óptima que se presentará en la próxima reunión y cambiar las nubes ISP por una nube MPLS y cuidar el resto de las conexiones (no olvidar considerar la nube PSTN).

