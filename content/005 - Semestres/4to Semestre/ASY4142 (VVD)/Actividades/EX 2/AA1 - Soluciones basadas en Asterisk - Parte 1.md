# Info

Descripcion: implemente una interfaz gráfica Web, como Issabel, para administrar una solución de comunicaciones unificadas de voz y video basada en Asterisk, junto con usar el panel de configuración de Issabel para implementar terminales (end-points) de comunicaciones IP con protocolos VoIP SIP y IAX2.

Instrucciones
1. Los estudiantes realizarán la instalación de una versión de Issabel en una máquina virtual
2. Una vez creada la máquina virtual, con ello habilitarán un servidor de comunicaciones unificadas de voz y video, para esto definirán en Issabel:
	- El direccionamiento IP en su servidor DHCP
	- Crearán diferentes tipos de extensiones SIP y IAX2.
	- Utilizarán diferentes software de terminales (softphones) para comunicarse.

# Actividad

Materiales
- 1 ISO de Issabel (Descargala desde [Sourceforge - IssabelPBX - Issabel](https://sourceforge.net/projects/issabelpbx/files/)
- Softphones, uno SIP yotro  IAX2, instalados en los PCs (X-Lite, Zoiper, 3CX, u otro)
- 2 teléfonos IP SIP compatibles con Asterisk (Cisco Linksys, Digium, Grandstrem, u otros) por grupo.
- 1 router WiFi con un Switch de 4 puertos LAN más 1 WAN (o Switch de 8 o más puertos)
- 4 cables de red Ethernet TIA/ANSI 568.B (aa o bb)

Topologia
- PC1 (Issabel + Softphones) -> Switch
- PC2 (Softphones) -> Switch
- Switch -> Internet

Red de trabajo
- Desde el PC 2 ingrese al router WiFi y confirme que esté activado el servidor DHCP sobre las interfaces Ethernet donde están los PCs y que la conexión a Internet este disponible y habilitada en la interfaz Ethernet que conecte a la red de DUOC de su laboratorio.
- En el router WiFi defina un SSID:Grupo-x, donde x es su grupo dentro del laboratorio.
- Si utiliza un Router Mikrotik chequee que el DHCP este activado en la red Interna y no genere IPs para elementos de la red DUOC.

**Instalacion de Issabel**

Cree una nueva máquina virtual en VirtualBox (PC1)
- Definiremos esta nueva máquina virtual con al menos: 1GB de RAM y una CPU de al menos 2 núcleos.
- Definimos un disco duro virtual de tamaño fijo, podemos asignarle por ejemplo 10GB
- Ve a "Configuracion" > "Almacenamiento" y agrega la ISO de Issabel

Aceptamos e iniciamos la máquina virtual. Comenzará la instalación de Issabel. 

**Configuración de la Instalación de Issabel**

Una vez que llegue al menú de selección de opciones de instalación, en esta ocasión elija la que está marcada por default.

Luego de la ejecución de varios comandos de instalación, llegaremos a la pagina de opciones de Instalación de Issabel:

Aquí, antes de proseguir, debe habilitar todas las opciones de acuerdo a sus sistema, es decir, ajuste la fecha y hora, el teclado, el origen del software  y el destino de la instalación (que debe ser el disco virtual), luego selecciones comenzar instalación.

Finalmente, en seguridad deberá elegir la password para el usuario root. Cree clave fácil de recordar, por ejemplo, password: `duoc1234`.

Luego acepte para continuar.

Le solicitará una password para la base de dato, es recomendable dar la misma que le dio al usuario root: `duoc1234`

Luego le solicita crear la passwor del usuario “Admin”, que es la clave con la cual ingresará a la interfaz gráfica de Issabel. Dele una simple, por ejemplo, use la misma anterior.

Una vez terminado, nos pedirá un user y password, que corresponde a usuario root y la password que le colocó a este usuario.

Luego de darnos la bienvenida (“Welcome”) y mensajes que nos invitan al acceso web, figura la IP con que quedó el Server. Lo cual debemos modificar en base a lo que es válido en la red que vamos a definir.

Lo primero, vamos a configuración y en red dejamos a la máquina virtual en Adaptador puente

Conecte el PC que tiene el Server Issabel a uno de los puertos LAN del Router WiFi. Chequee previamente que el Router tiene activado en servidor DHCP, por ejemplo, defina una red privada en 192.168.1.0/24. 

Luego, actualizamos la IP en Issabel, vía comando Linux, o bien desconectando y conectando el adaptador de red

Chequee que el Server Issabel ha tomado IP desde el DHCP del router WiFi con `ifconfig`

Conecte otro PC al Switch del router WiFi, espere que tome IP y luego habrá Google Chrome, e ingrese la IP que tomó el Server Issabel como URL (en el ejemplo de la figura 192.168.1.100), confirme el acceso no seguro:

Ingresa con las credenciales creadas anteriormente
- User: `admin`
- Pass: `duoc1234`

Finalmente, con esto ha concluído la instalación de Issabel, al llegar al Panel de Programación Web:

Crea una Evidencia con el panel de administracion web abierto

**Configurando Extensiones de Asterisk sobre Issabel**

Para poder levantar equipos terminales (Teléfonos IP, Softphones) en el Panel Issabel vamos al Menú PXB y dentro de el a PBX Configuration (ver en el listado, dentro de ellos esta la opción Extensions, que cuando ingresamos a PBX Configuration carga automáticamente)

Revisa el listado de posibles "Devices" que podemos programar: SIP, IAX2

Tomaremos como ejemplo la creacion de un anexo SIP y deberan crear otro SIP y dos IAX2

Seleccionamos un dispositivo SIP Generico y nos da la opciones de programacion de este dispositivo

Aqui User Extension es el numero de la extension, Por Ejemplo, coloque numero 1000 y en Display Name, un nombre cualquiera.

Luego, baje hasta "secret" que es la clave de validacion del dispositivo. Agregue una clave simple, por ejemplo, 12345abc (minimo de 8 digitos alfanumericos)

Podemos activar el idioma español para las grabaciones del sistema asociadas con este anexo, para ello en "Language" debemos agregar la opción: "es"

Activa el buzón de Voz para este anexo, cambiando en Status por enable y colocando una clave numérica

Finalmente, vamos al final del listado y presionamos el botón "Summit" (Enviar), con lo cual aparecerá lo siguiente

Fíjese que en el costado derecho superior aparece la extensión que creamos. Pero, aún no se aplica esto a la configuración que esta corriendo en Asterisk, para ello, debe presionar el botón en la barra rosada que dice “Apply Change”.

**Tarea**

Creen 1 anexo SIP (número 1002), de la misma forma que el anterior, y además, creen dos extensiones o anexos IAX2, el 1003 y 1004, considerando las mismas condiciones que nos anteriores.

La evidencia es tomar una foto de los 4 anexos (costado menu derecho)

**Levantando End-Points con Software (terminales Softphones)**

> [!TIP] Ayuda al profe
> Para esta parte se debe apoyar en la guía del Profesor quien deberá orientar el trabajo con las alternativas de terminales o dispositivos disponibles en el laboratorio de su Sede.

Activemos las extensiones creadas en dispositivos de comunicación. Tienes 2 opciones

a) Softphones En el PC que conectó al Router WiFi (desde donde programó Issabel)

Cargue o abra un software que imita a un teléfono IP (Softphone). En este caso, puede probar con un Softphone SIP como X-Lite, o el que Ud. disponga en su PC

El X-Lite es un Softphone SIP, podemos cargar aquí el primer anexo. Para ello, considere como user name al número de anexo, la password, la password de la extensión, y el dominio o server (Domain) la IP del Server Issabel.

b) Smartphone con Softphone

