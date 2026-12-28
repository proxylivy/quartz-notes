# Info

Descripcion: identifique e implemente funcionalidades de un servicio de telefonía licenciada, tal como es Cisco Unified Communicatios Manager Express (CUCME), conectando teléfonos, segmentado redes, conectando con telefonía tradicional, logrando verificar posibles escenarios con los cual se encontrara en la industria.

# Actividad

**Caso**

La empresa ACME INC tiene dos edificios separados (Casa Matriz y Sucursal). Cada edificio posee un router Cisco 2911, que brindara los servicios de telefonía y enrutamiento. También tiene un Switch Multicapa en cada edificio configurado para manejar paquetes de voz y, finalmente, hay una serie de dispositivos telefónicos. Los dispositivos de teléfono varían, en algunos casos, teléfonos IP, o y los teléfonos por software Cisco IP Communicator, o teléfonos analógicos. Todos los teléfonos deben ser capaces de llamar uno a otro dentro del edificio, y ser capaces de llamar a teléfonos ubicados en el otro edificio.

Trabajará siguiendo los pasos indicados en este documento, completando la configuración e inserción de diversos dispositivos cuando sea necesario. Debe considerar que la parte de enrutamiento la debe realizar de manera adicional.

Topologia

![](https://slink.proxylivy.work/image/a721cd3e-445b-40d0-84a8-e110e1cfb6ec.png)

En Packet Tracer arme la topología en base a la imagen y a la siguiente Tabla:

| Interfaz/Equipo | 2911 (HQ)     | 2911 (BR)     | Switch 0 (HQ) | Switch 1 (BR) |
| --------------- | ------------- | ------------- | ------------- | ------------- |
| Serial 0/0/0    | 2911 (BR)     | 2911 (HQ)     | N/A           | N/A           |
| Gig 0/1         | Switch 0 (HQ) | Switch 1 (BR) | 2911 (HQ)     | 2911 (BR)     |
| Fa 0/2          | N/A           | N/A           | IP Phone 1    | IP Phone 4    |
| Fa 0/3          | N/A           | N/A           | IP Phone 2    | Home VoIP 0   |
| Fa 0/4          | N/A           | N/A           | IP Phone 3    | N/A           |
| Fa 0/5          | N/A           | N/A           | IP Phone 4    | N/A           |

> [!IMPORTANT] Licencia 2911 por defecto
> Los equipos Cisco 2911 por defecto no tienes las funciones de telefonía, se debe cargar la licencia correspondiente.
> ```
> Router(config)# license boot module c2900 technology-package uck9
> ----------
> ACCEPT? [yes/no]: y
> Router(config)# exit
> Router#
> Router# copy running-config startup-config
> Router# reload
> ``` 
> 
> Al cargar la licencia los equipos Cisco 2911 quedan habilitado para los servicios de telefonia y el comando telephony-service se vuelve disponible. 

**Instrucciones**

La Interfaz GigabitEthernet 0/1 debe ir al Switch en cada Sitio. La conexión entre los Routers debe ser por una interfaz serial, la cual debe instalar en los equipos previamente. 

Para resolver el ruteo desde un sitio a otro debe utilizar OSPF. 

En la conexión Serial utilice IP fija de la red 192.168.200.0/30 

## Paso 1

El "Router Casa Matriz" debe ser configurado con DHCP para proveer direccionamiento a cada telefono IP a ser conectado igualmente que a los computadores. Una vez que DHCP está configurado, debe configurar la interface FastEthernet0/2 y asegurarse que el teléfono IP conectado al Switch Multicapa reciba una dirección IP, lo mismo que en su PC.

Para "Router Casa Matriz", aplique la siguiente configuración DHCP:

Cambie la X por el numero de grupo asignado por su Docente.

```
Casa-Matriz>enable
Casa-Matriz#configure terminal
Casa-Matriz(config)#ip dhcp pool Matriz
Casa-Matriz(dhcp-config)#network 10.x.12.0 255.255.255.0
Casa-Matriz(dhcp-config)#default-router 10.X.12.1
Casa-Matriz(dhcp-config)#option 150 ip 10.X.12.1
Casa-Matriz(dhcp-config)#ip dhcp excluded-address 10.x.12.1
Casa-Matriz(config)#interface g0/1
Casa-Matriz(config-if)#ip address 10.x.12.1 255.255.255.0
Casa-Matriz(config-if)#no shutdown
```

Verifique que "IP Phone 1" ha recibido una dirección IP colocando el cursor sobre el teléfono hasta que el resumen de la configuración aparezca.

## Paso 2

Con la finalidad que el “Router Casa Matriz" pueda manejar paquetes de voz, debe configurar los servicios de telefonía del Call Manager Express (CME). Necesita especificar el número máximo de teléfonos que el router soportará y los números para marcar (directorio de números).

Para "Router Casa Matriz" aplique la siguiente configuración:
```
Casa-Matriz(config)#telephony-service
Casa-Matriz(config-telephony)#max-ephones 5
Casa-Matriz(config-telephony)#max-dn 5
Casa-Matriz(config-telephony)#ip source-address 10.x.12.1 port 2000
Casa-Matriz(config-telephony)#auto assign 1 to 5
Casa-Matriz(config-telephony)#create cnf-files
```

## Paso 3

Crearemos 5 números de anexo que se asignaran automáticamente a los teléfonos, tendrá que aplicar la siguiente configuración al "Router Casa Matriz":

```
Casa-Matriz( (config)#ephone-dn 1
Casa-Matriz(config-ephone-dn)#number 1101
Casa-Matriz(config-ephone-dn)#exit
Casa-Matriz( (config)#ephone-dn 2
Casa-Matriz(config-ephone-dn)#number 1201
Casa-Matriz(config-ephone-dn)#exit
Casa-Matriz( (config)#ephone-dn 3
Casa-Matriz(config-ephone-dn)#number 1301
Casa-Matriz(config-ephone-dn)#exit
Casa-Matriz( (config)#ephone-dn 4
Casa-Matriz(config-ephone-dn)#number 1401
Casa-Matriz(config-ephone-dn)#exit
Casa-Matriz( (config)#ephone-dn 5
Casa-Matriz(config-ephone-dn)#number 1501
Casa-Matriz(config-ephone-dn)#exit
```

Asegúrese de que el teléfono IP recibe una "dirección IP" del servidor DHCP del "Router Casa Matriz" y también un "Número de línea". 

Si toda figura ok, nuestros teléfonos debieran aparecer de la siguiente manera

Abre un telefono (IP Phone 1 e IP Phone 3), ve a "GUI" y deberia aparecer un Anexo en la pantalla

Y si abrimos el programa Cisco Ip Communicator en el equipo Laptop PT, también debería aparecer con un numero de anexo asignado. Asegurese de que el equipo cuenta con DHCP.

## Paso 4

Probaremos las llamadas dentro de Casa Matriz, seleccionamos uno de los teléfonos, marcamos uno de los números y damos enter o descolgamos el auricular.

Ejemplo: Llama desde 1301 a 1401

Si tenemos audio lograremos escuchar el ring, para contestar basta con levantar el auricular en el teléfono receptor.

## Paso 5

Por el momento "Router Casa Matriz" y "Router Sucursal" no están conectados. Tendrá que establecer una conexión serial WAN entre los dos routers mediante la conexión de ambas interfaces S0/0/0. 

Configure las IPs mencionadas con anterioridad y a continuación, tendrá que configurar enrutamiento entre los dos routers, recuerde que debe ser OSPF. 
 
Asegúrese de tener conectividad contra el equipo de Sucursal.

Para la siguiente parte levantaremos el servicio de telefonia en Sucursal, la única variación que tendremos son las IPs y números a asignar. 

## Paso 6

El "Router Sucursal debe ser configurado con DHCP para proveer direccionamiento a cada telefono IP a ser conectado igualmente que a los computadores. Una vez que DHCP está configurado, debe configurar la interface FastEthernet0/2 y asegurarse que el teléfono IP conectado al Switch Multicapa reciba una dirección IP, lo mismo que en su PC.

Para "Router Sucursal", aplique la siguiente configuración DHCP:

Cambie la X por el número de grupo asignado por su Docente. 
```
Sucursal>enable
Sucursal#configure terminal
Sucursal(config)#ip dhcp pool Sucursal
Sucursal(dhcp-config)#network 10.x.22.0 255.255.255.0
Sucursal(dhcp-config)#default-router 10.X.22.1
Sucursal(dhcp-config)#option 150 ip 10.X.22.1
Sucursal(dhcp-config)#ip dhcp excluded-address 10.x.22.1
Sucursal(config)#interface g0/1
Sucursal(config-if)#ip address 10.x.22.1 255.255.255.0
Sucursal(config-if)#no shutdown
```

Verifique que "IP Phone 4" ha recibido una dirección IP colocando el cursor sobre el teléfono hasta que el resumen de la configuración aparezca.

## Paso 7

Con la finalidad que el “Router Sucursal" pueda manejar paquetes de voz, debe configurar los servicios de telefonía del Call Manager Express (CME). Necesita especificar el número máximo de teléfonos que el router soportará y los números para marcar (directorio de números). 

Para "Router Sucursal" aplique la siguiente configuración:
```
Sucursal(config)#telephony-service
Sucursal(config-telephony)#max-ephones 5
Sucursal(config-telephony)#max-dn 5
Sucursal(config-telephony)#ip source-address 10.x.22.1 port 2000
Sucursal(config-telephony)#auto assign 1 to 5
Sucursal(config-telephony)#create cnf-files
```

## Paso 8

Crearemos 5 números de anexo que se asignaran automáticamente a los teléfonos, tendrá que aplicar la siguiente configuración al "Router Sucursal":

```
Sucursal( (config)#ephone-dn 1
Sucursal(config-ephone-dn)#number 2101
Sucursal(config-ephone-dn)#exit
Sucursal( (config)#ephone-dn 2
Sucursal(config-ephone-dn)#number 2201
Sucursal(config-ephone-dn)#exit
Sucursal( (config)#ephone-dn 3
Sucursal(config-ephone-dn)#number 2301
Sucursal(config-ephone-dn)#exit
Sucursal( (config)#ephone-dn 4
Sucursal(config-ephone-dn)#number 2401
Sucursal(config-ephone-dn)#exit
Sucursal( (config)#ephone-dn 5
Sucursal(config-ephone-dn)#number 2501
Sucursal(config-ephone-dn)#exit
```

El teléfono IP4 se autorregistrará. Pero nuestro teléfono análogo no. 

## Paso 9

En Sucursal, contamos con un teléfono análogo conectado a través de un dispositivo que convierte de análogo a digital, llamado ATA, la única configuración que requiere es colocar en el campo Server Adress, la IP del Router Sucursal y se registrara, una vez realizado, probar llamadas entre el teléfono IP y el Teléfono Análogo.

## Paso 10

Lo último que nos quedaría por probar, seria las llamadas entre Casa Matriz y Sucursal, para realizar esto, implementaremos un dial-peer, el cual veremos a profundidad en próximas experiencias.

En Casa-Matriz:
```
Casa-Matriz(config)#dial-peer voice 1 voip
Casa-Matriz(config-dial-peer)#destination-pattern 2...
Casa-Matriz(config-dial-peer)#session target ipv4:10.X.22.1
```

En Sucursal:
```
Sucursal(config)#dial-peer voice 1 voip
Sucursal(config-dial-peer)#destination-pattern 1...
Sucursal(config-dial-peer)#session target ipv4:10.X.12.1
```

Una vez realizada dicha configuración, podemos probar las llamadas entre Casa Matriz y Sucursal.

Prueba llamando desde 1201 a 2201 y viceversa

Con eso damos por finalizada la configuración, puede probar agregando mas teléfonos, cambiando valores de máximo de anexos y teléfonos. También puede pasar al modo simulación de Packet Tracer, para verificar como se envían los paquetes de Voz.

# Desarrollo

HQ = HeadQuarter (Casa Matriz)
BR = Branch (Sucursal)

---
> Activando licencia
> Router HQ y Todos los BR
> NOTA: Recuerda agregar la tarjeta HWIC-2T y esperar el tiempo de reload
```
!
enable
conf terminal
license boot module c2900 technology-package uck9
yes
!
do wr
do show license all
do reload
```

---
> HQ-PO
```
!
enable
config terminal
hostname HQ-BR-PO
!
!# Creamos DHCP
!# Se excluyen las ip desde la .1 a la .10
!
ip dhcp excluded-address 10.10.10.1 10.10.10.10
ip dhcp excluded-address 10.10.11.1 10.10.11.10
!
ip dhcp pool HQDATA
network 10.10.10.0 255.255.255.0
default-router 10.10.10.1
exit
!
ip dhcp pool HQVOZ
network 10.10.11.0 255.255.255.0
default-router 10.10.11.1
option 150 ip 10.10.11.1
exit
!
!# Declaramos la IP en las interfaces
interface GigabitEthernet0/1
no shutdown
exit
! 
interface GigabitEthernet0/1.10
encapsulation dot1Q 10
ip address 10.10.10.1 255.255.255.0
exit
!
interface GigabitEthernet0/1.11
encapsulation dot1Q 11
ip address 10.10.11.1 255.255.255.0
exit
!
interface serial 0/0/0
ip address 192.168.50.1 255.255.255.252
clock rate 2000000
no shutdown
exit
!
interface serial 0/0/1
ip address 192.168.53.2 255.255.255.252
no shutdown
exit
!
!# Routing OSPF
router ospf 192
log-adjacency-changes
network 10.10.10.0 0.0.0.255 area 0
network 10.10.11.0 0.0.0.255 area 0
network 192.168.50.0 0.0.0.3 area 0
network 192.168.51.0 0.0.0.3 area 0
network 192.168.52.0 0.0.0.3 area 0
network 192.168.53.0 0.0.0.3 area 0
exit
!
!# Creacion de Telefonos HQ
telephony-service
max-ephones 2
max-dn 2
ip source-address 10.10.11.1 port 2000
auto assign 1 to 2
!
ephone-dn 1
number 1001
!
ephone-dn 2
number 1002
!
exit
telephony-service
create cnf-files
exit
do wr
!
!## DiAL PEERS
!## HQ -> Todos los BR (1000, 2000, 3000, 4000)
!
dial-peer voice 1 voip
destination-pattern 1...
session target ipv4:10.10.11.1
!
dial-peer voice 2 voip
destination-pattern 2...
session target ipv4:20.20.22.1
!
dial-peer voice 3 voip
destination-pattern 3...
session target ipv4:30.30.33.1
!
dial-peer voice 4 voip
destination-pattern 4...
session target ipv4:40.40.44.1
exit
do wr
!
```

---
> Solo BR-PN
```
!
enable
config terminal
hostname BR-PN
!
ip dhcp excluded-address 20.20.20.1 20.20.20.10
ip dhcp excluded-address 20.20.22.1 20.20.22.10
!
ip dhcp pool BRDATA
network 20.20.20.0 255.255.255.0
default-router 20.20.20.1
exit
ip dhcp pool BRVOZ
network 20.20.22.0 255.255.255.0
default-router 20.20.22.1
option 150 ip 20.20.22.1
exit
!
!# Declaramos la IP en las interfaces
interface GigabitEthernet0/1
no shutdown
exit
! 
interface GigabitEthernet0/1.20
encapsulation dot1Q 20
ip address 20.20.20.1 255.255.255.0
exit
!
interface GigabitEthernet0/1.22
encapsulation dot1Q 22
ip address 20.20.22.1 255.255.255.0
exit
!
interface serial 0/0/1
ip address 192.168.50.2 255.255.255.252
no shutdown
exit
!
interface serial 0/0/0
ip address 192.168.51.1 255.255.255.252
clock rate 2000000
no shutdown
exit
!
!# Routing OSPF
router ospf 192
log-adjacency-changes
network 20.20.20.0 0.0.0.255 area 0
network 20.20.22.0 0.0.0.255 area 0
network 192.168.50.0 0.0.0.3 area 0
network 192.168.51.0 0.0.0.3 area 0
network 192.168.52.0 0.0.0.3 area 0
network 192.168.53.0 0.0.0.3 area 0
exit
!# Creacion De Telefonos
telephony-service
max-ephones 3
max-dn 3
ip source-address 20.20.22.1 port 2000
auto assign 1 to 3
!
ephone-dn 1
number 2001
!
ephone-dn 2
number 2002
!
ephone-dn 3
number 2003
exit
telephony-service
create cnf-files
!
!#DiAL PEERS
!# BR-PN -> PO(1000)/PN(2000)/PV(3000)

dial-peer voice 1 voip
destination-pattern 1...
session target ipv4:10.10.11.1
 
dial-peer voice 2 voip
destination-pattern 2...
session target ipv4:20.20.22.1

dial-peer voice 3 voip
destination-pattern 3...
session target ipv4:30.30.33.1
exit
!
telephony-service
create cnf-files
exit
!
do wr
!
```

---
>BR-PV
```
!
enable
config terminal
hostname BR-PV
!
ip dhcp excluded-address 30.30.30.1 30.30.30.10
ip dhcp excluded-address 30.30.33.1 30.30.33.10
!
ip dhcp pool BRDATA
network 30.30.30.0 255.255.255.0
default-router 30.30.30.1
exit
ip dhcp pool BRVOZ
network 30.30.33.0 255.255.255.0
default-router 30.30.33.1
option 150 ip 30.30.33.1
exit
!
!# Declaramos la IP en las interfaces
interface GigabitEthernet0/1
no shutdown
exit
! 
interface GigabitEthernet0/1.30
encapsulation dot1Q 30
ip address 30.30.30.1 255.255.255.0
exit
!
interface GigabitEthernet0/1.33
encapsulation dot1Q 33
ip address 30.30.33.1 255.255.255.0
exit
!
interface serial 0/0/1
ip address 192.168.51.2 255.255.255.252
no shutdown
exit
!
interface serial 0/0/0
ip address 192.168.52.1 255.255.255.252
clock rate 2000000
no shutdown
exit
!
!# Routing OSPF
router ospf 192
log-adjacency-changes
network 30.30.30.0 0.0.0.255 area 0
network 30.30.33.0 0.0.0.255 area 0
network 192.168.50.0 0.0.0.3 area 0
network 192.168.51.0 0.0.0.3 area 0
network 192.168.52.0 0.0.0.3 area 0
network 192.168.53.0 0.0.0.3 area 0
exit
!# Creacion De Telefonos
telephony-service
max-ephones 2
max-dn 2
ip source-address 30.30.33.1 port 2000
auto assign 1 to 2
!
ephone-dn 1
number 3001
!
ephone-dn 2
number 3002
!
exit
telephony-service
create cnf-files
!
!#DiAL PEERS
!# BR-PV -> PO(1000)/PV(3000)/PS(4000)

dial-peer voice 1 voip
destination-pattern 1...
session target ipv4:10.10.11.1

dial-peer voice 3 voip
destination-pattern 3...
session target ipv4:30.30.33.1

dial-peer voice 4 voip
destination-pattern 4...
session target ipv4:40.40.44.1
exit
telephony-service
create cnf-files
exit
!
do wr
!
```

---
>BR-PS
```
!
enable
config terminal
hostname BR-PS
!
ip dhcp excluded-address 40.40.40.1 40.40.40.10
ip dhcp excluded-address 40.40.44.1 40.40.44.10
!
ip dhcp pool BRDATA
network 40.40.40.0 255.255.255.0
default-router 40.40.40.1
exit
ip dhcp pool BRVOZ
network 40.40.44.0 255.255.255.0
default-router 40.40.44.1
option 150 ip 40.40.44.1
exit
!
!# Declaramos la IP en las interfaces
interface GigabitEthernet0/1
no shutdown
exit
! 
interface GigabitEthernet0/1.40
encapsulation dot1Q 40
ip address 40.40.40.1 255.255.255.0
exit
!
interface GigabitEthernet0/1.44
encapsulation dot1Q 44
ip address 40.40.44.1 255.255.255.0
exit
!
interface serial 0/0/1
ip address 192.168.52.2 255.255.255.252
no shutdown
exit
!
interface serial 0/0/0
ip address 192.168.53.1 255.255.255.252
clock rate 2000000
no shutdown
exit
!
!# Routing OSPF
router ospf 192
log-adjacency-changes
network 40.40.40.0 0.0.0.255 area 0
network 40.40.44.0 0.0.0.255 area 0
network 192.168.50.0 0.0.0.3 area 0
network 192.168.51.0 0.0.0.3 area 0
network 192.168.52.0 0.0.0.3 area 0
network 192.168.53.0 0.0.0.3 area 0
exit
!# Creacion De Telefonos
telephony-service
max-ephones 3
max-dn 3
ip source-address 40.40.44.1 port 2000
auto assign 1 to 3
!
ephone-dn 1
number 4001
!
ephone-dn 2
number 4002
!
ephone-dn 3
number 4003
exit
telephony-service
create cnf-files
!
!#DiAL PEERS
!# BR-PS -> PO(1000)/PN(2000)/PS(4000)

dial-peer voice 1 voip
destination-pattern 1...
session target ipv4:10.10.11.1
 
dial-peer voice 2 voip
destination-pattern 2...
session target ipv4:20.20.22.1

dial-peer voice 4 voip
destination-pattern 4...
session target ipv4:40.40.44.1
exit
telephony-service
create cnf-files
exit
do wr
!
```

---
>Declarando TRUNK
>Switch Multicapa SW-HQ-PO
```
!
enable
config terminal
hostname SW-HQ-PO
interface GigabitEthernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 10,11
no shutdown
exit
!#Declarando Accesos
interface FastEthernet0/1
switchport access vlan 10
switchport mode access
switchport nonegotiate
switchport voice vlan 11
exit
!
interface FastEthernet0/2
switchport access vlan 10
switchport mode access
switchport nonegotiate
switchport voice vlan 11
exit
!
do wr
!
```

---
>Declarando TRUNK
>Switch Multicapa SW-BR-PN
```
enable
config terminal
hostname SW-BR-PN
interface GigabitEthernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 20,22
no shutdown
exit
!# Declarando Accesos
interface FastEthernet0/1
switchport access vlan 20
switchport mode access
switchport nonegotiate
switchport voice vlan 22
exit
!
interface FastEthernet0/2
switchport access vlan 20
switchport mode access
switchport nonegotiate
switchport voice vlan 22
exit Switch Multicapa SW-BR-PV
!
do wr
!
```

---
> Declarando Trunk
> Switch Multicapa SW-BR-PV
```
!
enable
config terminal
hostname SW-BR-PV
interface GigabitEthernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 30,33
no shutdown
exit
!# Declarando Accesos
interface FastEthernet0/1
switchport access vlan 30
switchport mode access
switchport nonegotiate
switchport voice vlan 33
exit
!
interface FastEthernet0/2
switchport access vlan 30
switchport mode access
switchport nonegotiate
switchport voice vlan 33
exit
!
do wr
!
```

---
> Declarando Trunk
> Switch Multicapa SW-BR-PS
```
!
enable
config terminal
hostname SW-BR
interface GigabitEthernet0/1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 40,44
no shutdown
exit
!# Declarando Accesos
interface FastEthernet0/1
switchport access vlan 40
switchport mode access
switchport nonegotiate
switchport voice vlan 44
exit
!
interface FastEthernet0/2
switchport access vlan 40
switchport mode access
switchport nonegotiate
switchport voice vlan 44
exit
!
do wr
!
```