# Info

Descripcion: deberán realizar una serie de tareas en una máquina Linux con Iptables

Deberas utilizar 2 VMs
- Linux - Ubuntu
- Windows IE8 - Win7

# Actividades

**Preparación del Laboratorio**

Inicie la máquina virtual Ubuntu con 3 adaptadores como interfaces de red:
- Interfaz 1 en modo NAT
- Interfaz 2 en modo Host-Only
- Interfaz 3 en modo red interna
	- Nombre: inet (Debe tener el mismo nombre en ambos VMs)

Una vez levantada la máquina confirme que tiene instalada las tres interfaces y configúrelas según el ejemplo: `ip a` (Recomiendo utilizar `ip -br a`)
```
ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0             UP             10.0.2.15/24
eth1             UP             192.168.56.111/24
eth2             UP             
```

La interfaz eth0 corresponde al adaptador NAT y la iip se obtiene por DHCP, la interface eth1 corresponde al adaptador sólo anfitrión y también obtiene ip por DHCP. En caso de que alguna de estas interfaces no obtenga IP utilice el comando dhclient eth0 o dhclient eth1, para solicitar IP.

Configure la interfaz de red interna en el eth2 con la dirección IP `192.168.100.1/24` (Utilizando `nmtui` o el editor de interfaces por GUI)

Confirme la configuración con los comandos: `ip a` (Utiliza mejor `ip -br a`)
```
ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128 
eth0             UP             10.0.2.15/24
eth1             UP             192.168.56.111/24
eth2             UP             192.168.100.1/24
```

Visualice las reglas de Iptables con el comando: `iptables -L`
```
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
- `sudo iptables -P INPUT DROP`
- `sudo iptables -P FORWARD DROP`
- `sudo iptables -P OUTPUT DROP`
- `sudo iptables -x`

Compruebe el resultado con el comando: `iptables -L`
```
Chain INPUT (policy DROP)
target     prot opt source               destination

Chain FORWARD (policy DROP)
target     prot opt source               destination

Chain OUTPUT (policy DROP)
target     prot opt source               destination
```

Levante la maquina Windows 7 y configure su interfaz de red en modo red interna, el nombre de la red interna debe ser igual al levantado el Kali Linux

Configure el direccionamiento IP de Windows según la imagen, el gateway debe ser la IP de Kali en eth2:
- IP address: 192.168.100.200
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.100.1

El diagrama de red configurado será el siguiente:
![](https://slink.proxylivy.work/image/2de72d96-15f6-4524-b7d7-8464f3d9e6cd.png)

Realice un ping permanente desde el servidor Windows 7 hacia el computador anfitrión ¿cuál fue la respuesta? ¿Por qué?

**Conexión hacia Internet desde red interna**

Habilitar routing en el servidor IPTables editando el archivo mostrado en la imagen y reemplazando el 0 que contiene por 1:
```
sudo cat /proc/sys/net/ipv4/ip_forward
1
```

Configure el enmascaramiento NAT
- `sudo iptables -t nat -A POSTROUTING -s 192.168.100.0/24 -o eth0 -j MASQUERADE`

y compruebe el resultado: `sudo iptables -t nat -L`
```
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination         

