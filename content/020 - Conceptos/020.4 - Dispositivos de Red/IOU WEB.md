# Info

> [!NOTE] Lecturas Recomendadas
> - [Youtube - Rodrigo Rojas Carrasco - Creacion de laboratorios, configuracion de tarjetas de red en IOU WEB](https://youtu.be/lQ_CiVk5-Ss?si=61nwOJbSi6jYgoH0)

Puedes encontrar un resumen sobre la historia en [[800 - Extras/Articulos/Historia de la Emulacion#IOU WEB|Historia de la Emulacion]].

Simplemente es un VM, que tiene una aplicacion ya vieja (fue creada en 2012) para ejecutar binarios de Cisco IOS para hacer topologias de [[020 - Conceptos/020.4 - Dispositivos de Red/Router|Router]] y [[020 - Conceptos/020.4 - Dispositivos de Red/Switch|Switch]], es mas avanzado que PT, aunque menos flexible que EVE-NG.

Para ahorrarte dolores de cabeza, siempre configura la controladora de red, en "Adaptador Puente" y el modo promiscuo en "Permitir todo", asi simplemente funciona y ya esta

Para que escale bien, cada laboratorio debe estar en su carpeta en conjunto con sus anexos (configuraciones extra, imagenes de la topologia, etc)

Para poder copiar las configuraciones de cada Router se usa el comando `copy running-config unix:`

## Creacion de un laboratorio

Se utiliza un archivo llamado "`NETMAP`" que es mapa de la topologia, representado como nodo, y su conexion, nada mas. En este ejemplo, utiliza el nodo "1" conectado al nodo 2, ambos en la puerta "`0/0`"
```
1:0/0 2:0/0
```


### Tarjetas

Esta parte puede parecer un poco complicada al principio, pero una vez que entiendas cómo funciona la numeración, resulta bastante sencilla.

Cada tarjeta dispone de 4 interfaces, cuyos puertos comienzan a numerarse desde 0. La nomenclatura sigue el formato X/Y, donde X identifica el número de la tarjeta e Y identifica el puerto dentro de esa tarjeta.

Por ejemplo, si tenemos una configuración de 2 tarjetas Ethernet y 1 tarjeta Serial, la numeración quedaría de la siguiente manera:
- Tarjeta 0 - Ethernet: de 0/0 a 0/3
	- 0/0: Tarjeta 0 - Puerto 0
	- 0/1: Tarjeta 0 - Puerto 1
	- 0/2: Tarjeta 0 - Puerto 2
	- 0/3: Tarjeta 0 - Puerta 3
- Tarjeta 1 - Ethernet: de 1/0 a 1/3
	- 1/0: Tarjeta 1 - Puerto 0
	- 1/1: Tarjeta 1 - Puerto 1
	- 1/2: Tarjeta 1 - Puerto 2
	- 1/3: Tarjeta 1 - Puerto 3
- Tarjeta 2 - Serial: de 2/0 a 2/3
	- 2/0: Tarjeta 2 - Puerto 0
	- 2/1: Tarjeta 2 - Puerto 1
	- 2/2: Tarjeta 2 - Puerto 2
	- 2/3: Tarjeta 2 - Puerto 3

### Interfaz de Nodos

Luego de escribir el "`NETMAP`" apretar "Aceptar", la aplicacion desplegara un menu para configurar los nodos creados para el laboratorio donde podras configurar
- ID: Los ID del NETMAP (Automatico)
- Name: Nombre para identificarlos
- IOS: Imagen utilizada (Debes cargarlo antes) 
	- Router (L3): "L3 15.7" (`i86bi_LinuxL3-AdvEnterpriseK9-M2_157_3_May_2018.bin`)
	- Switch (L2): " L2 15.2" (`i86bi_linux_l2-adventerprisek9-ms.SSA.high_iron_20190423.bin`)
- RAM: Se mide en MB, se recomienda "`256`"
- NVRAM: Se mide en KB, se recomienda "`128`"
- Eth: Tarjetas Ethernet para el dispositivo, cada 1, significa 4 puertas
- Ser: Tarjetas Seriales para el dispositivo, cada 1, significa 4 puertas, comienza a contar una vez que se acaben las tarjetas Ethernet

### Guardar Config

Para guardar la configuración de un router o switch después de reiniciarlo, primero debemos guardarla en su NVRAM. Para ello, utilizamos el siguiente comando o cualquiera de sus abreviaturas, ya que todos realizan exactamente la misma operación
- `copy running-config startup-config`
- `copy run start` (Forma resumida)
- `wr` (Abreviacion de IOS)

Esto permite almacenar la configuración actual (running-config) como configuración de inicio (startup-config), de modo que el dispositivo pueda recuperarla automáticamente después de un reinicio.

**Sin embargo**, esto no es suficiente para guardar correctamente nuestro laboratorio en IOU Web. También debemos exportar las configuraciones de los dispositivos al sistema de archivos "unix:"

Para ello, ejecutamos el siguiente comando en cada router o switch:
- `copy running-config unix:`
- `copy run unix:`

Una vez realizado este procedimiento en todos los dispositivos (nodos), volvemos a la interfaz gráfica de IOU Web, ingresamos al menú de nuestro laboratorio y seleccionamos el botón:
- `copy all unix:running-config files to database`

Esta operación importa las configuraciones almacenadas en unix: a la base de datos de IOU Web, permitiendo que queden asociadas al laboratorio.

> [!WARNING] Ver que no falle
> Esta operación puede fallar si alguno de los dispositivos no tiene su archivo running-config almacenado en unix:. Por este motivo, se recomienda realizar la importación individualmente, dispositivo por dispositivo, en lugar de utilizar la opción para copiar todos los archivos simultáneamente.

Una vez completados estos pasos, ya puedes apagar los nodos y exportar tu laboratorio. De esta manera, el archivo exportado incluirá tanto la topología como las configuraciones de los dispositivos.

# Aplicaciones
## TFTP64

Un programa desarrollado por Ph. Jounin, el cual nos permite conectarnos a:
- TFTP Server
- TFTP Client
- DHCP Server
- Syslog Server
- Log Viewer

Para la configuracion, Primero, ponle en la pestaña que necesitas

El directorio es: `C:\ProgramFiles\Tftp64`

Server interface: Virtualbox Host-Only Ethernet Adapter

## WinRadius
Se ejecuta como administrador

En la barra superior, "`Settings`" > "`System`" y en las configuraciones, cambiamos `RADIUS IP` por `192.168.56.1`

Luego se pueden crear usuarios en "`Operation`" > "`Add User`"

| Value           | Value  |
| --------------- | ------ |
| User Name       | user01 |
| Password        | cisco  |
| Group           | N/A    |
| Calling Address | N/A    |
## Mecanismo de Conmutacion

Tambien conocido como Conmutacion de Software o ruta lenta, usa CPU en [[020 - Conceptos/020.4 - Dispositivos de Red/Router|Router]] para la conmutacion de paquetes, se ejecuta en el proceso **int_put** en tablas CAM y TCAM

Las tramas de un [[020 - Conceptos/020.4 - Dispositivos de Red/Switch|Switch]] las manda a CAM

## FIB
Sincronizada con la tabla de enrutamiento y contiene la IP ded siguiente salto de cada destino en una red.

## Tabla de Adyacencia
Contiene la IP y MAC de siguiente salto conectadas directamente, ademas de las MAC de salida se sincroniza con tabla ARP y otras tablas de protocolos capa 2.

TO-DO: Representacion de CEF, pasar a Mermaid
![1000](https://slink.proxylivy.work/image/e8cd033e-ea41-4eff-b861-ce18106acac3.png)

## CAM
**C**ontent **A**ddressable **M**emory o "Memoria de Contenido Direccionable", 

dentro de un [[020 - Conceptos/020.4 - Dispositivos de Red/Switch|Switch]] se guarda una "Tabla de Direcciones MAC", las cuales identifican el puerto del switch y las 

Para guiarse usa Tabla de Direcciones MAC, las cuales identifican el puerto del Switch y las VLAN asociadas, ayuda a reducir la inundacion unicast desconocida


!
!
!
Escribe de como funciona cam y de que se encarga realmente
!
!
!

## TCAM
Temporal+CAM, se usa para seguridad como ACL, o prioridad como QoS

![500](https://slink.proxylivy.work/image/00a5b080-a866-4972-85e0-bd5f95623a95.png)

Extra: [Info en Produndidad - Cisco Community](https://community.cisco.com/t5/documentos-routing-y-switching/uso-de-memoria-tcam-y-cam-en-los-routers-y-switchs/ta-p/4536017)

## CEF
**C**isco **E**xpress **F**orwarding, propietario de cisco, es una tabla FIB

# Extra
## Configurar interfaz Duplex (Para que no moleste, se usa half)
```
SW Config# interface [int]
SW Config-if# duplex [half/full]
```
## Permitir ver los cambios en la consola
se configura en el modo Configuracion general (`Config#`), que este desactivado no es un error
```
logging console
```
## Consejos Acelera Terminal
- Desabilita la resolucion DNS para acelerar la CLI
```
no ip domain-lookup
```
- Output completo comando (No apretar espacio para ver mas)
```
terminal lenght 0
```

# Extra
Para crear las imagenes de topologias en red se puede usar Visio + "[Network Topology Icons Web for Visio](https://www.cisco.com/c/en/us/about/brand-center/network-topology-icons.html)" by Cisco.
