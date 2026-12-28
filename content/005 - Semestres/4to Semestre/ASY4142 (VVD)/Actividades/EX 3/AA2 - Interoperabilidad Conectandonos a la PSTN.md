# Info

Descripcion: Implementar una solución de conexión a la red de telefonía pública, fija o móvil, que permita a una central PBX-IP Issabel transitar llamadas telefónicas con estas redes. Donde deberás usar recursos asociados con Issabel, como tarjetas o dispositivos Gateway de voz, junto con habilitar conexión a terminales telefónicos analógicos como FAX o teléfono análogo.

> [!IMPORTANT]
> - En esta Actividad se presentan trabajos asociadas a hardware Digium indicado en Estándar de Escuela para la Asignatura.  
> - En el caso de no contar con estos recursos en su Sede (tarjetas y módulos Digium y PCs con PCI disponibles), en dicho caso, la Actividad el Docente la puede reorientar con el uso gateways VoIP como Celulinks o ATA que permitan la conexión con red pública telefónica.

Materiales
- Imagen exportada de Issabel de la clase pasada por grupo de trabajo.
- 1 PC o Server, con función de virtualización activada y con VirtualBox (o VmWare) instalado, como módulos PCI / PCI express disponible.
- Tarjeta Digium A4/A ó A4/B Analogic, con al menos un módulo FXO y un módulo FXS. (esta tarjeta debe estar relacionada con el tipo de PCI disponible el el Server, por ejemplo, la tarjeta A4/B es para PCI Express, siendo necesario que el PC server cuente con esta interfaz de conexión disponible)
- Pulsera antiestática
- 1 Teléfono Análogo
- 1 línea análoga de algún proveedor de telefonía pública (PSTN)
- 1 PC con tarjeta de red y Windows y Google Chrome instalados
- 2 teléfonos IP SIP compatibles con Asterisk (Cisco Linksys, Digium, Grandstrem, u otros) por grupo.
- 1 router WiFi con un Switch de 4 puertos LAN más 1 WAN
- 4 cables de red Ethernet TIA/ANSI 568.B (aa o bb)

**Instalando Hardware conexión a PSTN**

**1. Tarjetas Digium A4/A ó A4/B**

Instalaremos una tarjeta A4/A o A4/B con un módulo FXO (Rojo) (para contar con un canal telefónico análogo para llamar o recibir llamadas desde o hacia la PSTN) y un Módulo FXS (Verde) (para usar con un teléfono análogo o con un FAX).

1. Colóquese la pulsera antiestática e Instale los módulos en la tarjeta Digium (anote la posición en que las colocó)
2. Apague y desconecte de la energía eléctrica el PC Server
3. Abra el PC Server e y con la pulsera antiestática conectada a masa del server, instale la tarjeta Digium en el slot PCI disponible. Conecte el conector de energía a la tarjeta y el conector de audio.
4. Cierre el PC server y ubíquelo en un lugar estable para poder usarlo.
5. Encienda el PC Server y arranque Issabel.
6. Una vez ingresado ya a Issabel, en la línea de comandos ejecute el siguiente comando para ver el tipo de tarjeta:
	- `lspci –n`
	- Observe el identificador de la tarjeta, Chequear valor ID tiene: `d161`
		- Para A4A: `800F`
		- Para A4B: `8010`

*Evidencia 1*: Tome una foto o imagen de los resultados que observan del tipo de tarjeta instalada.

**Visualización de la Tarjeta en Issabel**

Dentro de la Interfaz Web GUI de Issabel, vayan al menú System y dentro de este busque la opción Hardware Detector
- Para comenzar a detectar la tarjeta, simplemente presione el botón: “Detectar Nuevo Hardware”
- Elija la opción “Advanced” y dentro de ella que la detección sobre escriba el archivo chan_dahdi.conf.
- Luego, presione el Botón de “Detect New Hardware”. Una vez finalizada la detección, deberá aparecer en la parte baja la tarjeta detectada con el estado de sus módulos, el cual se describe en la leyenda o cuadro en el costado derecho.

> [!NOTE] Disponibilidad Modulo FXO
> Para que el módulo FXO aparezca en estado detectado y en servicio, debe tener conectada una línea análoga.

