# Info

Descripcion: Implementar soluciones que permitan comunicar una central IP hacia otras redes o centrales con medios disponibles en una red IP. En particular, se utilizará Issabel para implementar troncales IP con protocolo IAX2, siendo este procedimiento válido también para troncales SIP.

Materiales
- Imagen exportada de Issabel de la clase pasada por grupo de trabajo.
- 1 PC con función de virtualización activada y con VirtualBox (o VmWare) instalado.
- 1 PC con tarjeta de red y Windows y Google Chrome instalados
- 2 teléfonos IP SIP compatibles con Asterisk (Cisco Linksys, Digium, Grandstrem, u otros) por grupo.
- 1 router WiFi con un Switch de 4 puertos LAN más 1 WAN (o Switch de 8 ó más puertos)
- 4 cables de red Ethernet TIA/ANSI 568.B (aa o bb)

**Troncal IAX2 entre 2 PXB-IP**

Clonación de Máquina Virtual Issabel/Elastix
- En esta primera parte se realizará la interconexión entre 2 centrales Issabel/Elastix, en donde utilizaremos 2 maquinas virtuales en un mismo PC.
- Para ello, Uds. deben cargar la imagen Issabel de las clases anteriores (por medio de importación de la imagen) y una vez cargada deberá usar la opción “Clonación” de máquina virtual.
- Muy importante marcar “Reinicializar la dirección MAC de todas las tarjetas de red” Y “Clonación completa”

Luego enciende ambas Maquinas Virtuales

Una vez iniciadas ambas. anotamos el direccionamiento IP que cada una toma.

Ahora, usando estas IPs, podemos abrir un browser en cada PC con el panel de programación de Elastix/Issabel

*Evidencia 1*: Tome como evidencia una captura de imagen o foto con ambas máquinas arriba y operativas

**Construcción de un Troncal IP entre Ambas Centrales**

Pasos Previos:
- Levante extensiones con diferente numeración en ambos Issabel o Elastix, por ejemplo, si su máquina virtual original tiene anexos 2XXX, cree en la máquina clonada anexos 4XXX, para ello, borre primero los anexos previamente existentes en la máquina clonada.
- Levante softphones y/o teléfonos IP en ambas máquinas o centrales e intente comunicarse de anexos de una con los da la otra (no debería funcionar).

**1. Cree una Troncal: (Partir por el Server 1)**

- Ingrese a PXB y dentro de “Troncales” seleccione “Anadir línea troncal IAX2”:
	- Elija un nombre simple, por ejemplo, si este es el primer Server, colóquele iax-trunk1, (si esta programando el segundo server use iax-trunk2)
- Opciones de Salida (Peer)
	- Nombre Troncal: Aquí, el nombre de la línea troncal debe corresponde al nombre escrito arriba para la troncal (y además es el nombre que deberá cargar la central remota en sus opciones de entrada). Borre los comandos que aparecen en el recuadro y defina los que se indican a continuación:
	- En Detalles del par (Peer details) debemos completar la siguiente información (destacada):
		- username=`<nombre de troncal>`
		- type=peer
		- secret=`<clave>`
		- qualify=yes
		- host=`<IP central remota>`
		- context=from-internal
		- trunk=yes
		- disallow=all
		- allow=gsm

**2. Opciones de Entrada (User)**

Pon el nombre del enlace troncal en "User Context"

En Detalles del Usuario (User details) debemos completar la siguiente información:
- type=user
- secret=`<La misma contraseña que el troncal>`
- host=`<IP central remota>`
- context=from-internal
- disallow=all
- allow=gsm

Y finalmente "Cadena de registro" se deja vacio

**3. Creación de la Troncal en el Server 2**

En este caso debe repetir los procesos detallados en el punto A.1, A.2, sin embargo, debe tener cuidado de que se cumpla lo siguiente:
- Opciones de Salida => deben corresponde con los datos ingresados en Opciones de Entrada en el Server 1 (la IP declarada es la del Server 1).
- Opciones de Entrada => deben corresponde con los datos ingresados en Opciones de Salida en el Server 1 (la IP declarada es la del Server 1).

**4. Cree Ruta de Salida: (Partir por el Server 1)**

Ingrese a PBX > Ruta de Salida (Outbound Route). Aquí deberá crear una ruta de salida que considere los siguientes valores:
- Route Name: `<nombre breve>` (por ej. ruta1)
- Route Type: Intra-Company
- Dial Patterns that will use this Route: `(prepend)+(prefix) | <patron> /`
- Trunk Sequence Matched Routes O: `<nombre troncal creado >`

El patrón tiene que identificar (hacer match) con todos los números que llamaremos con esta ruta de salida. Por ejemplo, para llamar del server 1 al server 2, como el server 2 tiene anexos 4 mil, si para tomar línea usamos un 9, el patrón será: prefix: 9, match pattern: 4XXX

Ahora, si estamos programando el Server 2, vamos a llamar a los anexos 2 mil del server 1, y si tomamos línea para llamar con un 0, entonces tendremos: prefix: 0. match pattern: 2XXX

Creen la ruta de salida que requieren en cada Server.

**5. Pruebas de Funcionamiento**

Una vez que ha construido la Troncal y la ruta de salida en ambos Server, comience a llamar a los anexos del server remoto. Recuerde de marcar con los códigos de línea, por ejemplo:
- Llamada al 4001 del server 2, desde el 2001 del server 1
	- Se deberá marcar 9+4001 y deberá ringear el teléfono o softphone que tiene el 4001 en el server 2 (verifique que tiene registrado (arriba) el anexo antes de probar).
- Llamada al 2001 desde el 4001 del server 2
	- Se deberá marcar 0+2001 en el Server 2 y deberá comenzar a ringear el 2001 en el server 1.

*Evidencia 2*: Tomen con un celular un pequeño video donde un anexo del server 1 está llamando a un anexo del server 2. Repita lo anterior, pero ahora un anexo del server 2 llamando a un anexo del server 1.

**Construcción de un Troncal IP con Central de Grupo Vecino**

Póngase de acuerdo con el grupo que esté más cerca para para levantar un Troncal IP en conjunto. Para ello, deberán el Server de un grupo conectarlo al Switch del otro, de forma tal de estar en la misma red. Actualice en este Server la conexión de red de forma de que tome IP en el rango en común con el otro Server.

(Si quiere mantener la IP que ya tenía, deberá conseguir un router WiFi con opciones de ruteo, al menos rutas estáticas, para que ambas redes se puedan ver).

Repita los pasos realizados en los puntos 3.A y 3.B. 
 
Finalmente, realice llamadas entre los anexos de su central con los del grupo vecino.

*Evidencia 3*: Tome un pequeño video o imágenes que den cuenta de que la comunicación entre sus anexos y los del grupo vecino han funcionado.
