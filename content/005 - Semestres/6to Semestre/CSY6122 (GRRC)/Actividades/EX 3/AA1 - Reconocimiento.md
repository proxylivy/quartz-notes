# Info

> [!TIP] Descubrimiento
> Es 2026, y ese sitio lleva muerto mucho tiempo, pero acabo de ver y el siguiente sitio tiene la misma misma IP publica y es el sitio de romutual, que loco: [Altoromutual 2](http://altoro.testfire.net/) o [Altorumual Demo](https://demo.testfire.net/)

**Búsqueda en whois**

Busque información del dominio `duoc.cl` en algún sitio de whois
```
whois duoc.cl
Registrant name: FUNDACION DUOC DE LA PONTIFICIA UNIVERSIDAD CATOLICA DE CHILE  Rep.  Sargent & Krahn
Registrant organisation: 
Registrar name: NIC Chile
Registrar URL: https://www.nic.cl
Creation date: 1996-12-26 13:24:15 CLST
Expiration date: 2028-02-04 13:58:01 CLST
Name server: ns1.p201.dns.oraclecloud.net
Name server: ns2.p201.dns.oraclecloud.net
Name server: ns3.p201.dns.oraclecloud.net
Name server: ns4.p201.dns.oraclecloud.net

%%
%% For communication with domain contacts please use website.
%% See https://www.nic.cl/registry/Whois.do?d=duoc.cl
%%
%% Registry Abuse Contact Email: abuse@nic.cl
%%
```

**Google Hacking (Dorking)**

Use los siguientes dorks para buscar información
- `filetype:xls inurl:”email.xls”`
- `?intitle:index.of?mp3 queen`
- `filetype:sql “MySQL dump” (pass|password|passwd|pwd)`
- `site:gov filetype:doc allintitle:restricted`
- `inurl:”ViewerFrame?Mode=”`

Utilice el sitio [GHDB](https://www.exploit-db.com/google-hacking-database) (Google Hacking Database) para encontrar lo siguiente
- Archivos con contraseñas
- Acceso a Bases de datos
- Sitios con wordpress

**Netcraft**

Busca el sitio web `https://www.duoc.cl` en [Netcraft](https://sitereport.netcraft.com) | [Link](https://sitereport.netcraft.com/?url=http%3A%2F%2Fwww.duoc.cl)

**Shodan**

Conéctese al sitio web de [Shodan](https://www.shodan.io/dashboard)

Busque servidores con el puerto 3389 abierto en chile con `port:3389 country:CL`

Revise los puertos abiertos de algún host

Busque los servidores públicos asociados a un dominio

Haz la siguiente busqueda: `Apache/2.4.43 country:CL`

Haz la siguiente busqueda: `tittle:"IIS Windows Server" country:CL`

Busque cámaras en vivo: `/cgi-bin/guestimage.html`

**Reconocimiento con Kali**

Levante la máquina virtual Kali, con la interfaz de red en modo Red NAT

Configure el teclado en español (Latinoamericano), con el siguiente comando:
```
setxkbmap -layout latam
```

Abra una interfaz de comandos y ejecute lo siguiente:
```
telnet www.altoromutual.com 80

Trying 65.61.137.117
Connected to altoromutual.com.
Escape character is '^]'.
get
HTTP/1.1 400 Bad Request
Content-Type: text/html; charset=us-ascii
Server: Microsoft-HTTPAPI/2.0
Date: Tue, 11 Aug 2015 15:02:41 GMT
Connection: close
Content-Length: 326
```

Repita el mismo ejercicio utilizando la aplicación netcat
```
nc www.altoromutual.com 80
get
HTTP/1.1 400 Bad Request
Content-Type: text/html; charset=us-ascii
Server: Microsoft-HTTPAPI/2.0
Date: Tue, 11 Aug 2015 15:04:59 GMT
Connection: close
Content-Length: 326
```

Repita el mismo ejercicio con la aplicación nmap
```
nmap -sV -O -p 80 www.altoromutual.com

Starting Nmap 6.47 ( htts://nmap.org ) at 2015-08-28 00:14 UTC
Nmap scan report for www.altoromutual.com (65.61.137.117)
Host is up (0.15s latency).
PORT   STATE SERVICE VERSION
80/tcp open  http    Microsoft IIS httpd 8.0
Warning: OSScan results may be unreliable because we could not...
 1 closed port
OS firgerprint not ideal because: Missing a closed TCP port so...
No OS matches for host
Service Info: OS: Windows; CPE: cpe/o:microsoft:windows
```

Repita el mismo ejercicio con la aplicación nikto
```
nikto –h www.altoromutual.com
- Nikto v2.1.6
------------------------------------------------
+ Target IP:         65.61.137.117
+ Target Hostname:   www.altotomutual.com
+ Target Port:       80
+ Start Time:        2015-08-28 00:17:33 (GMT0)
------------------------------------------------
+ Server: Microsoft-IIS/8.0
+ Cookie amSessionId created without the httponly flag
+ Retrieved x-aspnet-version header: 2.0.50727
+ Retrieved x-powered-by header: ASP.NET
```

Repita el ejercicio con la aplicación whatweb
```
whatweb –v www.altoromutual.com
...
Microsoft-IIS
	Description: blablabla
				 homepage: http://iis.net/
	Version    : 8.0

Title -----------------------
	Description: The HTML page title
	String     :
	Altoro Mutual
from page title

X-Powered-By ---------------
	Description: X-Powered-By HTTP header
	String     : ASP.NET (from x-powered-by string)
```

Realice nuevamente la operación con la aplicación CURL
```
curl –v www.altoromutual.com
* Rebuilt URL to: www.altoromutual.com/
*  Trying 65.61.137.117...
* Connected to www.altoromutual.com (65.61.137.117) port 80 (#0)
> GET / HTTP/1.1
> Host: www.altoromutual.com
> User-Agent: curl/7.46.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Cache-Control: no-cache
< Pragma: no-cache
< Content-Length: 9550
< Content-Type: text/html; charset=utf-8
< Expires: -1
< Server: Microsoft-IIS/8.0
< X-AspNet-Version: 2.0.50727
< Set-Cookie: ASP.NET_SessionId=blablabla; path=/; HttpOnly
< Set-Cookie: asmSessionId=12172111111; path=/
< X-Powered-By: ASP.NET
< Date: Fri, 19 Aug 2016 17:17:27 GMT
```

Aplique el siguiente comando para descubrir si el sitio está protegido con algún “Web Application Firewall”
```
wafw00f www.amazon.com

    WAFW00F - Web Application Firewall Detection Tool
    
    By Sandro Gauci && Wendel G. Henrique

Checking http://www.amazon.com
The site http://www.amazon.com is behind a Citrix NetScaler
Number of request: 7
```

**Metasploit**

Inicie la aplicación metasploit en su máquina Kali con el siguiente comando:
```
msfconsole
```

Cargue el módulo auxiliar con el siguiente comando
```
use auxiliary/scanner/http/http_version
```

Ejecute el comando para visualizar los parámetros de configuración
```
show options
```

Configure el host a revisar con el siguiente comando
```
set rhosts www.altoromutual.com
```

Ejecute el módulo auxiliar con el comando
```
run

[*] 65.61.137.117:80 Microsoft-IIS/8.0 ( Powered by ASP.NET, AspNet-Version-2.0.50727 )
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

**Reconocimiento usando workspace**

Inicie la base de datos para trabajo con “workspace”
```
service postgresql start
msfbd init
[i] Database already started
[+] Creating database user 'msf'
[+] Creating databases 'msf'
[+] Creating databases 'msf_test'
[+] Creating configuration file '/usr/share/metasploit-framework/config/databse.yml'
[+] Creating initial database schema
```

Inicie Metasploit y confirme la conexión con la base de datos
```
msfconsole -q

db_status

[*] Connected to msf. Connection type: postgresql
```

Cree un workspace
```
workspace -a company

[*] Added workspace: company
[*] Workspace: company
```

Realice un scan de pruebas a un servidor
```
db_nmap 10.0.2.81

[*] Nmap: Starting Nmap 7.70 ( https://nmap.org ) at 2019-09-25 19:21 UTC
[*] Nmap: Nmap scan report for 10.0.2.81
[*] Nmap: Host is up (0.00034s latency).
[*] Nmap: Not shown: 989 closed ports
[*] Nmap: PORT     STATE SERVICE
[*] Nmap: 21/tcp   open  ftp
[*] Nmap: 22/tcp   open  ssh
[*] Nmap: 80/tcp   open  http
[*] Nmap: 111/tcp  open  rpcbind
[*] Nmap: 139/tcp  open  netbios-ssn
[*] Nmap: 445/tcp  open  microsoft-ds
[*] Nmap: 631/tcp  open  ipp
[*] Nmap: 3306/tcp open  mysql
[*] Nmap: 6667/tcp open  irc
[*] Nmap: 8080/tcp open  http-proxy
[*] Nmap: 8181/tcp open  intermapper
[*] Nmap: MAC Address: 08:00:27:9A:E5:14 (Oracle Virtualbox virtual NIC)
[*] Nmap: Nmap Done: 1 IP address (1 host up) scanned in 6.89 seconds
```

Revisamos el listado de servicios
```
services

Services
========

host        port  proto  name           state  info
----        ----  -----  ----           -----  ----
10.0.2.118  21    tcp    ftp            open
10.0.2.118  22    tcp    ssh            open
10.0.2.118  23    tcp    telnet         open
10.0.2.118  25    tcp    smtp           open
10.0.2.118  53    tcp    domain         open
10.0.2.118  80    tcp    http           open
10.0.2.118  111   tcp    rpcbind        open
10.0.2.118  139   tcp    netbios-ssn    open
10.0.2.118  445   tcp    microsoft-ds   open
10.0.2.118  512   tcp    exec           open
10.0.2.118  513   tcp    login          open
10.0.2.118  514   tcp    shell          open
10.0.2.118  1099  tcp    rmiregistry    open
10.0.2.118  1524  tcp    ingreslock     open
10.0.2.118  2049  tcp    nfs            open
10.0.2.118  2121  tcp    ccproxy-ftp    open
10.0.2.118  3306  tcp    mysql          open
10.0.2.118  5432  tcp    postgresql     open
10.0.2.118  5900  tcp    vnc            open
10.0.2.118  6000  tcp    x11            open
10.0.2.118  6667  tcp    irc            open
10.0.2.118  8009  tcp    ajp13          open
10.0.2.118  8180  tcp    unknown        open
```

Realizamos la revisión de servicios con el detalle de las aplicaciones
```
db_nmap 10.0.2.118 -sV

[*] Nmap: Starting Nmap 7.80 ( https://nmap.org ) at 2020-04-13 22:10 UTC
[*] Nmap: Nmap scan report for 10.0.2.81
[*] Nmap: Host is up (0.00016s latency).
[*] Nmap: Not shown: 977 closed ports
[*] Nmap: PORT     STATE SERVICE        VERSION
[*] Nmap: 21/tcp   open  ftp            vsftd 2.3.4
[*] Nmap: 22/tcp   open  ssh            OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
[*] Nmap: 23/tcp   open  telnet         Linux Telnetd
[*] Nmap: 25/tcp   open  smtp           Postfix smtpd
[*] Nmap: 53/tcp   open  domain         ISC BIND 9.4.2
[*] Nmap: 80/tcp   open  http           Apache httpd 2.2.8 ((Ubuntu) DAV/2)
[*] Nmap: 111/tcp  open  rpcbind        2 (RPC #100000)
[*] Nmap: 139/tcp  open  netbios-ssn    Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
[*] Nmap: 445/tcp  open  microsoft-ds   Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
[*] Nmap: 512/tcp  open  exec           netkit-rsh rexecd
[*] Nmap: 513/tcp  open  login
[*] Nmap: 514/tcp  open  tcpwrapped
[*] Nmap: 1099/tcp open  java-rmi       GNU Classpath grmiregistry
[*] Nmap: 1524/tcp open  bindshell      Metasploitable root shell
[*] Nmap: 2049/tcp open  nfs            2-4 (RCP #100003)
[*] Nmap: 2121/tcp open  ftp            ProFTPD 1.3.1
[*] Nmap: 3306/tcp open  mysql          MySQL 5.0.51a-3ubuntu5
[*] Nmap: 5432/tcp open  postgresql     PostgreSQL DB 8.3.0 - 8.3.7
[*] Nmap: 5900/tcp open  vnc            VNC (protocol 3.3)
[*] Nmap: 6000/tcp open  x11            (access denied)
[*] Nmap: 6667/tcp open  irc            UnrealIRCd
[*] Nmap: 8009/tcp open  ajp13          Apache Jserv (Protocol v1.3)
[*] Nmap: 8180/tcp open  http           Apache Tomcat/Coyote JSP engine 1.1
```

Revisamos el listado de servicios (Ahora incluyen informacion)
```
services

Services
========

host        port  proto  name           state  info
----        ----  -----  ----           -----  ----
10.0.2.118  21    tcp    ftp            open   vsftpd 2.3.4
10.0.2.118  22    tcp    ssh            open   OpenSSH 4.7p1 Debian 8ubuntu1 protocol 2.0
10.0.2.118  23    tcp    telnet         open   Linux telnetd
10.0.2.118  25    tcp    smtp           open   Postfix smtpd
10.0.2.118  53    tcp    domain         open   ISC BIND 9.4.2
10.0.2.118  80    tcp    http           open   Apache httpd 2.2.8 (Ubuntu) DAV/2
10.0.2.118  111   tcp    rpcbind        open   2 RPC #100000
10.0.2.118  139   tcp    netbios-ssn    open   Samba smbd 3.X - 4.X workgroup: WORKGROUP
10.0.2.118  445   tcp    netbios-ssn    open   Samba smbd 3.X - 4.X workgroup: WORKGROUP
10.0.2.118  512   tcp    exec           open   netkit-rsh rexecd
10.0.2.118  513   tcp    login          open   
10.0.2.118  514   tcp    tcpwrapped     open   
10.0.2.118  1099  tcp    java-rmi       open   GNU Classpath grmiregistry
10.0.2.118  1524  tcp    bindshell      open   Metasploitable root shell
10.0.2.118  2049  tcp    nfs            open   2-4 RPC #100003
10.0.2.118  2121  tcp    ftp            open   ProFTPD 1.3.1
10.0.2.118  3306  tcp    mysql          open   MySQL 5.0.51a-3ubuntu5
10.0.2.118  5432  tcp    postgresql     open   PostgreSQL DB 8.3.0 - 8.3.7
10.0.2.118  5900  tcp    vnc            open   VNC protocol 3.3
10.0.2.118  6000  tcp    x11            open   access denied
10.0.2.118  6667  tcp    irc            open   UnrealIRCd
10.0.2.118  8009  tcp    ajp13          open   Apache Jserv Protocol v1.3
10.0.2.118  8180  tcp    unknown        open   Apache Tomcat/Coyote JSP engine 1.1
```

Revisamos los servicios de otro servidor
```
db_nmap 192.168.0.160

[*] Nmap: Starting Nmap 7.80 ( https://nmap.org ) at 2020-04-13 22:45 UTC
[*] Nmap: Nmap scan report for 192.168.0.160
[*] Nmap: Host is up (0.00035s latency).
[*] Nmap: Not shown: 981 closed ports
[*] Nmap: PORT      STATE SERVICE              VERSION
[*] Nmap: 22/tcp    open  ssh                  OpenSSH 7.1 (protocol 2.0)
[*] Nmap: 135/tcp   open  msrpc                Microsoft Windows RPC
[*] Nmap: 139/tcp   open  netbios-ssn          Microsoft Windows netbios-ssn
[*] Nmap: 445/tcp   open  microsoft-ds         Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
[*] Nmap: 3000/tcp  open  http                 WEBrick httpd 1.3.1 (Ruby 2.3.3 (2016-11-21))
[*] Nmap: 3306/tcp  open  mysql                MySQL 5.5.20-log
[*] Nmap: 3389/tcp  open  ssl/ms-wbt-server?
[*] Nmap: 4848/tcp  open  ssl/appserv-http?
[*] Nmap: 7676/tcp  open  java-message-service Java Message Service 301
[*] Nmap: 8009/tcp  open  ajp13                Apache Jserv (Protocol v1.3)
[*] Nmap: 8031/tcp  open  ssl/unknown
[*] Nmap: 8080/tcp  open  http                 Sun GlassFish Open Source Edition 4.0
[*] Nmap: 8181/tcp  open  ssl/intermapper?
[*] Nmap: 8383/tcp  open  ssl/http             Apache httpd
[*] Nmap: 8443/tcp  open  ssl/https-alt?
[*] Nmap: 9200/tcp  open  wap-wsp?
[*] Nmap: 49153/tcp open  msrpc                Microsoft Windows RPC
[*] Nmap: 49154/tcp open  msrpc                Microsoft Windows RPC
[*] Nmap: 49155/tcp open  msrpc                Microsoft Windows RPC
```

Revisamos el listado de los servidores revisados
```
hosts

Hosts
=====

adress         mac               name  os_name  os_flavor  os_sp purpose info comments
------         ---               ----  -------  ---------  ----- ------- ---- --------
10.0.2.118     08:00:27:c1:dd:18       Linux                     server
192.168.0.160                          Unknown                   device
```

Revisamos los servicios en el puerto 445
```
services -p 445

Services
========

host           port  proto  name          state  info
----           ----  -----  ----          -----  ----
10.0.2.118     445   tcp    netbios-ssn   open   Samba smbd 3.X - 4.X workgroup: WORKGROUP
192.168.0.160  445   tcp    microsoft-ds  open   Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
```

Actualizamos la información con un auxiliar de Metasploit
```
use auxiliary/scanner/smb/smb_version
```

Configuramos el auxiliar
```
set rhost 10.0.2.118
```

Lo ejecutamos y vemos que nos entrega la versión del servicio SMB
```
run

[*] 10.0.2.118:445        - Host could not be identified: Unix (Samba 3.0.20-Debian)
[*] 10.0.2.118:445        - Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

Y observamos que se actualiza en la Base de Datos
```
services -p 445

Services
========

host           port  proto  name          state  info
----           ----  -----  ----          -----  ----
10.0.2.118     445   tcp    smb           open   Unix (Samba 3.0.20-Debian)
192.168.0.160  445   tcp    microsoft-ds  open   Microsoft Windows Server 2008 R2 - 2012 microsoft-ds
```