Observe los resultados y verifique si se detectaron los 2 módulos que Uds. instalaron, de ser así, tome la evidencia 2

*Evidencia 2*: Tome una foto o imagen de los resultados que obtuvieron con Hardware Detector

> [!WARNING] En caso de error
> En el caso de tener problemas, deberá repetir los pasos previos, primero apagando y desconectando el PC Server.

**Comunicándonos a través de los puertos FXO/FXS**

**1. Puerto FXS**

Este puerto se usa para recibir o generar llamadas en o desde un dispositivo análogo (teléfono análogo o FAX). 

Para ello, debemos crear una extensión Dahdi en: PBX > Extensions , DAHDI Extension, identificando en el campo canal (“channel”), el número del módulo FXS que quedará asociado a este dispositivo

En este ejemplo, se le ha asignado el número de extensión 2007 y el módulo FXS está en la posición 1 de la Tarjeta Digium.

Luego, hacemos clic en “Submit” y aplicamos los cambios. Nuestra extensión está lista, para probar solo tenemos que conectar el teléfono análogo en el puerto físico asociado con el canal (en el ejemplo es el 1) y levantar el auricular y si tenemos tono, hacer una llamada a alguna extensión que este arriba (algún softphone o Teléfono IP), o bien, marquen 1234; si te contesta Allison Smith dándote la bienvenida a Asterisk, todo está bien.

*Evidencia 3*: Tome un pequeño video en que hacen y reciben una llamada en un teléfono análogo conectado al puerto FXS.

**2. Active módulos FXO**

En Issabel ya viene por defecto programada una conexión Trunk (Troncal), que es llamada Channel g0 (Dahdi):

Crear una ruta de salida: debe estar asociada con el Dahdi Channel g0
- en PBX elija “Outbound Routes” y en la parte superior derecha encontrará una que ya existe por default en Issabel  que es: 9_outsite. Elija esta ruta para editarla

Aquí hay que crear los patrones asociados con las combinaciones de números que esta ruta enviará a través del puerto FXO a la PSTN. Por defecto ya viene un patrón creado que es: \_9. 

Donde el 9 es el prefijo (número que no se enviará es sólo para tomar línea) y el “.” Hace match con cualquier número que presionemos después, hasta 15 números.

Puede cambiar este patrón por otros no tan amplio, por ejemplo, sólo para llamadas en Santiago usar el patrón: \_9\[2-8\]XXXXXX 

Ahora, si está en usando una línea que llega a otra PBX que toma línea con 9 puede usar: \_99\[2-8\]XXXXXX y para llamar a los anexos internos de esta PBX el patrón2 puede ser: \_XXXX si los anexos son de 4 dígitos.

Conecte la línea análoga al conector RJ11 que concuerda con la posición del 
Módulo FXO que instaló en la Tarjeta Digium.

Realice llamadas salientes hacia números fijo y celulares. Ajuste los patrones 
de ser necesario.

*Evidencia 4*: Tome un pequeño video en que aparezcan realizando llamadas salientes exitosas hacia número fijos y celulares.

Crear una ruta de entrada:  en PBX elija “Inbound Routes” (Rutas Entrantes) y en la parte superior derecha elija agregar (add) una nueva ruta.
- Dele un nombre, por ejemplo: entrada1-pstn
- Si conoce el número asociada a su línea analógica agréguela como DID (ejemplo: use un patrón \_2235408XX), sino, no agregue DID, ni CID por esta vez.
- Colóquele lenguaje español: language=es (español)
- En “Set Destination” (Establecer destino) elija donde quiere que se reciba la llamada que ingresará por esta ruta. Si esta entrada es la principal de la empresa, debe direccionarla a un IVR, o bien, direccionarlo a una extensión cualquiera, en el ejemplo se deriva a la extensión.
- Para probar, primero elija como destino un número de extensión que tenga arriba en un softphone o teléfono. Realice llamadas hacia el número de la línea que conectó al puerto FXO y verifique si están recibiendo llamadas desde la PSTN.

- *Evidencia 5*: Tome un pequeño video en que aparezcan realizando llamadas entrantes exitosas desde sus celulares hacia números de extensión que esten arriba.