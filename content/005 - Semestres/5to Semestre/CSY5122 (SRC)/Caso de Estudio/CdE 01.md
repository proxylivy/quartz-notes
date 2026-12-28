# Info

Caso de Estudio de [[005 - Semestres/5to Semestre/CSY5122 (SRC)/CSY5122 (SRC)|CSY5122 (SRC)]]

Objetivo: Configurar seguridad en routers, la autenticación de credenciales, y filtraje basado en ACL y zonas para generar seguridad en redes LAN y WAN. 

**Contexto**

La empresa “LA PERA INSEGURA S.A” necesita poder implementar su red a nivel LAN/WAN, por lo cual requiere que un especialista del área de Conectividad y Redes, apoye la labor de implementación de seguridad a nivel de routers, para la creación de vistas, niveles de privilegios, como también las medidas de seguridad que permita un acceso seguro, así como la implementación de un sistema de protección basados en zonas.

**Requerimientos**

**1. Administración de Enrutamiento IGP en IPv4/IPv6**
- Habilitar protocolo de enrutamiento vector distancia y protocolo estado de enlace según lo solicitado.
- Permitir el traspaso de rutas entre protocolos IGP.
- Configurar interfaces pasivas donde corresponda.
- Habilitar PAT donde es solicitado, para que PC de topología salga a red pública.
- Garantizar salida a Internet en ambiente IPv4/IPv6.  

**2. Configuración de Administración Segura en Routers**
- En cada router cree una cuenta con nivel de privilegio 15.
- Permitir acceso por telnet en R2, mediante AAA nombrado.
- En router R1, cree un usuario con nivel de privilegio 2. Debe permitir acceder al comando show running-config, reiniciar el router y poder cambiar el nombre del dispositivo.
- En router R3, cree una vista CASO_1, donde permita verificar el hardware y software del router, poder ver los procesos de la cpu, verificar la memoria flash y poder habilitar los protocolos de enrutamiento. 

**3. Monitorización de Equipos de Red**
- Habilite Syslog en todos los routers. Capture todos los mensajes menos los debug. Los mensajes deben verse reflejados en el programa TFTP64. 
- Habilite servidor Radius, donde todos los routers deben autenticarse en el servidor. En caso de falla, la autenticación debe validarse automáticamente con el equipo. Utilice para autenticar las claves con nivel de privilegio 15 que han sido creada.

**4. Filtraje de Datos**
- PC-PRUEBA no debe tener acceso a Internet mediante IPv6.
- En router R4, implemente ZPF, donde la red 172.16.55.0/24, pueda ser inspeccionado el tráfico para poder llegar hacia otras redes de la topología. Comprobar el funcionamiento el firewall.

**5. Comprobación de Conectividad**
- Compruebe conectividad completa en IPv4/IPv6.
- Comprobar que red PC salga traducido por IP publica a través de Tabla NAT en R1.

## Imagen Topologia
![500](https://slink.proxylivy.work/image/8e3eee5c-28e4-40c5-bf39-585b4d444aeb.png)

> [!TIP] NAT Pegado
> No Hago NAT debido al problema del congelamiento sino ruta estatica

## R1
```
enable
config t
router rip
version 2
no auto-summary
network 172.16.12.0
network 172.16.23.0
default-information originate
exit
ipv6 unicast-routing
ipv6 router rip GPT
exit
int s1/1
ipv6 rip GPT enable
exit
!
ip route 0.0.0.0 0.0.0.0 209.50.0.2
ipv6 route ::/0 3001:ACAD:ACAD:209::2
!
exit
copy running-config unix:
```

## R2
```
enable
config t
router rip
version 2
no auto-summary
network 172.16.12.0
network 172.16.23.0
exit
ipv6 unicast-routing
ipv6 router rip GPT
exit
int s1/1
ipv6 rip GPT enable
exit
int s1/0
ipv6 rip GPT enable
exit
```

### Verificar Rutas RIP R2
```
show ip route rip
show ipv6 route rip
```

## R3
```
enable
config t
router ospf 1
router-id 3.3.3.3
network 172.16.34.0 255.255.255.0 area 0
network 172.16.45.0 255.255.255.0 area 0
network 172.16.55.0 255.255.255.0 area 0
passive-interface e0/0
exit
!
ipv6 unicast-routing
ipv6 router ospf 1
router-id 3.3.3.3
passive-interface e0/0
exit
!
router rip
version 2
no auto-summary
network 172.16.23.0
network 172.16.12.0
passive-interface e0/0
exit
!
ipv6 router rip GPT
exit
!
int s1/0
ipv6 rip GPT enable
exit
int s1/1
ipv6 ospf 1 area 0
exit
!
router ospf 1
redistribute rip subnets
exit
!
router rip
redistribute ospf 1 metric 1
exit
!
ipv6 router ospf 1
redistribute rip GPT include-connected
exit
!
ipv6 router rip GPT
redistribute ospf 1 include-connected metric 1
exit
```

### Revisar Tablas de RIP/OSPF
```
show ip route rip
show ipv6 route rip
```

## R4
```
enable
config t
router ospf 1
router-id 4.4.4.4
network 172.16.34.0 255.255.255.0 area 0
network 172.16.45.0 255.255.255.0 area 0
exit
ipv6 unicast-routing
ipv6 router ospf 1
router-id 4.4.4.4
exit
int s1/1
ipv6 ospf 1 area 0
exit
int s1/2
ipv6 ospf 1 area 0
exit
```

## R5
```
enable
config t
router ospf 1
router-id 5.5.5.5
network 172.16.45.0 255.255.255.0 area 0
network 172.16.34.0 255.255.255.0 area 0
passive-interface e0/1
exit
ipv6 unicast-routing
ipv6 router ospf 1
router-id 5.5.5.5
passive-interface e0/1
exit
int s1/2
ipv6 ospf 1 area 0
```

### Probar ping desde PC
```
enable
ping 8.8.8.8
```

## ISP
```
enable
config t
ipv6 unicast-routing
ip route 0.0.0.0 0.0.0.0 209.50.0.1
ipv6 route ::/0 3001:ACAD:ACAD:209::1
```