Cómo estamos usando un router WiFi, baje una Apps de un Softphone en su Smartphone, por ejemplo Zoiper, que permite trabajar tanto con extensiones SIP como IAX2: 
 
Conectese a la conexión WiFi del router donde coenctó el Server. Active una cuenta de las que creo en Issabel en el Softphone. Acá los datos son los mismos, es decir, el username es el número de anexo, el proxy sip es la IP del Issabel, y la password es la que colocó en la extensión de Issabel.

**Tarea**

Conecte otro PC al Router, cargue en el un softphone con alguna extensión que le quede disponible. Realice llamadas entre los softphones y entre ellos y los Smartphone (si le faltan extensiones cree más, tal como ya lo hiso).

**Cierre de la Actividad**

Al finalizar la actividad, respalde su trabajo, de forma de volver a reutilizar su PBX-IP Issabel en las próximas experiencias. 

Para ello siga los siguientes pasos:
- Apague la Maquina Virtual
- Dentro del Menú de VirtualBox vaya a Exportar servicio virtualizado
- Seleccione de la Lista el nombre de su máquina virtual
- Cambien la ruta de descarga hacia una carpeta personalizada para su grupo en el Drive D del PC de laboratorio. El archivo tendrá extensión .ova
- Este proceso puede durar varios minutos
- Si tienes una pendrive con 4 GB libres puedes respaldarlo allí