Chain INPUT (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination         
MASQUERADE  all  --  192.168.100.0/24     anywhere
```

Cree la regla para permitir el tráfico vía icmp hacia la dirección IP del PC anfitrión
- `sudo iptables -A FORWARD -p icmp -j ACCEPT`

Y comprueba la acción a través de un ping permanente desde su máquina virtual Windows 7:
- `C:\Users\IEUser>ping -t 8.8.8.8`
```
pinging 8.8.8.8 with 32 bytes of data:
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Request timed out.
Reply from 8.8.8.8: bytes=32 time=9ms TTL=113
Reply from 8.8.8.8: bytes=32 time=6ms TTL=113
Reply from 8.8.8.8: bytes=32 time=7ms TTL=113
Reply from 8.8.8.8: bytes=32 time=7ms TTL=113
Reply from 8.8.8.8: bytes=32 time=7ms TTL=113
Reply from 8.8.8.8: bytes=32 time=8ms TTL=113
Reply from 8.8.8.8: bytes=32 time=6ms TTL=113
```

Compruebe la operación NAT con el comando tcpdump
- `tcpdump -i eth0 -p icmp`
```
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
15:10:50.007508 IP 10.0.2.15 > 8.8.8.8: ICMP echo request, id 1, seq 51, length 40
15:10:50.007647 IP 8.8.8.8 > 10.0.2.15: ICMP echo reply, id 1, seq 51, length 40
15:10:51.007508 IP 10.0.2.15 > 8.8.8.8: ICMP echo request, id 1, seq 52, length 40
15:10:51.007647 IP 8.8.8.8 > 10.0.2.15: ICMP echo reply, id 1, seq 52, length 40
15:10:52.007508 IP 10.0.2.15 > 8.8.8.8: ICMP echo request, id 1, seq 53, length 40
15:10:52.007647 IP 8.8.8.8 > 10.0.2.15: ICMP echo reply, id 1, seq 53, length 40
```

Ahora con
- `tcpdump -i eth2 -p icmp`
```
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
15:12:23.294228 IP 192.168.100.200 > 8.8.8.8: ICMP echo request, id 1, seq 81, length 40
15:12:23.301541 IP 8.8.8.8 > 192.168.100.200: ICMP echo reply, id 1, seq 81, length 40
15:12:24.294228 IP 192.168.100.200 > 8.8.8.8: ICMP echo request, id 1, seq 82, length 40
15:12:24.301541 IP 8.8.8.8 > 192.168.100.200: ICMP echo reply, id 1, seq 82, length 40
15:12:25.294228 IP 192.168.100.200 > 8.8.8.8: ICMP echo request, id 1, seq 83, length 40
15:12:25.301541 IP 8.8.8.8 > 192.168.100.200: ICMP echo reply, id 1, seq 83, length 40
```

**Conexión a servicios Internos**

Levante el servidor Ubuntu con la interfaz de red en modo Puente o Nat e instale servidor web apache.
- `sudo apt-get install apache2`

Una vez instalado apache, configure la interfaz de red en modo solo anfitrión con los siguientes parámetros:
- IP: `192.168.56.200`
- Mask: `255.255.255.0`
- Gateway: IP IPtables eth1 (en este caso "`192.168.56.111`")

Agregue una regla NAT para que el servidor Ubuntu también tenga acceso a internet:
- `sudo iptables -t nat -A POSTROUTING -s 192.168.56.0/24 -o eth0 -j MASQUERADE`

Verifique el servidor web este corriendo y acceda desde el mismo servidor Ubuntu
- `systemctl status apache2`
- Abre la IP en el navegador: `192.168.56.200`

Configure la regla de NAT para el acceso al servidor WEB (De igual forma, La IP 172.24.100.200 se utiliza en este ejemplo como la IP pública del servidor WEB)
- `iptables -t nat -I PREROUTING –d 172.24.100.200 -j DNAT --to-destination 192.168.56.200`

Y revisa que tal se ve: `sudo iptables -t nat -L`
```
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination         
DNAT       all  --  anywhere             172.24.100.200         to:192.168.56.200

Chain INPUT (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination         
MASQUERADE  all  --  192.168.100.0/24     anywhere
MASQUERADE  all  --  192.168.56.0/24      anywhere
```

Configure la regla de seguridad para permitir el tráfico WEB hacia el servidor Ubuntu
- `iptables –A FORWARD –p tcp –dport 80 –j ACCEPT`

Revisa con: `sudo iptables -L`
```
Chain INPUT (policy DROP)
target     prot opt source               destination

Chain FORWARD (policy DROP)
target     prot opt source               destination
ACCEPT     icmp --  anywhere             anywhere
ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:http

Chain OUTPUT (policy DROP)
target     prot opt source               destination
```

Compruebe el resultado conectándose vía WEB desde su computador Windows 7.
- Accede a la IP: `172.24.100.200`

Es normal no poder acceder todavía, esto debido a que necesitamos una regla en la cadena FORWARD para permitir el retorno de las conexiones ya establecidas (que la respuesta pueda regresar), agregue la regla a continuación y verifique nuevamente la página:
- `sudo iptables -A FORWARD -m state --state ESTABLISHED -j ACCEPT`

Revisa con `sudo iptables -L`
```
Chain INPUT (policy DROP)
target     prot opt source               destination

Chain FORWARD (policy DROP)
target     prot opt source               destination
ACCEPT     icmp --  anywhere             anywhere
ACCEPT     tcp  --  anywhere             anywhere             tcp dpt:http
ACCEPT     all  --  anywhere             anywhere             state ESTABLISHED

Chain OUTPUT (policy DROP)
target     prot opt source               destination
```

Ahora si accedes desde Windows otra vez, podras ver que esta funcionando
- Accede a: `172.24.100.200`

**Desafio**

Levante algún otro servicio en el servidor Ubuntu y permita su conexión desde Windows 7
