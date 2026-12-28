# Info

Prueba de [[005 - Semestres/5to Semestre/CSY5122 (SRC)/CSY5122 (SRC)|CSY5122 (SRC)]]

## Topologia
![500](https://slink.proxylivy.work/image/0df67766-cc6c-4318-93f6-6543c6e31486.png)

Objetivo: Configurar seguridad en routers, la autenticación de credenciales, y filtraje basado en ACL y zonas para generar seguridad en redes LAN y WAN.

## Contexto

La empresa la “SEGURIDAD S.A” ha solicitado asesoría externa para implementar una infraestructura de red con equipamiento de conectividad, donde el principal enfoque está orientado a la seguridad de redes. Para lo cual, ha recaído a usted la misión de implementar esta red, desde el enrutamiento básico y avanzado, como también los componentes de seguridad basados en AAA y la implementación de un firewall basado en zonas, basados en el Cisco IOS correspondiente.

## Requerimientos

**1. Administración de Protocolos de Enrutamiento IGP**
- Habilitar protocolo estado de enlace multiárea en IPv4/IPv6, según áreas propuestas. Procure configurar interfaces pasivas según corresponda. 
- Habilitar NAT con sobrecarga donde PC y Servidor salgan traducido por IP pública. Esta debe ser mediante una sóla regla. 
- Implementar ruta por defecto a nivel de IPv4 de equipo de borde hacia el ISP. En cambio para IPv6 debe garantizar el retorno desde el ISP. 
- Comprobar acceso a Internet a nivel IPv4/IPv6. 
- Comprobar conectividad completa y traducción de IPv4 con NAT. Generar captura de pantalla con evidencia requerida. 

**2. Configuración de Administración Segura en Routers**
- En cada router cree una cuenta con nivel de privilegio 15, con el nombre del equipo y password seguridad 
- Permitir acceso por telnet en R3, mediante AAA de manera local. 
- En router R1, cree un usuario con nivel de privilegio 4. Las credenciales será USER4 y password seguridad4. Debe permitir acceder a revisar características de hardware y software del router, verificar la RIB, tabla ARP y tabla de traducciones de IP.
- En router R3, cree una vista VISTA-PRUEBA con password seguridad5, donde permita verificar las características de capa 2 de una interfaz en un router, verificar las características de capa 3 de una interfaz de un router, tabla topológica de EIGRP y LSDB de OSPF.

**3. Monitorización de Equipos de Red**
- Habilite Syslog en todos los routers. Capture todos los mensajes syslogs desde el nivel 6. Los mensajes deben verse reflejados en el programa TFTPD64. Generar una captura de pantalla con los eventos generados de todos los routers de la topología. 
- Habilite servidor Radius, donde el router R3 deben autenticarse en el servidor. En caso de falla, la autenticación debe validarse automáticamente con el equipo. Crear las cuentas de nivel de privilegio creada anteriormente. Generar una captura de pantalla que evidencia autenticación exitosa y fallida.

**4. Filtraje de Datos**
- En R4, implemente firewall basado en zonas (ZPF) , definiendo las zonas propuestas. 
- Configurar una clase para el tráfico HTTP y DNS. 
- Configurar una clase para permitir que el PC pueda llegar al resto de la topología y redes externas. 
- Debe ser inspeccionado el tráfico que va desde PC hacia servidor, para que sean respondidas las consultas de DNS `www.duoc.cl` y `www.prueba1.cl`
- Debe ser permitido el tráfico que circula desde el PC hacia redes externas.

## R1
```
enable
config t
ipv6 unicast-routing
router ospf 1
router-id 1.1.1.1
network 192.168.21.0 255.255.255.0 area 0
network 192.168.32.0 255.255.255.0 area 0
default-information originate
exit
!
ipv6 router ospf 1
router-id 1.1.1.1
default-information originate
exit
int s1/1
ipv6 ospf 1 area 0
exit
!
ip route 0.0.0.0 0.0.0.0 219.50.0.2
ipv6 route ::/0 3001:ACAD:ACAD:209::2
!
username R1 privilege 15 secret seguridad
username USER4 privilege 4 secret seguridad4
privilege exec level 2 show version
privilege exec level 2 show
privilege exec level 2 show address
privilege exec level 2 show ip
privilege exec level 2 show int
privilege exec level 2 no
privilege exec level 2 show arp
privilege exec level 2 show mac
!
```

## R2
```
enable
config t
router ospf 1
router-id 2.2.2.2
network 192.168.21.0 255.255.255.0 area 0
network 192.168.32.0 255.255.255.0 area 0
exit
ipv6 unicast-routing
ipv6 router ospf 1
router-id 2.2.2.2
exit
int s1/1
ipv6 ospf 1 area 0
exit
int s1/0
ipv6 ospf 1 area 0
```

## R3
```
enable
config t
router ospf 1
router-id 3.3.3.3
network 192.168.32.0 255.255.255.0 area 0
network 192.168.21.0 255.255.255.0 area 0
network 192.168.43.0 255.255.255.0 area 1
network 192.168.45.0 255.255.255.0 area 1
network 192.168.44.0 255.255.255.0 area 1
passive-interface e0/0
exit
ipv6 unicast-routing
ipv6 router ospf 1
router-id 3.3.3.3
passive-interface e0/0
exit
int s1/1
ipv6 ospf 1 area 0
exit
int s1/0
ipv6 ospf 1 area 0
exit
line console 0
login local
exit
username R3 privilege 15 secret seguridad
aaa new-model
radius-server host 192.168.56.102 auth-port 1812 acct-port 1813 key WinRadius
radius-server host 192.168.56.102 auth-port 1812 acct-port 1813 key WinRadius
aaa authentication login default group radius local-case
enable secret seguridad5
parser view VISTA-PRUEBA
secret seguridad5
commands exec include show ip
commands exec include show int
commands exec include configure terminal
commands exec include show ip ospf database
commands exec include show ip eigrp topology
end
```

## R4
```
enable
config t
router ospf 1
router-id 4.4.4.4
network 192.168.43.0 255.255.255.0 area 1
network 192.168.45.0 255.255.255.0 area 1
network 192.168.44.0 255.255.255.0 area 1
exit
ipv6 unicast-routing
ipv6 router ospf 1
router-id 4.4.4.4
exit
int range e0/1-2
ipv6 ospf 1 area 1
exit
int s1/1
ipv6 ospf 1 area 0
end
```

## ISP
```
enable
config t
ipv6 unicast-routing
ip route 0.0.0.0 0.0.0.0 219.50.0.1
ipv6 route ::/0 3001:ACAD:ACAD:209::1
end
```

# Evidencia

Ping desde la loopback al PC
![](https://slink.proxylivy.work/image/6f459c6d-a95d-4a0d-810c-99511d6e1e0e.png)