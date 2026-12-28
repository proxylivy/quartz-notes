# Info

**Configuración de red de Seguridad con IPTABLES**

Instrucciones
1. Inicie su computador en Windows 7.
2. Inicie la maquina Kali Linux con 3 interfaces de red:
	- Interfaz 1 en modo puente
	- Interfaz 2 en modo anfitrión
	- Interfaz 3 en modo red interna
3. Una vez levantada la máquina confirme que tiene instalada las tres interfaces y configúrelas según el ejemplo:

```
ip -br a

eth0             UP             192.168.0.109/24 
eth1             UP             192.168.56.101/24
eth2             UP             192.168.100.1/24 
```

La interfaz de red interna (eth2) debes configurarla manualmente desde el administrador de redes, o desde la CLI utilizando `nmtui`

Revisa la tabla de enrutamiento del kernel con `netstat -nr`
```
netstat -nr
Kernel IP routing table
Destination     Gateway         Genmask         Flags   MSS Window  irtt Iface
0.0.0.0         192.168.0.1     0.0.0.0         UG       0 0           0 eth0
192.168.0.0     0.0.0.0         255.255.255.0   U        0 0           0 eth0
192.168.56.0    0.0.0.0         255.255.255.0   U        0 0           0 eth1
192.168.100.0   0.0.0.0         255.255.255.0   U        0 0           0 eth2
```

Revisa las reglas de IPtables con `iptables -L`
```
iptables -L
Chain INPUT (policy ACCEPT)
target     prot opt source               destination     

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination     

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination     
```

¿Qué tipo de configuración tiene IPtables?
- R: 

Cambie las cadenas de iptables al modo "denegar todo" con los siguientes comandos:
- `iptables -P INPUT DROP`
- `iptables -P OUTPUT DROP`
- `iptables -P FORWARD DROP`
- `iptables -X`

Comprueba el resultado con el comando `iptables -L`
```
iptables -L
Chain INPUT (policy DROP)
target     prot opt source               destination     

Chain FORWARD (policy DROP)
target     prot opt source               destination     

Chain OUTPUT (policy DROP)
target     prot opt source               destination     
```

Comprueba que el firewall este “cerrado” haciendo un ping desde su máquina host a la interfaz externa de su servidor Kali

Levante la maquina Windows 7 y configure su interfaz de red en modo red interna con la siguiente dirección IP
- IP: 192.168.100.200
- mask: 255.255.255.0
- gateway: 192.168.100.1

Realice un ping permanente desde el servidor Windows 7 hacia el computador 
de su profesor ¿cuál fue la respuesta? ¿Por qué?
- R: 

**Conexión hacia Internet desde red interna**

Habilitar routing en el servidor IPTables con el siguiente comando
```
echo "1" > /proc/sys/net/ipv4/ip_forward
```

Configura NAT Enmascaramiento con el siguiente comando
```
iptables -t nat -A POSTROUTING -s 192.168.100.0/24 -o eth0 -j MASQUERADE
```

Compruebe el resultado con el comando: `iptables -t nat –L`
```
iptables –L -t nat

Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination         

Chain INPUT (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination         
MASQUERADE  all  --  192.168.100.0/24      anywhere            
```

Cree la regla para permitir el tráfico vía icmp hacia la dirección IP del PC de su profesor: `iptables -A FORWARD -p icmp -j ACCEPT`
```
iptables -L

Chain INPUT (policy DROP)
target     prot opt source               destination     

Chain FORWARD (policy DROP)
target     prot opt source               destination     
ACCEPT     icmp  --  anywhere            anywhere

Chain OUTPUT (policy DROP)
target     prot opt source               destination     
ACCEPT     icmp --  anywhere             192.168.100.200
```

Y comprueba la acción a través de un ping permanente desde su máquina virtual Windows 7
```
ping 192.168.0.108 -t
Tiempo de espera agotado para esta solicitud.
Tiempo de espera agotado para esta solicitud.
Tiempo de espera agotado para esta solicitud.
Tiempo de espera agotado para esta solicitud.
Tiempo de espera agotado para esta solicitud.
Tiempo de espera agotado para esta solicitud.
Tiempo de espera agotado para esta solicitud.
Tiempo de espera agotado para esta solicitud.
Respuesta desde 192.168.0.108: bytes=32 tiempo=30ms TTL=127
Respuesta desde 192.168.0.108: bytes=32 tiempo=1ms TTL=127
Respuesta desde 192.168.0.108: bytes=32 tiempo=1ms TTL=127
Respuesta desde 192.168.0.108: bytes=32 tiempo=1ms TTL=127
```

Compruebe la operación NAT con el comando tcpdump con `tcpdump -i eth0 -p icmp`
```
tcpdump -i eth0 -p icmp

tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 65535 bytes
00:29:20.553372 IP 192.168.0.109 > 192.168.0.108: ICMP echo request, id 1...
00:29:20.553996 IP 192.168.0.108 > 192.168.0.109: ICMP echo request, id 1...
```

Prueba ahora con: `tcpdump -i eth2 -p icmp`
```
tcpdump -i eth2 -p icmp

tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 65535 bytes
00:29:26.562423 IP 192.168.100.200 > 192.168.0.108: ICMP echo request, id 1...
00:29:26.563104 IP 192.168.0.108 > 192.168.100.200: ICMP echo request, id 1...
```

**Conexión a servicios DMZ**

Levante el servidor Windows 2008 server con la interfaz de red en modo puente e instale la aplicación FTP Server 3cdaemon

Confirme que el servicio FTP está disponible con su browser local

Cambie la interfaz de red a modo “anfitrión” y configure la interfaz de red con los siguientes parámetros
- IP: 192.168.56.200
- Mask: 255.255.255.0
- Gateway: ip IPtables DMZ

Configure la regla de NAT para el acceso al servidor FTP (Cambia "IP_publica" por dirección IP libre de la red externa)
```
iptables -t nat -I PREROUTING –d [IP_publica] -j DNAT --to-destination 192.168.56.200
```

Revisa con `iptables -L`
```
iptables -L

Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination     
DNAT       all  --  anywhere             192.168.0.200         to:192.168.56.200

Chain INPUT (policy ACCEPT)
target     prot opt source               destination     

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination     

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination     
```

Configure la regla de seguridad para permitir el trafico FTP hacia el servidor de la red DMZ.
```
iptables –A FORWARD –p tcp  –j ACCEPT
```

Y revisa con `iptables -L`
```
iptables -L

Chain INPUT (policy ACCEPT)
target     prot opt source               destination     

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination     
DROP       tcp  --  anywhere             anywhere

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination  
```

En Windows, Agregue una ruta estática en su máquina Windows 7 para enrutar los paquetes hacia la dirección IP pública (En este caso "IP_publica" fue "192.168.0.200" e "IP_ext_FW" fue "192.168.0.109")
```
route add IP_publica mask 255.255.255.255 IP_ext_FW
```

Confirme con el comando `netstat -nr`
```
netstat -nr

Rutas activas:
Destino de red     Mascara de red     Puerta de enlace     Interfaz         Metrica
192.168.0.200     255.255.255.255     192.168.0.109        192.168.0.108         26
```

Compruebe el resultado conectándose vía FTP desde su computador Windows 7.
```
C:\WINDOWS\system32> ftp 192.168.0.200
Conectado a 192.168.0.200
220 3Com 3CDaemon FTP Server Version 2.0
Usuario (192.168.0.200:(none)): anonymous
331 User name ok, need password
Contraseña:
230-The response '' is not valid
230-Next time, please use your email address as password.
230 User logged in
ftp> 
```
