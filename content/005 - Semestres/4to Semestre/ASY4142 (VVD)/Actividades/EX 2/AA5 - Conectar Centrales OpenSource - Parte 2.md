# Info

Descripcion: Implementar soluciones que permitan comunicar una central IP hacia otras redes o centrales con medios disponibles en una red IP.En particular, se utilizará Issabel para implementar troncales IP con protocolo SIP, necesarios para interconectarse con un proveedor de telefonía Internet (ITSP). Junto con utilizar la conexión y numeración proveída por un ITSP para generar comunicaciones hacia la red de telefonía pública fija y móvil.

Materiales
- Imagen exportada de Issabel de la clase pasada por grupo de trabajo.
- 1 PC con función de virtualización activada y con VirtualBox (o VmWare) instalado.
- 1 PC con tarjeta de red y Windows y Google Chrome instalados
- 2 Softphones (X-Lite, Zoiper u otro) y/o teléfonos IP SIP compatibles con Asterisk (Cisco Linksys, Digium, Grandstrem, u otros) por grupo. 
- 1 router WiFi con un Switch de 4 puertos LAN más 1 WAN (o Switch de 8 ó más puertos)
- 4 cables de red Ethernet TIA/ANSI 568.B (aa o bb)
- Una cuenta con un ITSP que contenga un SIP Trunk con datos de un PEER para llamadas salientes y un USER como de numeración telefónica para recibir llamadas desde la red pública telefónica.

**Levantando Conexión con un ITSP**

**1. Identificación de los datos proporcionados por un ITSP**
- Solicite a su profesor los datos del trunk SIP de un proveedor ITSP que Uds. usarán para levantar llamadas a red pública telefónica y a otros usuarios VoIP.
- Identifiquen y comenten los datos para la conexión de llamadas salientes (PEER Details). Deberán encontrar algo como lo siguiente:
	- host=`<Direccion IP o Dominio del servicio ITSP>`
	- username=`<user id>`
	- secret=`<password>`
	- type=peer
- Cada proveedor define esto valores en función de su red. Acá un ejemplo del proveedor Gotrunk:
	- type=peer
	- host=`eu.st.ssl7.net`
	- context=from-trunk  
	- calificación=yes
	- defaultuser=`outbound_sip_username` => (reemplazar con nombre de usuario SIP saliente)
	- remotesecret=`outbound_sip_password` => (reemplazar con su contraseña SIP saliente)
- Identifiquen y comenten los datos para la conexión de llamadas entrantes (User Details). Deberán encontrar algo como lo siguiente:
	- secret=`<password>`
	- type=user
	- context=from-trunk

> [!NOTE] Disponibilidad Issabel
> En algunos casos en donde se usará una IP dinámica en el server Issabel, sólo basta con registrarse en el ITSP para las llamadas salientes y no para las entrantes, donde sólo se define una ruta de entrada

Es necesario identificar la cadena de registro (Register String), esto ocurre normalmente al trabajar con IP dinámica en Issabel y el proveedor la usará para validar su cuenta con el, por tanto el formato normal de esta información es (el valor del campo que se hace mención se anota después de “:”):
- `username:password@switch.voipprovider.com`
- Ejemplo, el proveedor Gotrunk entrega un string como el siguiente:
	- `incoming_sip_username:incoming_sip_password@eu.st.ssl7.net`

**2. Creación de un SIP Trunk**

A continuación, con los datos revisados en el punto anterior (proporcionados por su profesor para el caso del ITSP contratado), procedan a ingresar los valores y creen el SIP Trunk que se requiere. 

Use como Trunk Name el nombre de su ITSP. Y en Outbound CallerID defina el número telefónico que quiere que les aparezca a las personas que Ud. llame, o un DID (grupo de números posibles)

**3. Verificar registro SIP**

Para verificar que su servidor Issabel se haya registrado correctamente en la red del ITSP siga los pasos a continuación:
1. Haz clic en el Menú PBX. 
2. Seleccionar Tools. 
3. Seleccionar Asterisk-Cli. 
4. Escriba el siguiente comando: sip show registry 
5. Haga clic en el botón Execute 
6. Verifique que el estado es Registered. Cualquier otro estado indica un problema de comunicación (problema de firewall / NAT) entre su servidor Issabel y la red del ITSP o una cadena de registro incorrecta en la configuración de su troncal.

*Evidencia 1*: Tomen una foto o imagen que de cuenta de que su troncal SIP se ha registrado con su proveedor ITSP

**Rutas de Comunicación por Trunk SIP**

**1. Ruta de Salida**

Para agregar la ruta de salida debemos realizar los siguientes pasos: 
1. Entre en PBX Configuration 
2. Seleccionar Outbound Routes. 
3. Haga clic en el link: 9_outside. 
4. Establecer su nombre de ITSP como nombre de ruta 
5. Ajuste el valor de CID Route con el número telefónico que quiere que lo identifique el que recibe la llamada. 
6. Edite Dial Patterns según sea necesario 
7. Seleccione de la lista desplegable el trunk SIP que usará. 
8. Haga clic en el Submit Changes

Una vez completada la ruta de salida, habrá un softphone o levante un teléfono IP con una de las extensiones que haya creado en las clases anteriores y comience a generar llamadas hacia números telefónicos de la rd fija y móvil (partan por ejmplo, llamando a su número de celular) y chequee que están recibiendo la llamada y que pueden hablar (recuerde que una llamada ocurre en 2 fases y que una funcione no siempre implica que la otra lo haga)

*Evidencia 2*: Tomen una foto o imagen que dé cuenta de que han logrado comunicarse a la red telefónica pública fija y celular. Confirme el Caller ID, al que recibe la llamada qué número le aparece que lo está llamando.

**2. Ruta de Entrada**

Para cada uno de los números de teléfono en su cuenta de ITSP, se deben seguir los siguientes pasos para agregar la ruta entrante (por ejemplo, en la figura esta para el número telefónico 442039181395):
1. Ingrese a  PBX Configuration 
2. Seleccionar Inbound Routes. 
3. Haga clic en el Add Inbound Routebotón 
4. Ingrese el número de teléfono en el campo Description y en el campo DID Number. 
5. Establezca el destino deseado de la lista desplegable en set destination (por ejemplo, elijan una extensión que tengan arriba en un softphone o teléfono IP) 
6. Haga clic en el Submit

Realice llamadas desde su Celular hacia  el o los números de teléfono en su cuenta de ITSP para los que definió una ruta de entrada y confirme que está recibiendo las llamadas en el destino que eligieron.

*Evidencia 3*: Tomen una foto o imagen que dé cuenta de que están recibiendo llamadas desde la red pública telefónica.

